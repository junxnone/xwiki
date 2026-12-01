-----

| Title     | Network Fat Tree Clos                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:15Z`                               |
| Updated @ | `2026-12-01T15:06:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/699) |

-----

# Fat-Tree 与 Clos 拓扑

传统园区网是"接入 — 汇聚 —
核心"的**三层树形**结构：越往上带宽越集中、收敛比越高，上层设备是瓶颈和单点，且流量主要是**南北向**（用户
↔ 数据中心）。现代数据中心内部（微服务、分布式存储、大数据、AI
训练）以**东西向**流量为主，需要**任意两台服务器之间都有高带宽、低延迟、多路径**的网络。**Clos
网络**与 **Fat-Tree**（胖树）就是为此设计的拓扑，也是今天几乎所有大型数据中心（Google Jupiter、Meta
Fabric、AWS、阿里、字节）的基础。

## Clos 网络的思想

1953 年 Charles Clos
为电话交换提出：用**许多小的、相同的交换单元**分级互联，构成**无阻塞**的大交换网络。数据中心里的体现：

  - 不再用少数昂贵的大型机框交换机，而是用**大量廉价的相同规格的商用交换机**横向扩展（scale-out）；
  - 任意两个端点之间存在**多条等价路径**，用
    [ECMP](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)
    分担流量；
  - 单个设备或链路故障只损失少量带宽（优雅降级）。

## 两层：Leaf-Spine（脊叶架构）

最常见的 **2 层 Clos**：

``` mermaid
flowchart TB
    S1[Spine 1] --- L1[Leaf 1]
    S1 --- L2[Leaf 2]
    S1 --- L3[Leaf 3]
    S2[Spine 2] --- L1
    S2 --- L2
    S2 --- L3
    S3[Spine 3] --- L1
    S3 --- L2
    S3 --- L3
    L1 --- H1[服务器 / 机架 1]
    L2 --- H2[服务器 / 机架 2]
    L3 --- H3[服务器 / 机架 3]
```

图中：每个 **Leaf**（叶，接入交换机，常放在机架顶部 ToR）连接**所有** **Spine**（脊）；服务器接到 Leaf；Leaf
之间不直连，Spine 之间不直连。**任意两台不同机架的服务器之间都恰好是 2 跳（Leaf → Spine → Leaf），且有
$N\_{\\text{spine}}$ 条等价路径**。扩容就是增加 Leaf（加机架）或 Spine（加带宽）。

关键参数：

| 参数                        | 含义                                                                     |
| ------------------------- | ---------------------------------------------------------------------- |
| Leaf 的下行端口数 $d$           | 接服务器的端口                                                                |
| Leaf 的上行端口数 $u$           | 接 Spine 的端口（= Spine 数量）                                                |
| **超售比（Oversubscription）** | $\\dfrac{d \\times \\text{下行速率}}{u \\times \\text{上行速率}}$，1:1 为**无阻塞** |
| Spine 端口数 $k$             | 决定最多能接多少个 Leaf：$N\_{\\text{leaf}}\\le k$                               |

表中两列：参数、含义。

$$ \\text{超售比} = \\frac{d \\times B\_{\\text{下}}}{u \\times
B\_{\\text{上}}} $$

其中：$d$、$u$ 分别是 Leaf 的下行 / 上行端口数；$B\_{\\text{下}}$、$B\_{\\text{上}}$
是对应端口速率。例：Leaf 有 48 个 25G 下行口、8 个 100G
上行口：$\\dfrac{48\\times25}{8\\times100}=1.5:1$。**AI 训练 / 存储集群追求
1:1**，通用业务常用 2:1–3:1 以节省成本。

容量估算：用 $k$ 口交换机构成 2 层 Clos，每个 Leaf 一半端口下行（$k/2$）、一半上行（$k/2$），则最多 $k$ 个
Leaf（每个 Spine 的 $k$ 个端口各接一个 Leaf）：

$$ N\_{\\text{host}} = k \\times \\frac{k}{2} = \\frac{k^2}{2} $$

其中：$k$ 是交换机端口数；$k/2$ 个上行意味着有 $k/2$ 台 Spine；最多 $k$ 个 Leaf；每个 Leaf 带 $k/2$
台服务器。64 口交换机可支撑约 2048 台服务器（1:1 无阻塞）。

## 三层：Fat-Tree（k 元胖树）

更大规模时用**三层 Clos**。**Fat-Tree**（Al-Fares 等，2008，SIGCOMM）是其经典形式：用 **$k$
口相同交换机**构成：

  - $k$ 个 **Pod**；每个 Pod 有 $k/2$ 台 **Edge（接入）** 和 $k/2$ 台
    **Aggregation（汇聚）** 交换机；
  - 每台 Edge 连 $k/2$ 台服务器、$k/2$ 台 Aggregation；
  - 每台 Aggregation 连 $k/2$ 台 Edge 和 $k/2$ 台 **Core（核心）**；
  - Core 共 $(k/2)^2$ 台，每台连接**每个 Pod** 一次。

$$ N\_{\\text{host}} = \\frac{k^3}{4},\\qquad N\_{\\text{switch}} =
\\frac{5k^2}{4},\\qquad N\_{\\text{paths}} =
\\left(\\frac{k}{2}\\right)^2 $$

其中：$k$ 是交换机端口数；$N\_{\\text{host}}$ 是支持的服务器总数；$N\_{\\text{switch}}$
是交换机总数（$k^2/2$ 个 Edge+Agg，加 $k^2/4$ 个
Core）；$N\_{\\text{paths}}$ 是不同 Pod 内两台服务器之间的最短等价路径数。例：$k=48$ → 27648
台服务器、2880 台交换机；$k=64$ → 65536 台服务器。**全部用相同的廉价交换机，且任意两台服务器之间带宽无阻塞**。

