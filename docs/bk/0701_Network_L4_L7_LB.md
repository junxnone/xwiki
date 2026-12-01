-----

| Title     | Network L4 L7 LB                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:22Z`                               |
| Updated @ | `2026-12-01T15:06:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/701) |

-----

# 4 层与 7 层负载均衡

**负载均衡（Load
Balancer，LB）**把客户端请求分发到多台后端服务器，实现**水平扩展、高可用、滚动发布**。按工作的协议层可分为**四层（L4）**和**七层（L7）**，两者的能力、性能与适用场景差异很大。选型理解这些差异，比记住具体产品更重要。ECMP
/ 网络层分担见 [ECMP
与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)，具体软件见
[LVS Nginx
HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)。

## 核心区别

| 维度    | **四层 LB（L4）**                                 | **七层 LB（L7）**                                        |
| ----- | --------------------------------------------- | ---------------------------------------------------- |
| 工作层   | 传输层（TCP / UDP）                                | 应用层（HTTP / gRPC / WebSocket / TLS）                   |
| 看到的信息 | IP、端口（五元组）                                    | **URL、Host、Header、Cookie、方法、请求体**                    |
| 决策依据  | 连接级：源 / 目的 IP 端口                              | **请求级**：路径、域名、用户、版本                                  |
| 连接处理  | 转发（NAT / DR / 隧道）或 TCP 代理，通常不解析内容             | **终止**客户端连接，再向后端发起新连接（反向代理）                          |
| TLS   | 一般透传（TCP 层不解密）                                | 通常**终结 TLS**，可看到明文                                   |
| 性能    | **极高**（百万–千万级 pps / 连接，可硬件 / XDP 加速）          | 较低（解析、缓冲、TLS 开销，但仍可达数十万 QPS）                         |
| 功能    | 简单：轮询、哈希、最少连接、健康检查（TCP）                       | 丰富：路由、重写、重定向、限流、认证、灰度、缓存、压缩、WAF、HTTP/2 / 3           |
| 会话保持  | 源 IP 哈希                                       | Cookie、Header、一致性哈希                                  |
| 典型    | LVS、云 NLB、Katran、IPVS、HAProxy（TCP 模式）、MetalLB | Nginx、HAProxy（HTTP）、Envoy、Traefik、云 ALB / CLB、API 网关 |

表中三列：维度、四层、七层。

## 四层负载均衡：转发模式

``` mermaid
flowchart LR
    C[客户端] --> LB["L4 LB<br/>VIP 203.0.113.10:443"]
    LB -- 选一个后端 --> B1[后端 1]
    LB --> B2[后端 2]
    LB --> B3[后端 3]
```

图中：客户端访问一个虚拟 IP（VIP）；LB 对每个**新连接**按算法选择后端，并让该连接的所有后续包都送到同一个后端。几种实现方式（以
LVS 术语为例）：

| 模式                                          | 机制                                      | 返回路径                 | 特点                                              |
| ------------------------------------------- | --------------------------------------- | -------------------- | ----------------------------------------------- |
| **NAT / DNAT**                              | LB 改写目的地址为后端 IP                         | 回包**必须经过 LB**（改回源地址） | 简单，后端可在不同网段；LB 是带宽瓶颈                            |
| **DR（直接路由）**                                | LB 只改写**目的 MAC**，IP 不变，后端在 `lo` 上配置 VIP | **后端直接回复客户端**，不经 LB  | **性能最高**；LB 与后端须同二层网络；需处理 ARP（`arp_ignore`）     |
| **TUN（IP 隧道）**                              | LB 用 IP-in-IP 封装转发给后端                   | 后端直接回复               | 可跨网段；后端要支持解封装                                   |
| **FULLNAT**                                 | LB 同时改写源 / 目的地址（SNAT + DNAT）            | 经 LB                 | 后端不要求路由到客户端，但丢失真实客户端 IP（需 PROXY protocol / TOA） |
| **TCP / TLS 代理（如 HAProxy tcp 模式、NLB 代理模式）** | 终止 TCP 再新建后端连接                          | 经 LB                 | 可保持真实 IP（PROXY protocol）                        |

