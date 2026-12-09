-----

| Title     | Hardware Network Stack                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:51:01Z`                               |
| Updated @ | `2026-12-09T10:58:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/752) |

-----

# 网络性能：TCP 栈 DPDK XDP 数据中心拓扑与 InfiniBand

数据中心里网络往往是系统扩展性的瓶颈。本文从硬件视角讲四项：**TCP 协议栈的性能与拥塞控制**，**DPDK/XDP
的内核旁路与快速路径**，**数据中心网络拓扑（Fat-Tree）**，**InfiniBand
的子网与路由**。网络基础见《[网卡 NIC](/0442_Hardware_Network_NIC)》《[RDMA 与
InfiniBand](/0443_Hardware_Network_RDMA)》，协议见《[TCP](/0570_Network_TCP_Header)》系列。

## TCP 协议栈性能与拥塞控制

单条 TCP 连接的吞吐上限：

$$ \\text{Throughput} \\le \\frac{\\text{Window}}{\\text{RTT}} $$

其中：Window 为发送窗口（受接收窗口与拥塞窗口限制），RTT 为往返时间。**带宽时延积（BDP）** $= \\text{带宽}
\\times \\text{RTT}$：窗口要大于 BDP 才能占满链路（100 Gbps、RTT 1 ms 的 BDP 约 12.5
MB）。

| 调优项          | 说明                                                                                                     |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| 套接字缓冲        | `net.core.rmem_max`、`wmem_max`，`net.ipv4.tcp_rmem/tcp_wmem`（自动调优范围）；窗口缩放（RFC 1323）默认开启                 |
| **卸载**       | 网卡的 **TSO/GSO**（发送大段由硬件切分）、**GRO/LRO**（接收合并）、校验和卸载；减少每包 CPU 开销，见《[网卡 NIC](/0442_Hardware_Network_NIC)》 |
| **多队列与 RSS** | 把不同流分到不同核；RPS/RFS/XPS，见《[调度 中断亲和](/0730_Hardware_CPU_Scheduling)》                                      |
| **MTU**      | 巨型帧（9000）减少每字节的包处理开销，见《[MTU 与巨型帧](/0613_Network_MTU_Jumbo)》                                            |
| 中断合并         | 吞吐与延迟的折中                                                                                               |
| 内存拷贝         | 传统路径有内核到用户的拷贝；`sendfile`、`splice`、`MSG_ZEROCOPY`、`io_uring` 的零拷贝发送；**TCP 接收零拷贝**（`mmap` 方式）            |
| CPU 亲和与 NUMA | 应用线程、网卡中断、内存在同一 NUMA 节点，见《[NUMA](/0158_Hardware_NUMA)》                                                 |
| **单核瓶颈**     | 单个流常被一个核的软中断处理能力限制（几十 Gbps 量级），需要多流或卸载                                                                 |

表中两列：「调优项」「说明」。**拥塞控制**见《[TCP 拥塞控制](/0575_Network_TCP_Congestion)》：

| 算法                    | 思路                                                          |
| --------------------- | ----------------------------------------------------------- |
| **CUBIC**（Linux 默认）   | 丢包驱动，窗口按三次函数增长，适合高 BDP                                      |
| **BBR**               | **模型驱动**：估计瓶颈带宽与最小 RTT，按模型发送，对浅缓冲与随机丢包更稳，但与 CUBIC 共存的公平性有争议 |
| **DCTCP**             | 数据中心，使用 **ECN 标记的比例**调节窗口，低队列延迟                             |
| **Swift、HPCC、TIMELY** | 数据中心里基于延迟或\*\*带内遥测（INT）\*\*的控制，用于 RDMA 与大规模集群               |

表中两列：「算法」「思路」。**数据中心特点**：RTT 微秒级，交换机缓冲浅，**incast**（多发一收）引发突发丢包；用
ECN、PFC（优先级流控，无损以太网）、拥塞通知，**RoCE** 需要谨慎配置，见《[RDMA 与
InfiniBand](/0443_Hardware_Network_RDMA)》。排障见《[TCP
排障](/0580_Network_TCP_Troubleshooting)》，工具 `ss
-ti`、`iperf3`、`ethtool -S`、`nstat`。

## DPDK 与 XDP

**问题**：内核协议栈每包的开销（中断、系统调用、内存分配、拷贝、锁）限制了小包的处理速率（百万 pps 量级）。**旁路**方案：

