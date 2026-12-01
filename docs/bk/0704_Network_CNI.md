-----

| Title     | Network CNI                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:39Z`                               |
| Updated @ | `2026-12-01T15:06:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/704) |

-----

# 容器网络 CNI

容器的网络要解决：**同一主机上的容器如何互通**、**跨主机的容器如何互通**、**容器如何访问外部与被外部访问**、**Pod
级别的网络策略**。Docker 提供了几种内置网络模式；Kubernetes 把容器网络抽象成
**CNI**（Container Network Interface）插件接口，由 Calico、Flannel、Cilium
等实现。底层构件见 [网桥 bridge 与
veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)，叠加网络见
[云网络 VPC 与
SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)。

## 底层原理：网络命名空间 + veth + bridge

每个容器（Pod）有自己的**网络命名空间**（独立的网卡、IP、路由、iptables）。典型接入方式：

``` mermaid
flowchart LR
    subgraph POD1[Pod / 容器 1 netns]
      E1["eth0 10.244.1.2"]
    end
    subgraph POD2[Pod / 容器 2 netns]
      E2["eth0 10.244.1.3"]
    end
    subgraph NODE[节点 host netns]
      V1[veth1] --- BR["cni0 / docker0 网桥<br/>10.244.1.1/24"]
      V2[veth2] --- BR
      BR --- ETH["eth0 节点网卡"]
    end
    E1 <-.-> V1
    E2 <-.-> V2
```

图中：每个容器的 `eth0` 是 veth 对的一端，另一端留在宿主机并接入网桥；同一节点内容器经网桥二层互通；出节点则经路由 / NAT /
隧道。

``` bash
# 观察一个容器的网络
PID=$(docker inspect -f '{{.State.Pid}}' web)
sudo nsenter -t $PID -n ip addr; sudo nsenter -t $PID -n ip route
ip -br link | grep veth; bridge link; brctl show
ip netns list                                        # K8s 的 pause 容器 netns 通常在 /var/run/netns 或 /proc/PID/ns/net
sudo crictl inspectp <pod-id> | grep -i pid
```

## Docker 网络模式

| 模式                     | 说明                                                   | 特点                                                                                               |
| ---------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **bridge**（默认）         | 容器连 `docker0`，宿主机做 NAT（`MASQUERADE`），`-p` 端口映射用 DNAT | 简单，容器 IP 为私有，端口发布依赖 iptables                                                                     |
| **host**               | 共享宿主机网络栈                                             | 无隔离、无 NAT，性能最高                                                                                   |
| **none**               | 只有回环                                                 | 完全隔离，自行配置                                                                                        |
| **container:`<name>`** | 共享另一个容器的网络命名空间                                       | Kubernetes Pod 内容器共享网络的基础                                                                        |
| **macvlan / ipvlan**   | 容器直接获得物理网络上的 MAC / IP                                | 容器像物理机一样出现在局域网，见 [网桥 bridge 与 veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth) |
| **overlay**（Swarm）     | 跨主机 VXLAN                                            | Swarm 模式使用                                                                                       |

表中三列：模式、说明、特点。用户自定义 bridge 网络提供**容器名 DNS 解析**（内嵌 DNS 127.0.0.11）。

## Kubernetes 的网络模型

Kubernetes 对网络提出 4 条基本要求：

1.  **Pod 之间无需 NAT 即可互通**（每个 Pod 有自己的 IP，集群内扁平地址空间）；
2.  **节点与 Pod 之间无需 NAT 互通**；
3.  Pod 看到自己的 IP 就是别人看到的 IP；
4.  **Service** 提供稳定的虚拟 IP（ClusterIP）与负载均衡（由 kube-proxy 或 eBPF 实现）。

CNI 插件负责 1–3：给每个 Pod 分配 IP、配置网卡与路由，实现跨节点的 Pod 互通与 NetworkPolicy。

## CNI 规范

**CNI**（CNCF 项目）定义容器运行时与网络插件之间的接口：

  - 运行时（containerd / CRI-O）创建 Pod 的网络命名空间后，**调用 CNI
    插件可执行文件**，通过环境变量（`CNI_COMMAND=ADD/DEL/CHECK`、`CNI_CONTAINERID`、`CNI_NETNS`、`CNI_IFNAME`）与标准输入的
    **JSON 配置**传参；
  - 插件创建 veth、分配 IP（IPAM 插件）、设置路由，返回结果 JSON；
  - 配置文件位于 `/etc/cni/net.d/`，插件二进制在 `/opt/cni/bin/`。