表中四列：模式、机制、返回路径、特点。

**调度算法**：轮询（RR）、加权轮询（WRR）、最少连接（LC /
WLC）、源地址哈希（SH，会话保持）、目的地址哈希、**一致性哈希（Maglev）**——后端增减时重新映射的连接最少。

## 七层负载均衡：基于请求内容

L7 LB 作为**反向代理**，完整解析 HTTP，可按内容路由：

``` nginx
# 示例：按域名、路径、Header 路由
map $http_x_canary $pool { default stable; "1" canary; }
upstream stable { server 10.0.1.11:8080; server 10.0.1.12:8080; }
upstream canary { server 10.0.2.11:8080; }
server {
    listen 443 ssl http2;
    server_name api.example.com;
    location /v1/orders/ { proxy_pass http://orders_svc; }
    location /v1/users/  { proxy_pass http://users_svc; }
    location /           { proxy_pass http://$pool; }          # 按 Header 做灰度
}
```

典型功能：

  - **内容路由**：host / path / header / method / 查询参数 / gRPC 服务名；
  - **TLS 终结、SNI 路由、mTLS**，HTTP/2、HTTP/3 对外 → HTTP/1.1 对内；
  - **会话保持**：Cookie 注入（`Set-Cookie: SERVERID=...`）、Header 哈希；
  - **健康检查**：主动 HTTP 检查（`GET /healthz`，期望 200），被动检测错误率，异常摘除（outlier
    detection）；
  - **流量管理**：灰度 / 金丝雀、蓝绿、按权重分流、流量镜像、重试 / 超时 / 熔断 / 限流；
  - **安全**：WAF、认证（JWT / OAuth）、IP 访问控制、DDoS 防护；
  - **优化**：压缩、缓存、连接复用（到后端的 keep-alive 池）、请求合并；
  - **可观测**：访问日志、指标、分布式追踪头注入。

详见 [反向代理
Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)。

## 保留真实客户端 IP

L4 / L7 代理后，后端看到的源地址是 LB。方法：

| 方法                                 | 适用                                              |
| ---------------------------------- | ----------------------------------------------- |
| **DR / TUN 模式**                    | L4，后端直接看到客户端 IP                                 |
| **X-Forwarded-For / Forwarded**    | L7 HTTP，后端读取头（要**只信任来自 LB 的头**）                 |
| **PROXY protocol**（v1 文本 / v2 二进制） | 在 TCP 连接开头携带原始 IP 与端口，L4 / L7 代理间传递，支持 TLS 透传场景 |
| **TOA**（TCP Option Address）        | FULLNAT 把客户端地址放入 TCP 选项                         |
| **透明代理 / TPROXY**、**DSR**          | 内核层保留原地址                                        |

表中两列：方法、适用。

## 健康检查与高可用

LB 本身不能是单点：

  - **主备**：keepalived（VRRP）管理浮动 VIP，主故障时备接管；
  - **多活**：多台 LB 通过 **ECMP + BGP（如 ExaBGP / BIRD 通告 VIP）** 或**云 LB
    集群**同时服务；
  - **L4 / L7 分层**：外层 L4（高吞吐）→ 内层 L7 集群（丰富功能），是大型架构的常见做法；
  - **健康检查**：TCP 连接检查（L4）/ HTTP 检查（L7）/
    自定义脚本；检查间隔、失败阈值、恢复阈值要合理，避免抖动（flapping）；
  - **优雅下线（connection draining）**：摘除后端时等待现有连接 / 请求完成；
  - **慢启动**：新加入的后端逐步提升权重，避免冷启动被打爆。

<!-- end list -->

