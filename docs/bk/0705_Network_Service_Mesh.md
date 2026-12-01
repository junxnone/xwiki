-----

| Title     | Network Service Mesh                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:42Z`                               |
| Updated @ | `2026-12-01T15:06:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/705) |

-----

# 服务网格

微服务数量变多后，每个服务都要处理**服务发现、负载均衡、超时重试、熔断、mTLS
加密认证、限流、指标与追踪**。如果这些逻辑写在每个服务的业务代码里（多语言、多版本的
SDK），维护成本极高。**服务网格（Service
Mesh）**把这些**服务间通信**的能力下沉到**基础设施层**：在每个服务旁放一个轻量代理（**Sidecar**），由控制平面统一配置，业务代码无需改动。相关背景见
[gRPC 与
Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf)、[mTLS
双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)、[容器网络
CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)。

## 架构：数据平面与控制平面

``` mermaid
flowchart TB
    subgraph CP["控制平面 Control Plane（如 Istiod）"]
      CFG["配置与策略<br/>路由规则、认证授权、遥测"]
      CA["证书颁发 CA<br/>下发工作负载身份（SPIFFE）"]
      SD["服务发现（K8s API）"]
    end
    subgraph POD1[Pod A]
      A[业务容器 A] <--> SA["Sidecar 代理<br/>(Envoy)"]
    end
    subgraph POD2[Pod B]
      B[业务容器 B] <--> SB["Sidecar 代理<br/>(Envoy)"]
    end
    SA -- "mTLS 加密通信" --> SB
    CP -- "xDS 动态下发配置 + 证书" --> SA
    CP --> SB
```

图中：业务容器只与同 Pod 的 Sidecar 通信；Sidecar 之间自动建立
**mTLS**，并按控制平面下发的规则做路由、重试、限流、认证与遥测。**数据平面**是所有
Sidecar 代理（真正转发流量）；**控制平面**负责配置分发、证书签发、服务发现。流量被透明地劫持：Pod 内用 iptables /
eBPF 把入站与出站流量重定向到 Sidecar。

## 服务网格提供的能力

| 类别           | 能力                                                                                                               |
| ------------ | ---------------------------------------------------------------------------------------------------------------- |
| **流量管理**     | 按权重 / Header / 版本路由（金丝雀、蓝绿、A/B 测试）、超时、**重试**、熔断（Circuit Breaker）、故障注入（延迟 / 错误）、流量镜像、限流、负载均衡策略（轮询 / 最少请求 / 一致性哈希） |
| **安全**       | 自动 **mTLS**（服务间加密 + 双向身份认证）、基于身份的**授权策略**（谁能调用谁、哪个方法）、JWT 校验、证书自动轮换                                              |
| **可观测性**     | 统一的**黄金指标**（请求量、错误率、延迟 P50 / P99）、**分布式追踪**（B3 / W3C traceparent 传播）、访问日志、拓扑图                                    |
| **可靠性**      | 健康检查、异常实例摘除（outlier detection）、重试预算、局部性感知负载均衡、优雅退出                                                               |
| **多集群 / 多云** | 跨集群服务发现与互通、故障转移                                                                                                  |

## 主流实现

| 产品                                                   | 数据平面                                               | 特点                             |
| ---------------------------------------------------- | -------------------------------------------------- | ------------------------------ |
| **Istio**                                            | Envoy（Sidecar）/ ztunnel + waypoint（**Ambient 模式**） | 功能最全、生态最大，配置复杂，资源开销较高          |
| **Linkerd**                                          | 自研 Rust 微型代理 linkerd2-proxy                        | 轻量、简单、性能好，功能较少                 |
| **Consul Connect**                                   | Envoy / 内置代理                                       | 与 HashiCorp 栈集成，支持 VM + K8s 混合 |
| **Cilium Service Mesh**                              | **eBPF** + 节点级 Envoy（无需 Sidecar）                   | 内核层处理 L3/L4，L7 用节点共享代理，开销低     |
| **Kuma / Kong Mesh**、**OSM**（已归档）、AWS App Mesh（逐步退役） | Envoy                                              | 多平台、通用                         |
| **阿里云 ASM / 腾讯 TCM / 华为 ASM**                        | Envoy 托管                                           | 云托管控制平面                        |

表中三列：产品、数据平面、特点。几乎所有主流 Mesh 的 Sidecar 都是 **Envoy**，它通过 **xDS API**（LDS /
RDS / CDS / EDS / SDS）动态获取配置，无需重启。

## Istio 示例

``` yaml
# 金丝雀：90% 流量到 v1，10% 到 v2；超时与重试
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata: { name: reviews }
spec:
  hosts: [reviews]
  http:
  - route:
    - destination: { host: reviews, subset: v1 }
      weight: 90
    - destination: { host: reviews, subset: v2 }
      weight: 10
    timeout: 3s
    retries: { attempts: 2, perTryTimeout: 1s, retryOn: "5xx,reset,connect-failure" }
---
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata: { name: reviews }
spec:
  host: reviews
  subsets: [{ name: v1, labels: { version: v1 } }, { name: v2, labels: { version: v2 } }]
  trafficPolicy:
    connectionPool: { http: { http2MaxRequests: 1000, maxRequestsPerConnection: 100 } }
    outlierDetection: { consecutive5xxErrors: 5, interval: 10s, baseEjectionTime: 30s }     # 熔断 / 摘除异常实例
---
# 强制命名空间内 mTLS
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata: { name: default, namespace: prod }
spec: { mtls: { mode: STRICT } }
---
# 只允许 frontend 服务账号 GET 调用 reviews
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata: { name: reviews-allow, namespace: prod }
spec:
  selector: { matchLabels: { app: reviews } }
  rules:
  - from: [{ source: { principals: ["cluster.local/ns/prod/sa/frontend"] } }]
    to: [{ operation: { methods: ["GET"] } }]
```