实际大型数据中心常称：\*\*Leaf – Spine – Super-Spine（或 Fabric）\*\*多层 Clos，把多个
Pod（每个 Pod 是一个 Leaf-Spine）通过上层 Spine 平面互联（Meta 的 Fabric、Google 的
Jupiter）。

## 与传统三层树对比

| 维度      | 传统 接入-汇聚-核心      | **Clos / Fat-Tree**               |
| ------- | ---------------- | --------------------------------- |
| 设备      | 少量高端大型框式设备       | 大量**相同的盒式**商用交换机                  |
| 扩展方式    | 纵向升级（scale-up）   | **横向扩展**（scale-out）               |
| 路径      | 单一主路径 + STP 阻塞备份 | **多条等价路径同时使用**（ECMP）              |
| 流量模型    | 面向南北向            | **东西向**友好                         |
| 延迟      | 跳数不定             | **固定跳数**，延迟可预测                    |
| 故障影响    | 核心设备故障影响大        | 单设备故障仅损失部分带宽                      |
| 二层 / 三层 | 大二层 + STP        | **三层路由到接入（L3 to the rack）**，无 STP |
| 成本      | 高（专用硬件）          | 低（规模化采购）                          |

表中三列：维度、传统三层树、Clos / Fat-Tree。

## 控制平面：路由与叠加网络

Clos 拓扑用**三层路由**而不是二层交换：

  - **Underlay（承载网）**：每台交换机跑 **BGP**（eBGP，RFC 7938）或 OSPF /
    IS-IS，通告到各机架的路由，等价多路径 ECMP；常见做法是每个 Leaf 一个私有 AS，所有
    Spine 共享一个 AS（详见 [BGP
    基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)、[RIP 与
    OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)）；
  - **Overlay（叠加网络）**：在三层 Underlay 之上用 **VXLAN**（+ **BGP EVPN** 控制平面）或
    Geneve 提供**虚拟二层 / 多租户网络**，让虚拟机 / 容器可以跨机架迁移而保持 IP / MAC，见 [云网络 VPC 与
    SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)；
  - **BFD** 毫秒级检测链路故障，加速收敛；
  - 自动化：Zero-touch 部署、Ansible / Terraform、SONiC 等开放网络 OS。

<!-- end list -->

``` text
# Leaf 的最小 FRR BGP 示例（unnumbered 邻居，每条上行链路直接 BGP）
router bgp 65101
 bgp router-id 10.0.0.101
 neighbor uplinks peer-group
 neighbor uplinks remote-as external
 neighbor swp1 interface peer-group uplinks
 neighbor swp2 interface peer-group uplinks
 address-family ipv4 unicast
  redistribute connected
  maximum-paths 8                 ← ECMP 路径数
```

## 负载均衡与拥塞

Clos 拥有很多等价路径，但**如何把流量分散上去**很关键，见 [ECMP
与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)：

  - **ECMP 按流哈希**：保持同一流不乱序，但**大象流碰撞**会让某些链路拥塞、其他空闲；
  - 改进：**Flowlet**、**逐包喷洒（packet spraying）+
    接收端重排**、**自适应路由**（交换机根据队列深度选路径，InfiniBand
    / 一些以太网芯片）、集中式流量工程、**多路径传输**（MPTCP、QUIC multipath）；
  - **RoCE / AI 训练网络**：要求无损或低丢包，配 **PFC（优先级流控）** + **ECN / DCQCN**
    拥塞控制，要避免 PFC 风暴与死锁；
  - **缓冲区**：浅缓冲交换机 + 端侧拥塞控制（DCTCP 等）常用于数据中心。

## 设计与排错要点

1.  **规划超售比**与 Spine 数量，预留扩展端口（先不接满）；
2.  **路径对称**：同一流的往返应走同一条路径，有状态设备（防火墙、NAT、LB）要放在合适的位置（边界 / 服务 Leaf）；
3.  **故障域**：一个 Pod 内故障不影响其他 Pod；Spine 数量决定单个 Spine
    故障时的带宽损失（$1/N\_{\\text{spine}}$）；
4.  **链路速率匹配**：服务器 25G / 100G，Leaf 到 Spine 100G / 400G；
5.  **检测哈希极化**：多级 ECMP 使用相同哈希函数会让流量不均，不同层使用不同种子；
6.  **观察**：

<!-- end list -->

``` bash
ip route show                                  # Linux 交换机 / 主机上看 ECMP 多路径 nexthop
ip route get 10.2.1.5 from 10.1.1.5 ipproto tcp sport 40000 dport 80 ; # 用不同五元组验证选路
traceroute -n -q 1 10.2.1.5                    # 多次跑，观察不同流走了哪个 Spine
sudo tcpdump -ni swp1 'host 10.2.1.5' -c 10    # 在 Leaf 上行端口抓包
ethtool -S swp1 | grep -i -E "tx_pkts|discard|pfc"
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [ECMP
    与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)
  - [BGP 基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)
  - [云网络 VPC 与
    SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)

## Reference

  - [Al-Fares et al. - A Scalable, Commodity Data Center Network
    Architecture
    (SIGCOMM 2008)](https://dl.acm.org/doi/10.1145/1402958.1402967)
  - [RFC 7938 - Use of BGP for Routing in Large-Scale Data
    Centers](https://www.rfc-editor.org/rfc/rfc7938)
  - [Google - Jupiter
    Rising](https://research.google/pubs/jupiter-rising-a-decade-of-clos-topologies-and-centralized-control-in-googles-datacenter-network/)
  - [Meta - Introducing data center
    fabric](https://engineering.fb.com/2014/11/14/production-engineering/introducing-data-center-fabric-the-next-generation-facebook-data-center-network/)
