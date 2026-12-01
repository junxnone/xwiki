-----

| Title     | Network DPDK                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:05:56Z`                               |
| Updated @ | `2026-12-01T15:05:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/696) |

-----

# DPDK

**DPDK**（Data Plane Development Kit）是一套用于**高速包处理**的用户态库和驱动：**绕过 Linux
内核协议栈**，在用户态直接**轮询**网卡收发包，达到**单核千万 pps** 量级。它是 NFV、软件路由器 / 防火墙 /
负载均衡（如 OVS-DPDK、VPP、TRex）、5G UPF、电信与云数据面的基础。与内核内的替代方案 [eBPF 与 XDP
网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP) 互为补充。

## 为什么内核协议栈慢

处理一个包，内核路径上存在大量**每包开销**：

  - **中断**与上下文切换（硬中断 → 软中断 → 用户态）；
  - **内存分配**与 `sk_buff` 管理；
  - **数据拷贝**：网卡 → 内核缓冲 → 用户缓冲；
  - **锁**与缓存失效（多核共享数据）；
  - **系统调用**往返（用户态 ↔ 内核态）；
  - 通用协议栈的层层处理（netfilter、路由、conntrack）。

线速 10 Gbit/s 的最小帧：

$$ \\text{pps}\_{\\max} = \\frac{10^{10}}{(64+20)\\times 8} \\approx
14.88\\ \\text{Mpps} $$

其中：64 是最小以太网帧字节数；20 是前导码 + 帧间隙；乘 8 转成比特。也就是说**每个包只有约 67 ns**（3 GHz CPU 约
200 个时钟周期）可用——内核协议栈通常用不了这么快，DPDK 的设计目标就是在这个预算内处理完一个包。

## DPDK 的核心思想

``` mermaid
flowchart LR
    NIC["网卡 (用户态 PMD 驱动)"] -- "DMA 直接写入" --> RING["大页内存中的 mbuf 池 + 无锁 ring"]
    RING --> CORE1["专用 CPU 核 1：轮询收包 + 处理"]
    RING --> CORE2["专用 CPU 核 2：..."]
    CORE1 --> TX["轮询发送队列"]
    CORE2 --> TX
```

图中：网卡被**从内核解绑**，由用户态的**轮询模式驱动（PMD）**直接管理；包通过 DMA 写入预分配的**大页内存**中的
`mbuf`；专用 CPU
核**忙轮询**接收队列，处理后直接写发送队列——**没有中断、没有系统调用、没有拷贝（零拷贝）、没有锁（每核独立队列
/ 无锁环）**。

关键技术：

| 技术                                  | 作用                                   |
| ----------------------------------- | ------------------------------------ |
| **轮询模式驱动（PMD）**                     | 用户态忙轮询收发包，消除中断开销与延迟抖动（代价：核 100% 占用）  |
| **大页内存（HugePages）**                 | 2 MB / 1 GB 页，减少 TLB miss 与页表开销      |
| **零拷贝 + mbuf 池**                    | 预分配包缓冲，避免运行时分配；DMA 直接到用户内存           |
| **无锁环形队列（rte\_ring）**               | 核间 / 线程间传递包，无需锁                      |
| **CPU 亲和与独占（`isolcpus`、`taskset`）** | 数据面核不被内核调度干扰                         |
| **NUMA 感知**                         | 网卡、内存、核在同一节点                         |
| **批处理（burst）**                      | 一次收发 32 个包，摊薄函数调用与缓存开销               |
| **向量化（SIMD）**                       | 并行处理多个包 / 字段，如 VPP 的向量化图节点           |
| **硬件卸载**                            | 校验和、RSS、Flow Director、rte\_flow 匹配动作 |

表中两列：技术、作用。

## 程序模型与最小示例

DPDK 应用先初始化 EAL（环境抽象层），然后在绑定核上跑收发循环：

``` c
// 简化的转发循环（l2fwd 风格）
#include <rte_eal.h>
#include <rte_ethdev.h>
#include <rte_mbuf.h>
#define BURST 32

static int lcore_main(void *arg) {
    uint16_t port = 0;
    struct rte_mbuf *bufs[BURST];
    for (;;) {                                                             // 忙轮询
        uint16_t nb_rx = rte_eth_rx_burst(port, 0, bufs, BURST);           // 从队列 0 收最多 32 个包
        if (nb_rx == 0) continue;
        /* 处理：读写 rte_pktmbuf_mtod(bufs[i], struct rte_ether_hdr *) 等 */
        uint16_t nb_tx = rte_eth_tx_burst(port ^ 1, 0, bufs, nb_rx);       // 从另一端口发出
        for (uint16_t i = nb_tx; i < nb_rx; i++) rte_pktmbuf_free(bufs[i]);   // 未发出的释放
    }
    return 0;
}
int main(int argc, char **argv) {
    rte_eal_init(argc, argv);                                              // EAL：大页、核、PCI 设备
    /* 创建 mempool、配置端口与队列、rte_eth_dev_start ... */
    rte_eal_mp_remote_launch(lcore_main, NULL, SKIP_MAIN);
    rte_eal_mp_wait_lcore();
}
```

## 环境准备与运行