<!-- end list -->

``` bash
ls /etc/cni/net.d/ /opt/cni/bin/
cat /etc/cni/net.d/10-calico.conflist
# 手工测试 CNI（仅示例）
sudo ip netns add testns
sudo CNI_COMMAND=ADD CNI_CONTAINERID=test CNI_NETNS=/var/run/netns/testns CNI_IFNAME=eth0 CNI_PATH=/opt/cni/bin /opt/cni/bin/bridge < bridge.conf
```

标准插件：`bridge`、`host-local`（IPAM）、`loopback`、`macvlan`、`ipvlan`、`portmap`（hostPort）、`bandwidth`、`tuning`；链式插件（`.conflist`）可组合。

## 主流 CNI 对比

| CNI                                                         | 数据面 / 跨节点方式                                                       | 网络策略                                                              | 特点                                                                                  |
| ----------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| **Flannel**                                                 | VXLAN 叠加（默认），或 host-gw（二层直连路由）                                    | 不支持（需另配）                                                          | 最简单，适合小集群 / 学习                                                                      |
| **Calico**                                                  | **BGP 路由（无封装）**，或 IPIP / VXLAN；数据面 iptables / nftables / **eBPF** | **强大**（NetworkPolicy + 扩展 GlobalNetworkPolicy）                    | 性能好、可对接物理网络（BGP 与 ToR 对等）                                                           |
| **Cilium**                                                  | **eBPF**（可替代 kube-proxy），VXLAN / Geneve 或直接路由                     | 强大，L3–L7（HTTP / gRPC / DNS 感知）；Hubble 可观测；透明加密（WireGuard / IPsec） | 现代、高性能，服务网格功能（Cilium Service Mesh）                                                  |
| **Weave Net**                                               | VXLAN / sleeve，加密                                                 | 支持                                                                | 易用，现较少维护                                                                            |
| **Antrea**                                                  | OVS                                                               | 支持（含分层策略）                                                         | VMware，Windows 支持好                                                                  |
| **Kube-OVN**                                                | OVN / OVS，子网 / VPC 概念                                             | 强                                                                 | 多租户、固定 IP、国内常用                                                                      |
| **云厂商 CNI**（AWS VPC CNI、Azure CNI、GKE VPC-native、阿里 Terway） | **Pod 直接使用 VPC 的弹性网卡 / IP**，无封装                                   | 配合云安全组 / NetworkPolicy                                            | 与 VPC 原生互通、性能好；受 ENI / IP 配额限制                                                      |
| **SR-IOV CNI / Multus**                                     | 给 Pod 附加 VF / 多块网卡                                                | —                                                                 | NFV、高性能、多网络，见 [SR-IOV 与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV) |

表中四列：CNI、数据面 / 跨节点方式、网络策略、特点。

### 跨节点互通的三种方式

| 方式                                 | 原理                            | 优点                   | 缺点                               |
| ---------------------------------- | ----------------------------- | -------------------- | -------------------------------- |
| **Overlay（VXLAN / IPIP / Geneve）** | 把 Pod 包封装在节点 IP 的 UDP / IP 包里 | 对底层网络**无要求**，三层可达即可  | 封装开销（约 50 字节，MTU 减小）、CPU 开销、排错复杂 |
| **路由（BGP / host-gw / 云 VPC 路由）**   | 节点通告 Pod 网段路由，**无封装**         | 性能高、可见性好、与物理网络整合     | 需要底层支持（BGP 邻居 / 同二层 / 云路由表）      |
| **VPC 原生 IP**                      | Pod 直接获取 VPC 的辅助 IP / ENI     | 无封装、Pod 可被 VPC 内直接访问 | 受云配额限制（每节点 IP 数）、地址消耗大           |

表中四列：方式、原理、优点、缺点。

## Service 与 kube-proxy

Pod IP 是临时的，**Service**（ClusterIP）提供稳定的虚拟 IP 与负载均衡：

  - **kube-proxy iptables 模式**：为每个 Service / Endpoint 生成 iptables
    规则（DNAT 到后端 Pod），规则线性匹配，规模大时（数千 Service）更新慢、延迟增加；
  - **IPVS 模式**：内核哈希表，更高效，见 [LVS Nginx
    HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)；
  - **eBPF 模式（Cilium / Calico eBPF）**：在 socket 层 / tc 层直接完成负载均衡，**绕过
    conntrack 与 iptables**，延迟更低；
  - Service
    类型：`ClusterIP`、`NodePort`、`LoadBalancer`、`ExternalName`、Headless；
  - **Ingress / Gateway API**：七层入口，见 [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)。

