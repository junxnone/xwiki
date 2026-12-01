-----

| Title     | Network LVS Nginx HAProxy                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:25Z`                               |
| Updated @ | `2026-12-01T15:06:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/702) |

-----

# LVS Nginx HAProxy

三个最常用的开源负载均衡 / 代理软件：**LVS**（内核四层）、**Nginx**（Web 服务器 +
七层反向代理，也可做四层）、**HAProxy**（专业的 TCP / HTTP
负载均衡器）。它们常**组合使用**：LVS（或云 NLB）在最前面承担海量连接，后面是 Nginx / HAProxy
做七层路由。概念见 [4 层与 7
层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)。

## 总览对比

| 维度        | **LVS**（IPVS）                        | **Nginx**                                        | **HAProxy**                                    |
| --------- | ------------------------------------ | ------------------------------------------------ | ---------------------------------------------- |
| 层次        | **L4**（内核态）                          | L7（`stream` 模块也支持 L4）                            | L4 + L7                                        |
| 实现        | Linux 内核模块 `ip_vs`（管理工具 `ipvsadm`）   | 用户态，事件驱动，多 worker 进程                             | 用户态，单进程多线程事件驱动                                 |
| 性能        | **最高**（内核转发，百万级连接，DR 模式回包不经 LB）      | 高（数十万 QPS / 实例，视 TLS）                            | 高（负载均衡专用优化，吞吐与延迟极佳）                            |
| 协议        | TCP / UDP / SCTP（不解析内容）              | HTTP / HTTPS / gRPC / WebSocket / TCP / UDP / 邮件 | HTTP / 1.1 / 2 / 3（QUIC）/ TCP / TLS            |
| 会话保持      | 持久化（源 IP）                            | ip\_hash、`hash $cookie`、`sticky`（Plus）           | **强**：stick-table（源 IP、Cookie、Header、自定义键）     |
| 健康检查      | 需 keepalived 配合（TCP / HTTP / 脚本）     | 被动检查；主动检查需 Nginx Plus 或模块                        | **丰富的主动检查**（TCP / HTTP / 自定义、依赖检查、慢启动）         |
| 内容路由 / 重写 | 无                                    | **丰富**（location、rewrite、map、Lua / njs）           | **丰富**（ACL、`use_backend`、`http-request` 规则）    |
| 静态文件 / 缓存 | 无                                    | **强**（Web 服务器 + 缓存）                              | 基础缓存                                           |
| TLS       | 不处理（透传）                              | 终结 / 透传 / mTLS                                   | 终结 / 透传 / mTLS，OCSP、SNI                        |
| 可观测       | `ipvsadm -Ln --stats`、`ipvsadm -Lnc` | stub\_status、日志、Plus API                         | **统计页 / Prometheus 指标 / Runtime API / 日志**非常详细 |
| 动态配置      | `ipvsadm`、keepalived reload          | reload（平滑）、Plus API                              | **Runtime API**（`socat` 改权重 / 启停 server）、热重载   |
| 典型位置      | 流量入口 L4（常配 keepalived 高可用）           | Web 入口、API 网关、静态资源、简单 LB                         | 数据库 / TCP 服务 / HTTP 的专用 LB                     |

表中四列：维度、LVS、Nginx、HAProxy。

## LVS：内核里的四层 LB

LVS（Linux Virtual Server）由章文嵩创建，核心在内核 **IPVS** 模块，在 netfilter 的 `INPUT`
钩子处拦截发往 VIP 的包并转发。三种转发模式（NAT / DR / TUN）见 [4 层与 7
层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)。

``` bash
# 管理工具 ipvsadm
sudo apt install ipvsadm keepalived
sudo ipvsadm -A -t 203.0.113.10:443 -s wlc                 # 创建虚拟服务，调度算法 wlc（加权最少连接）
sudo ipvsadm -a -t 203.0.113.10:443 -r 10.0.1.11:443 -g -w 3     # 添加真实服务器，-g = DR 直接路由，-m = NAT，-i = TUN
sudo ipvsadm -a -t 203.0.113.10:443 -r 10.0.1.12:443 -g -w 1
sudo ipvsadm -Ln                                            # 列出规则
sudo ipvsadm -Ln --stats --rate                             # 连接数、包、字节、速率
sudo ipvsadm -Lnc                                           # 当前连接表
sudo ipvsadm -E -t 203.0.113.10:443 -s sh -p 300            # 改为源地址哈希 + 持久化 300 秒
```