``` bash
# 1. 大页
echo 2048 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
mount | grep huge; grep Huge /proc/meminfo
# 2. 隔离 CPU：内核启动参数  isolcpus=2-7 nohz_full=2-7 rcu_nocbs=2-7 default_hugepagesz=1G hugepagesz=1G hugepages=8 iommu=pt intel_iommu=on
# 3. 把网卡绑定到用户态驱动（vfio-pci 推荐，需要 IOMMU）
sudo modprobe vfio-pci
sudo dpdk-devbind.py --status
sudo dpdk-devbind.py -b vfio-pci 0000:03:00.0              # 绑定后该网卡从内核消失（ip link 里看不到）
# 4. 运行测试程序
sudo dpdk-testpmd -l 0-3 -n 4 -- -i --nb-cores=2 --rxq=2 --txq=2     # 交互式包转发测试
#   testpmd> start / show port stats all / set fwd mac
sudo dpdk-l2fwd -l 2-3 -n 4 -- -p 0x3 -q 1
```

绑定回内核：`dpdk-devbind.py -b ixgbe 0000:03:00.0`。**Mellanox / NVIDIA（mlx4 /
mlx5）网卡使用"旁路"（bifurcated）驱动**，不需要从内核解绑，与内核共存。

## 生态：基于 DPDK 的项目

| 项目                                    | 用途                            |
| ------------------------------------- | ----------------------------- |
| **OVS-DPDK**                          | Open vSwitch 的用户态数据面，云虚拟交换机   |
| **VPP（FD.io）**                        | 向量化包处理框架，软件路由器 / vSwitch / 5G |
| **TRex**                              | 流量生成与测试（Cisco）                |
| **Pktgen-DPDK**                       | 高速包生成器                        |
| **DPDK + Snort / Suricata / Zeek**    | 高速 IDS / 流量分析                 |
| **mTCP、F-Stack、Seastar（DPDK 后端）**     | 用户态 TCP/IP 协议栈                |
| **Katran、Maglev 类 LB**（部分用 XDP）       | 四层负载均衡                        |
| **5G UPF（free5GC、vendors）、vBNG、vEPC** | 电信数据面                         |
| **DPVS（爱奇艺）**                         | 基于 DPDK 的 LVS                 |

表中两列：项目、用途。

## DPDK、内核与 XDP 的取舍

| 维度     | 内核协议栈                   | **XDP / AF\_XDP**     | **DPDK**                        |
| ------ | ----------------------- | --------------------- | ------------------------------- |
| 性能     | 数 Mpps                  | 十几–二十 Mpps / 核        | **最高**，每核可达 20–40+ Mpps         |
| 与内核集成  | **完整**（路由、防火墙、工具、套接字）   | **好**（可 PASS 回内核）     | 无：需自行实现或使用用户态协议栈                |
| 网卡占用   | 共享                      | 共享                    | 独占（多数驱动）                        |
| CPU 占用 | 按需                      | 按需（XDP）/ 可轮询（AF\_XDP） | **轮询核 100%**，空载也满               |
| 延迟抖动   | 受调度、中断影响                | 较小                    | **最低且稳定**                       |
| 调试与工具  | tcpdump、ss、iptables 全可用 | bpftool、部分工具          | 需专用工具（`dpdk-pdump`、`proc-info`） |
| 开发难度   | 低                       | 中                     | **高**（内存、NUMA、无标准套接字）           |
| 部署运维   | 简单                      | 需新内核                  | 大页、核隔离、驱动绑定，复杂                  |
| 适用     | 通用                      | DDoS 过滤、LB、可观测、容器网络   | 电信 / NFV、交易、专用网关、高速测试仪          |

表中四列：维度、内核协议栈、XDP / AF\_XDP、DPDK。

经验：**先用内核优化（RSS、offload、XDP）**，在确实要达到极限、有专用核与专用网卡可用时才考虑 DPDK。

## 注意事项

1.  **没有内核协议栈**：ARP、ICMP、路由、TCP 都要自己实现或使用 KNI / TAP
    把控制流量送回内核（`virtio-user`、`net_tap` PMD）；
2.  **轮询耗电**：数据面核常驻 100%，无流量也一样；DPDK 提供 `rte_power` / `l3fwd-power`
    做频率与中断混合模式（interrupt mode）；
3.  **安全与权限**：需要 root / vfio 权限；IOMMU 是隔离 DMA 的关键，不开 IOMMU 的 `uio`
    方式有风险；
4.  **虚拟机中使用**：用 virtio（vhost-user）或 SR-IOV VF 直通，见 [SR-IOV
    与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)；
5.  **版本**：DPDK 每年发布 LTS（如 22.11、23.11、24.11），API 有变更，应用与驱动需匹配；
6.  **容器 / K8s**：SR-IOV Device Plugin + Multus + 大页资源；
7.  **性能测试**：用 TRex / pktgen 打 64 字节小包，看 pps、丢包、延迟分布，而不是 iperf3。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [XDP 与
    AF\_XDP](https://junxnone.github.io/xwiki/#/0697_Network_XDP_AF_XDP)
  - [eBPF 与 XDP
    网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)
  - [SmartNIC 与
    DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)
  - [网卡中断合并与
    RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS)

## Reference

  - [DPDK Documentation](https://doc.dpdk.org/guides/)
  - [DPDK Getting Started Guide for
    Linux](https://doc.dpdk.org/guides/linux_gsg/)
  - [FD.io VPP](https://fd.io/)
  - [TRex Traffic Generator](https://trex-tgn.cisco.com/)
