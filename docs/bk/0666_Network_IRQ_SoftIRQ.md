-----

| Title     | Network IRQ SoftIRQ                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:13Z`                               |
| Updated @ | `2026-12-01T14:43:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/666) |

-----

# 网卡中断与软中断

数据包到达网卡后，CPU 怎么知道、谁来处理？答案是**硬中断 + 软中断（NAPI）**。理解这套机制，才能解释"为什么一个 CPU 核跑满
100% 其他核空闲""高 PPS 下丢包"这类问题，以及 RSS、RPS、中断绑定等调优手段。完整的收发路径见
[一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)。

## 为什么需要中断

CPU 不能一直轮询网卡有没有包（太浪费），因此网卡收到包后用 **硬件中断（IRQ）** 通知
CPU。但如果每个包都触发一次中断，高速网络下（10
Gbit/s 小包约 1488 万 pps）CPU 会被中断淹没，称为**中断风暴**。Linux 的解决办法是混合方式：**NAPI**。

## 中断的两个阶段

``` mermaid
sequenceDiagram
    participant NIC as 网卡
    participant CPU as CPU（硬中断上下文）
    participant SIRQ as ksoftirqd / 软中断（NET_RX）
    participant STACK as 协议栈
    NIC->>NIC: DMA 把包写入内存 RX ring
    NIC->>CPU: 触发硬中断
    CPU->>CPU: 驱动 ISR：关闭该队列中断，调度 NAPI
    CPU->>SIRQ: 触发 NET_RX 软中断
    SIRQ->>NIC: napi_poll：轮询取包（预算 budget=64/300 个）
    SIRQ->>STACK: 交给协议栈（IP / TCP / socket）
    Note over SIRQ: 队列取空后重新打开硬中断
```

图中：包由网卡 DMA 直接写入内存的接收环（RX ring）；网卡发一次硬中断后，驱动只做最少的工作（关中断、调度
NAPI）就返回；真正的协议栈处理放在**软中断**里，用**轮询**批量取包；队列取空才重新开启硬中断。

  - **硬中断（Top Half）**：必须快，打断当前任务；
  - **软中断（Bottom Half，softirq）**：在硬中断返回后、或由 `ksoftirqd/N`
    内核线程执行，完成协议栈处理；
  - **NAPI**：高负载时**以轮询取代中断**，低负载时用中断保证低延迟，是两者的折中；
  - 与发送：`NET_TX` 软中断、发送完成中断用于回收缓冲。

## 观察中断

``` bash
cat /proc/interrupts | head -1; grep -E "eth0|mlx|ixgbe|virtio|ens" /proc/interrupts     # 每个队列的中断号与各 CPU 计数
watch -n1 "grep -E 'eth0' /proc/interrupts"                                                # 哪个 CPU 在处理
cat /proc/softirqs                                                                         # 各 CPU 的 NET_RX / NET_TX 软中断计数
watch -n1 "cat /proc/softirqs | grep -E 'CPU|NET_RX'"
mpstat -P ALL 1                                                                            # %irq（硬中断）与 %soft（软中断）各核占用
top  # 按 1 展开每核：si（softirq）列高说明在处理收包
ps -eLo pid,comm,pcpu | grep ksoftirqd
cat /proc/net/softnet_stat                                                                 # 每 CPU：处理包数、dropped、time_squeeze
```

`softnet_stat` 每行对应一个 CPU，十六进制列：第 1 列处理包数，第 2 列因 backlog 满被**丢弃**的包数，第 3
列 `time_squeeze`（软中断处理预算用完但队列里还有包的次数，表示 CPU 处理不过来，需调大
`net.core.netdev_budget`）。

## 多队列与 RSS：让多个核一起收包

现代网卡有多个 **RX/TX 队列**，每个队列有自己的中断，可以分配给不同 CPU：

``` bash
ethtool -l eth0                              # 当前与最大队列数（Combined）
sudo ethtool -L eth0 combined 8              # 设置 8 个队列
ethtool -x eth0                              # RSS 哈希配置与间接表
ethtool -n eth0 rx-flow-hash tcp4            # 哈希使用哪些字段
sudo ethtool -N eth0 rx-flow-hash tcp4 sdfn  # 按 源IP 目的IP 源端口 目的端口 哈希
```

**RSS**（Receive Side
Scaling）：网卡硬件对包头（五元组）做哈希，选择队列；**同一个流永远落在同一个队列/CPU**，避免乱序，也保持缓存亲和性。队列数一般等于或小于
CPU 核数。

## 中断亲和性（IRQ affinity）

``` bash
cat /proc/irq/45/smp_affinity_list            # 该中断允许哪些 CPU（45 为中断号）
echo 2 | sudo tee /proc/irq/45/smp_affinity_list   # 绑定到 CPU 2
sudo systemctl status irqbalance              # 自动均衡守护进程（多数发行版默认开启）
# 高性能场景：关闭 irqbalance，手工绑定每个队列到不同核，并与应用进程分开
sudo ethtool -S eth0 | grep -E "rx_queue_[0-9]+_packets"   # 各队列包数是否均衡
```