| 技术                                   | 做法                                                                                | 特点                                                                                                           |
| ------------------------------------ | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **DPDK**（Data Plane Development Kit） | 用户态 \*\*PMD（轮询模式驱动）\*\*直接操作网卡队列（通过 VFIO/UIO），**忙轮询**收发包，**大页**内存池、无锁环、批处理、CPU 独占核 | 单核千万 pps 级；完全绕过内核，要自己实现协议栈（或用 VPP、F-Stack 等）；占满核；见《[DPDK](/0696_Network_DPDK)》                               |
| **XDP**（eXpress Data Path）           | 在**网卡驱动收包的最早位置**运行 **eBPF 程序**，可 `XDP_DROP`、`XDP_PASS`、`XDP_TX`、`XDP_REDIRECT`    | 留在内核内，与内核协议栈**共存**，DDoS 过滤、负载均衡（Katran、Cilium）；部分驱动支持 **native**，其余 generic 较慢，**offload** 模式可在 SmartNIC 上运行 |
| **AF\_XDP**                          | 把 XDP 重定向来的帧**零拷贝地交给用户态**（UMEM 环）                                                 | 介于 XDP 与 DPDK 之间，用标准内核驱动获得接近 DPDK 的性能                                                                        |
| **io\_uring 网络**                     | 异步套接字操作，批量                                                                        | 减少系统调用，见《[存储进阶 io\_uring](/0734_Hardware_Storage_Advanced)》                                                  |
| **RDMA / Kernel bypass**             | 硬件完成传输                                                                            | 见《[RDMA](/0443_Hardware_Network_RDMA)》                                                                       |

表中三列：「技术」「做法」「特点」。**选择**：**需要完整 Linux 网络功能**用
XDP/AF\_XDP；**极致线速的用户态数据面**（路由、网关、vSwitch）用
DPDK；**一般应用**优化套接字参数与卸载即可。**硬件要点**：网卡的多队列与
RSS、大页（见《[大页](/0375_Hardware_Memory_HugePage)》）、CPU 核隔离与
NUMA 亲和（见《[核隔离](/0730_Hardware_CPU_Scheduling)》）、PCIe 带宽（单张 100G 网卡需要
PCIe 4.0 x16 或 5.0 x8 以上，见《[规格表单位外形与术语](/0720_Hardware_Spec_Reading)》）。

## 数据中心网络拓扑 Fat-Tree

**传统三层树**（接入-汇聚-核心）存在**收敛比（oversubscription）**：越往上带宽越少，东西向流量大时核心成为瓶颈。**Clos
与 Fat-Tree**：用大量**同构的小交换机**构建**多级、多路径**网络，提供**全二分带宽（rearrangeably
non-blocking）**。

``` mermaid
flowchart TB
    C1["核心 Core"] --- A1["汇聚 Aggregation"]
    C1 --- A2["汇聚 Aggregation"]
    A1 --- E1["接入 Edge / ToR"]
    A1 --- E2["接入 Edge / ToR"]
    A2 --- E1
    A2 --- E2
    E1 --- S1["服务器"]
    E2 --- S2["服务器"]
```

图中：每台接入交换机（ToR）连到多台汇聚交换机，汇聚连到多台核心，**任意两台服务器之间有多条等价路径**。**$k$-ary
Fat-Tree** 用 $k$ 端口的交换机：共 $k$ 个 pod，每 pod $k/2$ 个接入与 $k/2$ 个汇聚，核心
$(k/2)^2$ 台，支持 $k^3/4$ 台服务器；$k=48$ 时约 27 648 台。

| 概念                  | 说明                                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| **Leaf-Spine**      | 现代数据中心的常见两级 Clos：叶（ToR）与脊（Spine）全连接；容量不足时加一层 Super-spine（三级）                                        |
| **ECMP**            | 等价多路径路由，按流哈希选路径；**哈希冲突**使部分链路拥塞，用**自适应路由、包喷洒（packet spraying）**、流 flowlet 缓解（AI 集群尤其重视）             |
| **收敛比**             | 例如 3:1 表示上行带宽是下行的 1/3；AI 训练网络通常要求 **1:1（无收敛）**                                                      |
| **Rail-optimized**  | AI 集群：每台服务器的第 $i$ 张网卡连到第 $i$ 个「rail」交换机组，使同序号 GPU 之间只经一跳，配合 NCCL 的拓扑                                |
| **Dragonfly、Torus** | HPC 常用，Dragonfly 用全局长链路组间互连，Torus 如 TPU 的 3D 环面，见《[TPU 与 XLA](/0744_Hardware_Accelerator_Advanced)》 |
| 布线与光模块              | 规模大时布线复杂，光模块占成本与故障，见《[网络进阶 光模块与线缆](/0753_Hardware_Network_Advanced)》                                |
| 可靠性                 | 多路径提供冗余，交换机故障自动绕行；BGP 或专有路由                                                                         |