**DR 模式的后端配置**（让后端接受目的为 VIP 的包，但不应答 ARP）：

``` bash
sudo ip addr add 203.0.113.10/32 dev lo
sudo sysctl -w net.ipv4.conf.all.arp_ignore=1 net.ipv4.conf.all.arp_announce=2
sudo sysctl -w net.ipv4.conf.lo.arp_ignore=1 net.ipv4.conf.lo.arp_announce=2
```

**调度算法**：`rr`、`wrr`、`lc`、`wlc`（默认）、`lblc`（基于局部性）、`sh`（源哈希）、`dh`、`sed`、`nq`、`mh`（Maglev
哈希）、`fo`（故障转移）。**keepalived** 提供 VRRP 的 VIP 高可用和对真实服务器的健康检查（自动增删 IPVS
条目）。Kubernetes 的 kube-proxy **IPVS 模式**就用它做 Service 负载均衡（规则量大时比
iptables 模式性能更好）。

## Nginx：七层与"够用"的四层

``` nginx
# 七层 HTTP 负载均衡
upstream web {
    least_conn;                                       # 或 ip_hash、hash $request_uri consistent、random two least_conn
    server 10.0.1.11:8080 weight=3 max_fails=3 fail_timeout=10s;
    server 10.0.1.12:8080 weight=1;
    server 10.0.1.13:8080 backup;
    keepalive 128;
}
server {
    listen 443 ssl http2; server_name example.com;
    location / { proxy_pass http://web; proxy_http_version 1.1; proxy_set_header Connection ""; }
}

# 四层 TCP/UDP 负载均衡（stream 模块）
stream {
    upstream mysql { server 10.0.2.11:3306; server 10.0.2.12:3306 backup; }
    server { listen 3306; proxy_pass mysql; proxy_connect_timeout 3s; proxy_timeout 600s; }
    upstream dns { server 10.0.3.1:53; server 10.0.3.2:53; }
    server { listen 53 udp reuseport; proxy_pass dns; }
}
```

优势：**一个软件同时做 Web 服务器、静态资源、缓存、TLS 终结、反向代理、限流、简单 LB**，生态（OpenResty /
Lua、njs、Ingress-NGINX）庞大。局限：开源版**没有主动健康检查**与丰富的会话保持，指标与动态配置较弱（Plus
版补齐）。详见 [反向代理
Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)。

## HAProxy：负载均衡专家

``` text
# /etc/haproxy/haproxy.cfg
global
    maxconn 100000
    nbthread 8
    log /dev/log local0
    stats socket /run/haproxy/admin.sock mode 660 level admin

defaults
    mode http
    timeout connect 3s
    timeout client  30s
    timeout server  30s
    option httplog
    option forwardfor

frontend https_in
    bind :443 ssl crt /etc/haproxy/certs/ alpn h2,http/1.1
    acl is_api  path_beg /api/
    acl is_ws   hdr(Upgrade) -i websocket
    use_backend api_pool if is_api
    use_backend ws_pool  if is_ws
    default_backend web_pool

backend web_pool
    balance leastconn
    option httpchk GET /healthz
    http-check expect status 200
    cookie SERVERID insert indirect nocache          # Cookie 会话保持
    server web1 10.0.1.11:8080 check inter 2s fall 3 rise 2 cookie w1 weight 100 slowstart 30s
    server web2 10.0.1.12:8080 check inter 2s fall 3 rise 2 cookie w2 weight 100

listen mysql
    mode tcp
    bind :3306
    balance roundrobin
    option mysql-check user haproxy
    server db1 10.0.2.11:3306 check
    server db2 10.0.2.12:3306 check backup

listen stats
    bind 127.0.0.1:8404
    stats enable
    stats uri /stats
```

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg                       # 检查配置
sudo systemctl reload haproxy                                     # 平滑重载（新进程接管，旧连接自然结束）
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock | cut -d, -f1,2,5,18 | head     # 运行时统计
echo "set server web_pool/web1 state drain" | sudo socat stdio /run/haproxy/admin.sock        # 优雅下线
echo "set server web_pool/web1 weight 50" | sudo socat stdio /run/haproxy/admin.sock
```

强项：**详细的健康检查与状态机**（`fall`/`rise`、`slowstart`、`observe layer7`
被动检测）、**stick-table** 做会话保持与限流（可复制到对端）、**Runtime API**
动态管理、**极低的延迟抖动**、**PROXY protocol** 原生支持、**ACL 灵活**。常用于 TCP
服务（数据库、Redis、MQTT）与大规模 HTTP 入口。

## 组合架构

``` mermaid
flowchart TB
    C[客户端] --> A["Anycast / DNS / 云 NLB / LVS-DR<br/>(L4 + keepalived)"]
    A --> B1[HAProxy / Nginx 集群 1]
    A --> B2[HAProxy / Nginx 集群 2]
    B1 --> S1[应用服务 1]
    B1 --> S2[应用服务 2]
    B2 --> S3[应用服务 3]
