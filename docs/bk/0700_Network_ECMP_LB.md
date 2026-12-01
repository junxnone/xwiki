-----

| Title     | Network ECMP LB                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:19Z`                               |
| Updated @ | `2026-12-01T15:06:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/700) |

-----

# ECMP 与负载均衡

**ECMP**（Equal-Cost Multi-Path，等价多路径）让路由器 /
交换机对**同一个目的网段存在多条代价相同的路径**时，同时使用它们转发流量，而不是只选一条。它是数据中心
Clos 拓扑（见 [Fat-Tree 与 Clos
拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)）的转发基础，也是多出口、多线路场景的负载分担手段。

## 工作原理

路由表中同一前缀存在多个下一跳：

``` bash
ip route show 10.2.0.0/16
# 10.2.0.0/16 proto bgp metric 20
#     nexthop via 10.0.1.1 dev swp1 weight 1
#     nexthop via 10.0.2.1 dev swp2 weight 1
#     nexthop via 10.0.3.1 dev swp3 weight 1
#     nexthop via 10.0.4.1 dev swp4 weight 1
```

转发时，设备对每个包提取头部字段（**五元组**：源 / 目的 IP、源 / 目的端口、协议），计算**哈希**，对下一跳数取模选择路径：

$$ \\text{nexthop} = H(\\text{src IP},\\ \\text{dst IP},\\ \\text{src
port},\\ \\text{dst port},\\ \\text{proto}) \\bmod N $$

其中：$H$ 是哈希函数（硬件常用 CRC / Toeplitz / XOR 变种，可配置种子）；$N$
是等价下一跳数量。**同一条流的所有包五元组相同，哈希相同，永远走同一条路径**——因此**不会乱序**；不同的流被"随机"分散到各条路径。

``` mermaid
flowchart LR
    F1["流 A (五元组 A)"] --> R{"路由器 ECMP<br/>hash mod 4"}
    F2["流 B"] --> R
    F3["流 C"] --> R
    F4["流 D"] --> R
    R --> P1[路径 1]
    R --> P2[路径 2]
    R --> P3[路径 3]
    R --> P4[路径 4]
```

图中：每条流按哈希被固定到某条路径；多个流看起来"平均"分配，但并不保证均匀——流越少、越不均匀越明显。

## Linux 上的 ECMP

``` bash
# 静态 ECMP（权重可调）
sudo ip route add 10.2.0.0/16 nexthop via 10.0.1.1 dev eth0 weight 1 nexthop via 10.0.2.1 dev eth1 weight 2
# 哈希策略：0 = 只用 L3（源 / 目的 IP）；1 = L4（五元组）；2 = 内层（隧道）L3；3 = 内层 L4
sysctl net.ipv4.fib_multipath_hash_policy
sudo sysctl -w net.ipv4.fib_multipath_hash_policy=1        # 使用 L4 五元组（默认为 0 的内核常需手工开启）
sudo sysctl -w net.ipv6.fib_multipath_hash_policy=1
ip route get 10.2.1.5 from 10.1.1.5 ipproto tcp sport 40001 dport 80    # 验证某条流走哪个下一跳
# 使用 nexthop 对象（新内核，大型 ECMP 更高效）
sudo ip nexthop add id 1 via 10.0.1.1 dev eth0; sudo ip nexthop add id 2 via 10.0.2.1 dev eth1
sudo ip nexthop add id 100 group 1/2 type resilient buckets 128 idle_timer 60       # 弹性哈希
sudo ip route add 10.2.0.0/16 nhid 100
```

**弹性哈希（resilient
hashing）**：普通"取模"在增减下一跳时会让**大量流重新映射到不同路径**，造成乱序与有状态设备（LB、NAT、防火墙）会话中断；弹性哈希用固定数量的桶，增删下一跳只移动少量桶，影响最小。

## ECMP 的问题

| 问题              | 说明                                      | 缓解                                                 |
| --------------- | --------------------------------------- | -------------------------------------------------- |
| **大象流碰撞**       | 少数大流被哈希到同一条链路，该链路拥塞，其他链路空闲              | 流分割（Flowlet）、逐包喷洒、自适应路由、集中调度、MPTCP / QUIC 多路径      |
| **哈希极化**        | 多级 ECMP 使用相同哈希，上一级选择了某路径的流在下一级仍会集中到同一路径 | 各层使用**不同哈希种子 / 字段**                                |
| **流少哈希不均**      | 流数量不足以统计平均                              | 增加流（多连接）、调整字段（加上端口）                                |
| **加权与不对称**      | 链路带宽不一致                                 | 加权 ECMP（WCMP）                                      |
| **有状态设备**       | 路径变化后会话落到别的设备                           | 弹性哈希、会话同步、对称哈希                                     |
| **路径不对称**       | 去、回包走不同路径，防火墙看到半个连接                     | 对称哈希（源目互换结果相同）                                     |
| **隧道流量熵不足**     | VXLAN / GRE 外层五元组几乎相同                   | VXLAN 把内层流哈希放入**外层 UDP 源端口**；IPv6 用 **Flow Label** |
| **RDMA / RoCE** | UDP 单一目的端口，流少且大                         | 在 QP 上变化源端口、自适应路由                                  |