``` bash
istioctl install --set profile=demo -y
kubectl label namespace prod istio-injection=enabled           # 自动注入 Sidecar
istioctl proxy-status                                          # 各 Sidecar 与控制平面的同步状态
istioctl analyze                                               # 配置检查
istioctl proxy-config routes deploy/frontend                   # 查看某 Sidecar 的路由配置
kubectl exec deploy/frontend -c istio-proxy -- pilot-agent request GET stats | grep -E "upstream_rq|cx_connect_fail"
```

## 身份与 mTLS 如何工作

每个工作负载（Pod）获得由网格 CA 签发的**短期证书**（SPIFFE ID，如
`spiffe://cluster.local/ns/prod/sa/frontend`，有效期常 24 小时，自动轮换，通过 SDS 下发给
Sidecar）；Sidecar 之间通信时做**双向 TLS**，互相验证对方身份；**授权策略**基于这些身份而非
IP。这实现了[零信任](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)中的"服务间每次通信都认证与授权"，应用代码无感知。

## Sidecar 的代价与 Ambient / eBPF 方向

Sidecar 模式的缺点：

  - **资源开销**：每个 Pod 多一个代理容器（CPU / 内存），规模大时可观；
  - **延迟**：每次调用多经过两次代理（出站 + 入站），每跳增加约 **0.5–3 ms**（P99 更多）；
  - **运维复杂**：Sidecar 注入、版本升级需要重启 Pod，启动顺序问题（应用先于代理启动、退出时连接被中断）；
  - **排错难度**：多了一层代理，错误可能来自代理而非应用；
  - 协议兼容性（非 HTTP 的 TCP 流量、server-first 协议）。

新方向：

  - **Istio Ambient 模式**：把 L4（mTLS、基本遥测）下沉到**每节点一个 ztunnel**，L7
    策略只在需要时由**waypoint 代理**处理，**去掉 Sidecar**；
  - **Cilium + eBPF**：L3 / L4 在内核处理，L7 由节点级 Envoy；
  - **Proxyless gRPC**：gRPC 库直接支持 xDS，不需要代理，在库中完成负载均衡与 mTLS。

## 何时需要服务网格

适合：

  - 微服务数量多（几十个以上）、多语言、需要**统一的**安全 / 流量 / 观测策略；
  - 合规要求**服务间加密 + 身份认证**；
  - 频繁的灰度发布、故障注入、流量镜像需求；
  - 需要跨集群 / 多云的服务通信。

不适合 / 谨慎：

  - 服务很少，用 Ingress + 库（resilience4j、gRPC 自带重试）即可；
  - 对延迟极度敏感、或资源受限；
  - 团队没有运维 Mesh 的能力——它引入了一套新的分布式系统。

可以先用**渐进方式**：只启用 mTLS 与遥测，再逐步使用高级流量管理。

## 排错

``` bash
kubectl logs deploy/app -c istio-proxy | tail                  # Sidecar 访问日志 / 错误
istioctl x describe pod app-xxxx                               # 解释某 Pod 被哪些策略影响
kubectl exec deploy/app -c istio-proxy -- curl -s localhost:15000/clusters | grep -E "reviews.*(health|cx_active)"   # Envoy 管理接口
kubectl exec deploy/app -c istio-proxy -- curl -s localhost:15000/config_dump | head
```

常见问题：

1.  **`upstream connect error or disconnect/reset before headers`（503 UC
    / UF）**：目标不可达、mTLS 模式不匹配（一端 STRICT、另一端无 Sidecar）、端口协议命名不对（Istio 按端口名
    `http-`、`grpc-`、`tcp-` 识别协议）；
2.  **启动时请求失败**：应用比 Sidecar 先就绪，设置 `holdApplicationUntilProxyStarts`；
3.  **Pod 退出时请求被打断**：优雅终止顺序、`EXIT_ON_ZERO_ACTIVE_CONNECTIONS`；
4.  **重试放大故障**：配置重试预算与总超时，避免重试风暴；
5.  **长连接 / gRPC 负载不均**：Mesh 在 L7 做按请求均衡，可解决 L4 倾斜（见 [4 层与 7
    层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)）；
6.  **资源占用**：调整 Sidecar 资源请求、限制 Sidecar 配置范围（`Sidecar` 资源只加载需要的服务）减少内存。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [容器网络 CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)
  - [mTLS 双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)
  - [Zero
    Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)

## Reference

  - [Istio Documentation](https://istio.io/latest/docs/)
  - [Envoy xDS
    Protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol)
  - [Linkerd](https://linkerd.io/2/overview/)
  - [Istio Ambient Mesh](https://istio.io/latest/docs/ambient/overview/)
  - [SPIFFE](https://spiffe.io/)