<!-- end list -->

``` bash
kubectl get svc,endpointslices -A
sudo iptables -t nat -L KUBE-SERVICES -n | head
sudo ipvsadm -Ln | head
sudo conntrack -L | grep 10.96.0.10 | head       # 看 Service 的连接跟踪
kubectl exec -it pod -- nslookup kubernetes.default      # 集群 DNS（CoreDNS）
```

## NetworkPolicy：Pod 级防火墙

默认情况下 Pod 之间**全互通**。**NetworkPolicy** 以标签选择器声明允许的入站 / 出站，由 CNI
实现（Flannel 默认不支持）：

``` yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: db-allow-from-app, namespace: prod }
spec:
  podSelector: { matchLabels: { app: db } }
  policyTypes: [Ingress]
  ingress:
  - from:
    - podSelector: { matchLabels: { app: backend } }
    ports: [{ protocol: TCP, port: 5432 }]
```

先配置每个命名空间的**默认拒绝**，再按需放行，见
[防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)。

## 排错

``` bash
# Pod 之间不通
kubectl get pods -o wide                                    # Pod IP 与所在节点
kubectl exec -it a -- ping -c2 10.244.2.5
kubectl exec -it a -- traceroute -n 10.244.2.5
# 节点上检查
ip route | grep -E "10.244|cali|flannel|cilium"             # 到 Pod 网段的路由
ip -d link show flannel.1                                    # VXLAN 设备：vni、dstport、local
bridge fdb show dev flannel.1                                # VTEP 的 MAC → 节点 IP 映射
sudo tcpdump -ni eth0 'udp port 8472 or udp port 4789' -c 5  # 看到封装的 VXLAN 流量
sudo tcpdump -ni any host 10.244.2.5
# CNI 日志与状态
kubectl -n kube-system get pods -o wide | grep -E "calico|cilium|flannel"
kubectl -n kube-system logs ds/cilium | tail; cilium status; cilium connectivity test; calicoctl node status
journalctl -u kubelet | grep -i cni
```

常见问题：

1.  **Pod 一直 `ContainerCreating`，事件显示 `failed to set up sandbox ...
    CNI`**：CNI 配置 / 二进制缺失、IPAM 地址耗尽（`podCIDR` 用尽）、节点 `NotReady`；
2.  **跨节点 Pod 不通**：节点间 UDP 8472 / 4789（VXLAN）、IPIP 协议 4、BGP 179 被安全组 /
    防火墙拦截；云上"源 / 目的检查"需要关闭（AWS）；
3.  **MTU 不一致**：Overlay 下 Pod MTU 应为物理 MTU − 封装开销，否则大包丢失（"小请求通、大响应卡住"），见
    [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)；
4.  **DNS 偶发 5 秒超时**：conntrack 竞争，使用 NodeLocal DNSCache，见 [conntrack
    连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)；
5.  **Service 访问不通**：Endpoints 为空（标签不匹配）、kube-proxy 异常、NetworkPolicy 拦截；
6.  **Pod 出外网失败**：缺少 SNAT / MASQUERADE（`ip-masq-agent`、云 NAT）；
7.  **Pod CIDR 与节点 / VPC / 对端网络重叠**。

## 选型建议

| 场景                                  | 建议                                          |
| ----------------------------------- | ------------------------------------------- |
| 学习、小集群                              | Flannel（VXLAN）                              |
| 需要网络策略、BGP 与物理网络对接、性能               | **Calico**                                  |
| 追求性能、可观测、L7 策略、替代 kube-proxy / 服务网格 | **Cilium**                                  |
| 公有云托管 K8s                           | **云厂商 CNI**（VPC 原生），按需叠加 Cilium / Calico 策略 |
| 电信 / NFV、多网卡                        | Multus + SR-IOV CNI                         |
| 多租户、固定 IP                           | Kube-OVN                                    |

表中两列：场景、建议。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [网桥 bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)
  - [云网络 VPC 与
    SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)
  - [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)
  - [eBPF 与 XDP
    网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)

## Reference

  - [CNI
    Specification](https://github.com/containernetworking/cni/blob/main/SPEC.md)
  - [Kubernetes - Cluster
    Networking](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
  - [Cilium Documentation](https://docs.cilium.io/)
  - [Calico Documentation](https://docs.tigera.io/calico/latest/about/)
  - [Docker - Networking overview](https://docs.docker.com/network/)