表中三列：问题、说明、缓解。

### Flowlet 与自适应路由

**Flowlet**：同一条流中，当两个包间隔大于路径延迟差时，可以把后面的包安全地换到另一条路径而**不会乱序**——介于"按流"和"按包"之间的折中（CONGA、LetFlow）。**自适应路由
/ 包喷洒**根据队列深度或链路利用率动态选路，需要接收端能容忍乱序（InfiniBand、Ultra Ethernet）。

## 负载均衡的几个层次

"负载均衡"在网络中有多个层面，ECMP 只是最底层：

| 层次               | 机制                                                                               | 粒度              | 例子                                                                                   |
| ---------------- | -------------------------------------------------------------------------------- | --------------- | ------------------------------------------------------------------------------------ |
| **链路层**          | 链路聚合 LACP 哈希，见 [链路聚合 LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP) | 流               | bond、Port-Channel                                                                    |
| **网络层**          | **ECMP**                                                                         | 流 / 包 / Flowlet | 路由器、交换机、Linux                                                                        |
| **DNS**          | 轮询 / 加权 / 地理 / 健康检查解析                                                            | 域名查询            | Route 53、GeoDNS                                                                      |
| **传输层（L4 负载均衡）** | 按 IP + 端口分发连接                                                                    | 连接              | LVS、云 NLB，见 [4 层与 7 层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB) |
| **应用层（L7 负载均衡）** | 按 HTTP 头 / URL / Cookie 分发请求                                                     | 请求              | Nginx、HAProxy、Envoy                                                                  |
| **客户端**          | 客户端自己选后端（服务发现 + 轮询 / 一致性哈希）                                                      | 请求              | gRPC 客户端 LB、Ribbon                                                                   |
| **任播 Anycast**   | 同一 IP 多地通告，BGP 引导到最近                                                             | 流               | CDN、DNS 根                                                                            |

表中四列：层次、机制、粒度、例子。**大规模架构常把它们串联**：Anycast / DNS → 四层 LB（ECMP + 一致性哈希，如
Maglev / Katran）→ 七层 LB → 应用实例。

## 一致性哈希与 L4 负载均衡中的 ECMP

L4 LB 集群常用 **ECMP 把流量散到多台 LB 节点**，每台 LB 再做**一致性哈希**选后端：这样 LB
节点增减时，大部分连接仍映射到同一后端，**LB 无需同步连接表**（Maglev
哈希、Rendezvous 哈希）。

## 验证与排错

``` bash
# 查看多路径是否生效、流量分布
ip -s -d route show 10.2.0.0/16
for i in $(seq 1 20); do ip route get 10.2.1.5 from 10.1.1.5 ipproto tcp sport $((40000+i)) dport 443 | grep -o 'dev [a-z0-9]*'; done | sort | uniq -c
# 各链路收发包统计是否均衡
watch -n1 "ip -s link show swp1 | grep -A1 RX; ip -s link show swp2 | grep -A1 RX"
iperf3 -c 10.2.1.5 -P 32                              # 多并发流观察分布；-P 1 只会走一条
mtr -rwn -c 50 10.2.1.5                               # 路径可能因流而异
sudo tcpdump -ni eth0 -c 20 'dst net 10.2.0.0/16'
# 检查某个流是否被哈希到拥塞的链路：改变源端口重测延迟
for p in 40001 40002 40003 40004; do hping3 -S -p 443 -s $p -c 3 10.2.1.5 | tail -2; done
```

常见问题：

1.  **流量不均衡**：流太少、哈希策略仅用 L3（`fib_multipath_hash_policy=0`）、大象流；
2.  **增减链路造成连接重置 / 乱序**：使用弹性哈希或 `nexthop group resilient`；
3.  **非对称路径导致防火墙丢包**：对称哈希或把有状态设备放在汇聚点；
4.  **某条路径故障未被发现**：BFD / 链路检测，设备在下一跳不可达时从 ECMP 组摘除；
5.  **哈希种子相同导致极化**：上下级设备使用不同的哈希种子 / 字段。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [Fat-Tree 与 Clos
    拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)
  - [4 层与 7
    层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)
  - [静态路由与默认网关](https://junxnone.github.io/xwiki/#/0591_Network_Static_Route)

## Reference

  - [RFC 2992 - Analysis of an Equal-Cost Multi-Path
    Algorithm](https://www.rfc-editor.org/rfc/rfc2992)
  - [CONGA: Distributed Congestion-Aware Load
    Balancing](https://dl.acm.org/doi/10.1145/2619239.2626316)
  - [Maglev: A Fast and Reliable Software Network Load
    Balancer](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
  - [Linux kernel - nexthop objects / resilient
    groups](https://man7.org/linux/man-pages/man8/ip-nexthop.8.html)