``` bash
# keepalived 简例：VRRP 浮动 VIP + LVS 健康检查（/etc/keepalived/keepalived.conf）
#   vrrp_instance VI_1 { state MASTER; interface eth0; virtual_router_id 51; priority 100; virtual_ipaddress { 203.0.113.10/24 } }
#   virtual_server 203.0.113.10 443 { lb_algo wlc; lb_kind DR; protocol TCP
#       real_server 10.0.1.11 443 { weight 1; TCP_CHECK { connect_timeout 3 } } }
sudo ipvsadm -Ln --stats                         # 查看 LVS 虚拟服务与后端、连接数
curl -sI https://example.com | grep -i -E "server|via|x-cache"
```

## 云上的负载均衡产品

| 产品类型                                                              | 层         | 说明                                                                                                                 |
| ----------------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------ |
| AWS **NLB** / GCP Network LB / Azure LB / 阿里 **NLB / SLB 四层**     | L4        | 超高性能，静态 IP，保留客户端 IP，TLS 可透传                                                                                        |
| AWS **ALB** / GCP HTTP(S) LB / Azure Application Gateway / 阿里 ALB | L7        | HTTP / gRPC，路径 / 主机路由，WAF 集成                                                                                       |
| Gateway LB（AWS GWLB）                                              | L3 / L4   | 透明插入第三方安全设备                                                                                                        |
| Ingress / Service（Kubernetes）                                     | L4 / L7   | `Service type=LoadBalancer`（L4）、Ingress / Gateway API（L7），kube-proxy（iptables / IPVS / eBPF）实现 ClusterIP 的 L4 负载均衡 |
| 服务网格 Sidecar / Envoy                                              | L7（也可 L4） | 客户端侧负载均衡，见 [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)                                    |

表中三列：产品类型、层、说明。

## 如何选择

| 场景                                             | 建议                      |
| ---------------------------------------------- | ----------------------- |
| 纯 TCP / UDP 服务（数据库、MQTT、游戏、DNS、自定义协议），追求吞吐与低延迟 | **L4**                  |
| 需要按 URL / 域名 / Header 路由、灰度、认证、WAF、重写          | **L7**                  |
| 需要 TLS 终结与证书集中管理                               | L7（或 L4 配合 TLS 终结代理）    |
| 超大流量入口                                         | **L4 在前、L7 在后**         |
| gRPC / HTTP/2 长连接，需均衡到请求而不是连接                  | **L7**（L4 只均衡连接，长连接会倾斜） |
| WebSocket / SSE                                | L4 或 L7（注意超时与升级头）       |
| 保留客户端 IP、透传 TLS                                | L4（DR / PROXY protocol） |
| 微服务内部                                          | 客户端 LB / Sidecar / Mesh |

表中两列：场景、建议。**长连接 + 多路复用（HTTP/2、gRPC）的陷阱**：L4
只在**建连时**选后端，一个连接上的所有请求都去同一台后端，造成**负载倾斜**；应使用
L7（按请求均衡）或客户端侧均衡。

## 常见问题

1.  **后端负载不均**：长连接倾斜、会话保持过强（源 IP 哈希遇到 NAT 后的大量用户同 IP）、权重未调整；
2.  **偶发 502 / 504**：后端摘除不及时、连接复用到已关闭的后端、超时设置不匹配（LB 空闲超时 \< 后端 keepalive
    超时）；
3.  **LB 成为瓶颈**：连接数、带宽、TLS 握手 CPU、conntrack 满，见 [conntrack
    连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)；
4.  **DR 模式不通**：VIP 未配置在后端 `lo`、ARP 抑制未设置、LB 与后端不在同一二层、`rp_filter`；
5.  **健康检查通过但业务异常**：检查太浅（只测端口），应做深度检查（依赖可用性）并避免级联摘除；
6.  **客户端真实 IP 丢失**：配置 PROXY protocol / XFF，并在后端正确解析。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [ECMP
    与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)
  - [LVS Nginx
    HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)

## Reference

  - [LVS Project](http://www.linuxvirtualserver.org/)
  - [HAProxy - PROXY
    protocol](https://www.haproxy.org/download/1.8/doc/proxy-protocol.txt)
  - [Maglev: A Fast and Reliable Software Network Load
    Balancer](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
  - [Envoy - Load
    balancing](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/load_balancing/overview)