```

图中：最外层用 L4（LVS DR 或云 NLB）承接海量连接并把流量散到多个 L7 代理；L7
层做路由、TLS、限流、灰度；应用层是业务服务。L4
层高性能、功能少；L7 层功能多、水平扩展。

## 如何选择

| 需求                                | 推荐                                                                         |
| --------------------------------- | -------------------------------------------------------------------------- |
| 自建超大流量入口，需要极限吞吐                   | **LVS-DR + keepalived**（或 XDP / Katran 等）                                  |
| Web 站点：反向代理 + 静态 + 缓存 + 简单 LB     | **Nginx**                                                                  |
| 数据库 / Redis / MQTT 等 TCP 服务的高可用入口 | **HAProxy**（TCP 模式）或 Nginx stream                                          |
| 复杂的 HTTP 路由、灰度、动态后端、详细指标          | **HAProxy** 或 **Envoy**                                                    |
| Kubernetes 入口                     | Ingress-NGINX、HAProxy Ingress、Envoy / Gateway API 实现（Contour、Istio、Cilium） |
| 云环境                               | 优先使用云托管 LB，自建作为补充                                                          |

表中两列：需求、推荐。

## 排错

``` bash
ss -s; ss -ltnp | grep -E "haproxy|nginx"
nstat -az TcpExtListenOverflows TcpExtListenDrops                    # 监听队列溢出
sudo conntrack -S; dmesg | grep -i conntrack
sudo sysctl net.core.somaxconn net.ipv4.ip_local_port_range net.ipv4.tcp_tw_reuse
ulimit -n; cat /proc/$(pidof nginx | cut -d' ' -f1)/limits | grep files
sudo ipvsadm -Ln; sudo ipvsadm -Lnc | head
curl -sS http://127.0.0.1:8404/stats\;csv | cut -d, -f1,2,18 | head       # HAProxy 后端状态
```

常见问题：

1.  **端口耗尽**：LB 到同一后端的短连接太多，临时端口耗尽；开启 keep-alive 复用、扩大端口范围、增加源 IP，见 [TCP
    状态机与
    TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)；
2.  **LB 自身 conntrack 满**：NAT 模式 LVS 尤其明显，DR 模式 / NOTRACK；
3.  **配置变更导致连接中断**：用平滑 reload、`reuseport`、drain；
4.  **健康检查误判**：间隔 / 阈值太敏感，或检查路径依赖下游；
5.  **ARP 问题（DR）**：VIP 在后端 `lo` 上，但 `arp_ignore` / `arp_announce` 未设置；
6.  **真实 IP**：Nginx `real_ip_header`、HAProxy `option forwardfor` /
    `send-proxy-v2`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [4 层与 7
    层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)
  - [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)
  - [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)

## Reference

  - [Linux Virtual Server](http://www.linuxvirtualserver.org/)
  - [HAProxy Configuration Manual](https://docs.haproxy.org/)
  - [Nginx - Load
    Balancing](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
  - [keepalived](https://www.keepalived.org/)
