-----

| Title     | Hardware Network NIC                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:38Z`                               |
| Updated @ | `2026-11-29T15:32:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/442) |

-----

# 网卡 NIC

**网卡（NIC，Network Interface Controller）** 是服务器与网络之间的硬件接口。在 AI
集群和高并发服务里，**网卡速率（100/200/400
GbE）、卸载能力和中断/队列配置**常常决定整体吞吐与尾延迟。本文介绍网卡的组成、速率与
PCIe 带宽匹配、常见卸载功能、驱动与队列调优，以及 SmartNIC/DPU。需要绕过内核的高性能通信见《[RDMA 与
InfiniBand](/0443_Hardware_Network_RDMA)》，板级总线见《[板级互连](/0444_Hardware_Board_Interconnect)》。

## 收发路径

``` mermaid
flowchart LR
    APP["应用 socket"] --> K["内核协议栈<br/>TCP/IP"]
    K --> DRV["网卡驱动<br/>Tx/Rx 队列 (环形缓冲)"]
    DRV -->|DMA| NIC["网卡 MAC + PHY"]
    NIC --> LINK["网线 / 光模块"]
    LINK -.->|接收方向反过来| NIC
    NIC -.->|MSI-X 中断 / 轮询| DRV
```

图中：

  - 发送：应用写 socket，内核协议栈封包，驱动把描述符放入 **Tx 环形队列**，网卡通过 **DMA** 直接从内存取走数据发送；
  - 接收：网卡把报文 DMA 到内存的 **Rx 队列**，再通过 **MSI-X 中断**（或轮询）通知 CPU；
  - 关键性能点在于：**每包 CPU 开销（中断、拷贝、协议栈）**，卸载与旁路方案都是在减少这部分开销。

## 速率与 PCIe 带宽

网卡要通过 PCIe 与主机交换数据，**PCIe 链路带宽必须不小于网卡线速**，否则网卡跑不满：

| 网卡速率    | 单向数据带宽（约） | 所需 PCIe（典型）         |
| ------- | --------- | ------------------- |
| 10 GbE  | 1.25 GB/s | Gen3 x4 及以上         |
| 25 GbE  | 3.1 GB/s  | Gen3 x8             |
| 100 GbE | 12.5 GB/s | Gen3 x16 或 Gen4 x16 |
| 200 GbE | 25 GB/s   | Gen4 x16 / Gen5 x8  |
| 400 GbE | 50 GB/s   | Gen5 x16            |

表中三列：「网卡速率」是链路标称速率；「单向数据带宽」是速率除以 8 的换算；「所需 PCIe」是能承载线速的典型接口。PCIe
各代带宽的计算见《[板级互连](/0444_Hardware_Board_Interconnect)》。**双口网卡**两个口同时满速时，PCIe
总需求翻倍，需特别注意。

### 线速下的包速率

小包场景下瓶颈是**每秒包数（pps）** 而不是带宽。以太网每个帧在线路上除了帧本身，还有 **前导码 + 帧间隙共 20 字节**的开销：

$$ \\text{pps} = \\frac{R}{8,(L + 20)} $$

其中：

  - $R$：链路速率，单位 bit/s（如 $10^{10}$ 表示 10 GbE）；
  - $L$：以太网帧长，单位字节（含 14 字节头和 4 字节 FCS，最小 64 字节）；
  - $20$：前导码（8 字节）与帧间隙（12 字节）合计，不属于帧但占用线路时间；
  - $\\text{pps}$：每秒能收发的包数。

例：10 GbE、64 字节小包，$\\text{pps} = 10^{10}/(8\\times 84)\\approx
14.88\\text{ Mpps}$。单核每个包只有约 67 ns 的处理时间，所以**普通内核协议栈难以线速处理小包**，需要
DPDK/XDP 或硬件卸载。

## 常见硬件卸载