原则：一个队列绑定一个核；**同一 NUMA 节点**（网卡所在节点）上的核优先；避免与业务进程争用同一个核。

## RPS / RFS / XPS：软件层的分发

网卡不支持多队列（虚拟机常见）或队列不够时，可用软件模拟：

| 机制                                | 作用                          | 配置                                                  |
| --------------------------------- | --------------------------- | --------------------------------------------------- |
| **RPS**（Receive Packet Steering）  | 在软中断中按哈希把包分给多个 CPU 继续处理     | `/sys/class/net/eth0/queues/rx-0/rps_cpus`（CPU 位掩码） |
| **RFS**（Receive Flow Steering）    | 让包被送到**应用线程所在的 CPU**，提高缓存命中 | `net.core.rps_sock_flow_entries`、`rps_flow_cnt`     |
| **XPS**（Transmit Packet Steering） | 发送时按 CPU 选择 TX 队列，减少锁竞争     | `/sys/class/net/eth0/queues/tx-0/xps_cpus`          |
| **aRFS**                          | 网卡硬件实现的 RFS                 | 需要网卡与驱动支持                                           |

表中三列：机制、作用、配置。

``` bash
echo ff | sudo tee /sys/class/net/eth0/queues/rx-0/rps_cpus          # 用前 8 个核分担
echo 32768 | sudo tee /proc/sys/net/core/rps_sock_flow_entries
echo 4096 | sudo tee /sys/class/net/eth0/queues/rx-0/rps_flow_cnt
```

## 中断合并（Interrupt Coalescing）

为减少中断次数，网卡可以**攒一批包或等一小段时间**再触发一次中断：

``` bash
ethtool -c eth0                              # 当前合并参数：rx-usecs、rx-frames、adaptive-rx
sudo ethtool -C eth0 adaptive-rx on adaptive-tx on          # 自适应：低负载低延迟，高负载大批量
sudo ethtool -C eth0 rx-usecs 50 rx-frames 64                # 手工：最多等 50μs 或攒 64 个包
```

**权衡**：合并越多，CPU 开销越小、吞吐越高，但**延迟增加**（最多多等
`rx-usecs`）。低延迟应用（交易、实时音视频）要调小或关闭；高吞吐（存储、批量传输）调大。

$$ \\text{中断率} \\approx \\min\\left(\\frac{1}{\\text{rx-usecs}},\\
\\frac{\\text{pps}}{\\text{rx-frames}}\\right) $$

其中：$\\text{rx-usecs}$ 是最大等待时间（秒）；$\\text{rx-frames}$
是触发一次中断的包数；$\\text{pps}$
是包速率。两个条件取先到者，因此实际中断率不会超过这个上界。

## 常见现象与对策

| 现象                              | 原因                              | 对策                                                |
| ------------------------------- | ------------------------------- | ------------------------------------------------- |
| 一个核 `%soft` 100%，其他空闲           | 所有中断落在同一个核；单流 / RSS 哈希不均        | 多队列 + 绑核；RPS；检查流是否太集中（单大流无法分散）                    |
| `softnet_stat` 第 2 列增长（dropped） | `netdev_max_backlog` 太小，软中断处理不及 | 调大 backlog；RSS / RPS 分担                           |
| `time_squeeze` 增长               | 软中断预算耗尽                         | 调大 `net.core.netdev_budget`、`netdev_budget_usecs` |
| `rx_missed` / `rx_no_buffer`    | RX ring 满，主机没来得及取               | 调大 ring（`ethtool -G`），优化中断分布                      |
| `ksoftirqd` 占用高                 | 软中断持续繁忙，退化为线程执行                 | 同上，并看是否有大量小包 / 防火墙规则开销                            |
| 虚拟机网络卡顿                         | virtio 单队列                      | 启用多队列 virtio（`queues=N`）                          |
| 延迟抖动                            | 中断合并过大，或 irqbalance 迁移中断        | 调整合并，固定亲和性                                        |

表中三列：现象、原因、对策。

## 更激进的方案

  - **busy
    polling**：`net.core.busy_poll`、`SO_BUSY_POLL`，应用主动轮询网卡队列，延迟更低但耗
    CPU；
  - **旁路内核**：DPDK、XDP、AF\_XDP 完全跳过或提前处理，见
    [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)、[XDP 与
    AF\_XDP](https://junxnone.github.io/xwiki/#/0697_Network_XDP_AF_XDP)；
  - **卸载**：GRO/GSO/TSO 减少每包开销，见 [TSO GSO
    GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)
  - [网卡中断合并与
    RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS)
  - [sysctl
    网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)

## Reference

  - [Linux Networking - Scaling in the Linux Networking
    Stack](https://www.kernel.org/doc/html/latest/networking/scaling.html)
  - [NAPI - Linux Kernel
    documentation](https://www.kernel.org/doc/html/latest/networking/napi.html)
  - [Monitoring and Tuning the Linux Networking Stack: Receiving
    Data](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-receiving-data/)
  - [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html)