表中两列：「概念」「说明」。**对应用的含义**：同机架（同 ToR）内通信延迟最低；跨 pod
的延迟与哈希冲突更高；**调度器应感知拓扑**，把通信密集任务放在邻近节点；集合通信的算法与拓扑配合，见《[集合通信
AllReduce 与带宽模型](/0763_Hardware_AI_Training_Parallel)》。

## InfiniBand 子网与路由

**InfiniBand（IB）**是为 HPC 与 AI 设计的**无损、低延迟**互连，见《[RDMA 与
InfiniBand](/0443_Hardware_Network_RDMA)》。

| 概念                       | 说明                                                                                                                             |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **子网（Subnet）**           | 一组由 IB 交换机互连的端点（HCA 的**端口**）；\*\*子网管理器（SM，如 OpenSM、UFM）\*\*负责发现拓扑、分配地址、计算并下发路由                                                 |
| **LID**                  | 本地标识符，子网内的 16 位地址，由 SM 分配；交换机用 LID 转发（**线性转发表 LFT**）                                                                           |
| **GID**                  | 全局标识符（128 位，类似 IPv6），用于跨子网路由与 RoCE                                                                                             |
| **路由算法**                 | **Min-Hop**、**Up/Down**（避免死锁）、**Fat-Tree（FTree）路由**（针对 fat-tree 拓扑做均衡）、**DFSSSP**、**LASH**、自适应路由（AR，交换机硬件按拥塞选端口，需要 NVIDIA 的支持） |
| **虚拟通道 VL 与 SL**         | 服务级别 SL 映射到虚拟通道 VL，不同流量类互不阻塞，并用于**避免路由死锁**                                                                                     |
| **信用流控**                 | 链路层的基于信用（credit）的流控，**天然无丢包**；与以太网的 PFC 不同                                                                                     |
| **分区（Partition，P\_Key）** | 类似 VLAN 的隔离                                                                                                                    |
| **速率**                   | SDR、DDR、QDR、FDR、EDR（100 Gb/s）、HDR（200）、**NDR（400）**、XDR（800）；常见 4x 链路；QSFP/OSFP 接口                                             |
| **SHARP**                | 交换机内聚合（In-Network Computing），在网络中做 AllReduce 的归约，降低流量与延迟                                                                       |
| **管理与诊断**                | `ibstat`、`ibstatus`、`iblinkinfo`、`ibnetdiscover`、`ibdiagnet`、`perfquery`、`ib_write_bw`/`ib_send_lat`（perftest）、`opensm`、UFM 平台 |

表中两列：「概念」「说明」。**排障思路**：`ibstat` 看端口是否 Active 与速率；`perfquery`
看错误计数（**SymbolErrors、LinkDowned、PortRcvErrors**，增长说明线缆或光模块有问题）；`ibdiagnet`
做整网检查；用 `ib_write_bw` 测点对点带宽；检查 **MTU**（IB 的 MTU 与以太网不同，常见 4096）、**PCIe
链路宽度与速率**；多网卡时的 GPU-NIC 亲和。**与以太网（RoCE）的取舍**：IB 成熟、延迟低、集合通信加速；RoCE
利用以太网生态与成本，但需要精细的 ECN/PFC 配置；新的 **Ultra Ethernet** 试图解决以太网在 AI
场景的问题，见《[网络进阶 Ultra Ethernet](/0753_Hardware_Network_Advanced)》。

## 相关文章

  - 网络学习路径见《[网络学习路径](/0602_Network_Learning_Path)》；性能指标见《[网络性能指标](/0601_Network_Performance_Metrics)》。

## Reference

  - Al-Fares et al., *A Scalable, Commodity Data Center Network
    Architecture*, SIGCOMM 2008
  - [DPDK Documentation](https://doc.dpdk.org/)；[XDP
    Tutorial](https://github.com/xdp-project/xdp-tutorial)
  - [BBR: Congestion-Based Congestion
    Control](https://queue.acm.org/detail.cfm?id=3022184)
  - [NVIDIA InfiniBand
    Documentation](https://docs.nvidia.com/networking/)