| 功能                             | 作用                                                                     |
| ------------------------------ | ---------------------------------------------------------------------- |
| **校验和卸载（Checksum Offload）**    | 网卡计算/校验 IP、TCP、UDP 校验和，省 CPU                                           |
| **TSO / GSO（分段卸载）**            | CPU 交给网卡一个大包（最大 64 KB），由网卡切成 MTU 大小的报文，降低每包开销                          |
| **LRO / GRO（接收合并）**            | 把多个接收小包合并为一个大包再交给协议栈                                                   |
| **RSS（接收端扩展）**                 | 对流的五元组做哈希，**把不同流分到不同接收队列和 CPU 核**，实现多核并行                               |
| **中断合并（Interrupt Coalescing）** | 攒一批包或等一小段时间再中断，**用延迟换吞吐**                                              |
| **SR-IOV**                     | 把一个物理网卡虚拟成多个 VF 直通给虚拟机，见《[CPU 虚拟化](/0417_Hardware_CPU_Virtualization)》 |
| **VLAN / VXLAN 卸载**            | 封装/解封装由网卡完成，云网络常用                                                      |
| **Flow Steering / ntuple**     | 按规则把指定流导向指定队列                                                          |

表中两列：「功能」是技术名称，「作用」说明收益。RSS 与中断亲和性配合 NUMA 放置最有效：**把网卡所在 NUMA
节点的核分配给处理它的应用**，见《[NUMA](/0158_Hardware_NUMA)》。

## 查看与调优命令

``` bash
ip -s link show eth0              # 收发统计、错误与丢包
ethtool eth0                      # 速率、双工、链路状态
ethtool -i eth0                   # 驱动与固件版本
ethtool -k eth0                   # 查看各种卸载功能开关
ethtool -l eth0                   # 队列数（combined）
ethtool -L eth0 combined 8        # 设置队列数
ethtool -g eth0                   # Ring buffer 大小
ethtool -G eth0 rx 4096 tx 4096   # 增大环形缓冲，缓解突发丢包
ethtool -c eth0                   # 中断合并参数
ethtool -S eth0                   # 网卡硬件统计（丢包原因）
cat /proc/interrupts | grep eth0  # 中断分布到哪些核
```

要点：

  - **丢包先看 `ethtool -S` 与 `ip -s link`**：`rx_missed`/`rx_no_buffer`
    一类计数增长，常说明 Ring buffer 太小或 CPU 处理不过来；
  - **队列数一般与处理核数匹配**，并把中断亲和性（`/proc/irq/*/smp_affinity`）绑定到网卡所在 NUMA
    节点的核；
  - **低延迟场景关闭或降低中断合并**，高吞吐场景则开启；
  - **Jumbo Frame（MTU 9000）** 可降低每字节的包处理开销，但需整条链路都支持。

## 绕过内核：DPDK 与 XDP

| 方案             | 思路                              | 特点                        |
| -------------- | ------------------------------- | ------------------------- |
| **DPDK**       | 用户态轮询驱动（PMD），独占核，直接访问网卡队列，用大页内存 | 极高 pps；独占 CPU 核，需要自己实现协议栈 |
| **XDP / eBPF** | 在驱动层最早位置运行 eBPF 程序，可丢弃/转发/重定向   | 不离开内核，部署灵活；适合防火墙、负载均衡     |
| **AF\_XDP**    | XDP 把包零拷贝交给用户态 socket           | 介于两者之间                    |

表中三列：「方案」是技术名称，「思路」是实现方式，「特点」是取舍。

## SmartNIC 与 DPU

**SmartNIC / DPU（Data Processing Unit）** 在网卡上集成了可编程处理器（Arm 核、FPGA
或专用流水线），把**网络、存储、安全**这些基础设施任务从主机 CPU **卸载**到网卡上：

  - 例如 NVIDIA BlueField、Intel IPU、AMD Pensando；
  - 虚拟交换（OVS）、加密（IPsec/TLS）、NVMe-oF 目标端、防火墙可在 DPU 上运行，**把主机的 CPU
    完整留给租户**；
  - 属于专用加速器的一类，见《[专用加速器概览](/0441_Hardware_Accelerator)》。

## 小结

  - 网卡线速需要匹配的 **PCIe 带宽**，小包场景看 **pps**；
  - 卸载（TSO/GRO/RSS/校验和）和**队列 + 中断亲和性**是调优主线；
  - 需要极致延迟/CPU 效率时用 **DPDK/XDP**，或转向 **RDMA**；
  - 排查问题的整体思路见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

  - [Linux kernel: Scaling in the Linux Networking
    Stack](https://www.kernel.org/doc/html/latest/networking/scaling.html)
  - [DPDK 文档](https://doc.dpdk.org/guides/)
