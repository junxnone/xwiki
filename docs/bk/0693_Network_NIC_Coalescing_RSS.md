-----

| Title     | Network NIC Coalescing RSS                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:05:46Z`                               |
| Updated @ | `2026-12-01T15:05:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/693) |

-----

# 网卡中断合并与 RSS

高速网络的瓶颈往往不是带宽，而是 **CPU 处理每个包的开销**。10 Gbit/s 线速下小包约 1488 万
pps，若每个包一次中断，CPU 瞬间被淹没。**中断合并**（Interrupt
Coalescing）减少中断次数，**RSS**（Receive Side Scaling）把收包负载分散到多个 CPU
核。两者是网卡调优的基础。中断与软中断的机制见
[网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)。

## 中断合并

网卡不为每个包都产生一次中断，而是**攒一批或等一小段时间**再通知 CPU。

``` bash
ethtool -c eth0                                   # 查看当前设置
# Adaptive RX: on  TX: on
# rx-usecs: 8    rx-frames: 0
# tx-usecs: 8    tx-frames: 0
sudo ethtool -C eth0 adaptive-rx on adaptive-tx on         # 自适应：负载低时低延迟，负载高时大批量
sudo ethtool -C eth0 adaptive-rx off rx-usecs 50 rx-frames 64     # 固定：最多等 50 μs 或攒 64 个包
sudo ethtool -C eth0 rx-usecs 0 rx-frames 1                # 几乎关闭合并：每个包一次中断（延迟最低，CPU 开销最大）
```

| 参数                             | 含义                    |
| ------------------------------ | --------------------- |
| `rx-usecs`                     | 收到第一个包后，最多等待多少微秒再触发中断 |
| `rx-frames`                    | 累积多少个包就触发中断           |
| `tx-usecs / tx-frames`         | 发送完成中断的合并             |
| `adaptive-rx / tx`             | 驱动根据流量自动调整合并强度        |
| `rx-usecs-irq / rx-frames-irq` | 中断处理期间的阈值（部分网卡）       |

表中两列：参数、含义。**权衡**：

$$ \\text{延迟增加} \\le \\text{rx-usecs},\\qquad \\text{中断率} \\le
\\min\!\\left(\\frac{10^6}{\\text{rx-usecs}},\\
\\frac{\\text{pps}}{\\text{rx-frames}}\\right) $$

其中：`rx-usecs` 单位微秒，延迟最多增加这么多；`pps` 是包速率；第二个式子给出每秒中断数的上界。合并越多，吞吐越高、CPU
越省，但**延迟与抖动增大**。**低延迟业务**（高频交易、实时控制、游戏服务器）把它调小，**高吞吐业务**（存储、备份、批量传输）调大或自适应。

## 单核瓶颈与 RSS

一个中断只能在一个 CPU 上处理。如果只有一个收包队列，所有流量的中断与软中断都集中在**同一个核**，该核 100%（`%soft`
高）而其他核空闲——**多核无法利用，丢包**。

**RSS** 让网卡有**多个接收队列**，每个队列绑定到不同 CPU：

``` mermaid
flowchart LR
    P[入站包] --> H["网卡硬件：对五元组做哈希<br/>(Toeplitz)"]
    H --> T["间接表 Indirection Table<br/>哈希值 → 队列号"]
    T --> Q0[RX 队列 0 → CPU 0]
    T --> Q1[RX 队列 1 → CPU 1]
    T --> Q2[RX 队列 2 → CPU 2]
    T --> Q3[RX 队列 3 → CPU 3]
```

图中：网卡对包头五元组（源 / 目的 IP、源 / 目的端口、协议）计算哈希，查**间接表**得到队列号，包被 DMA
到该队列的环形缓冲，并触发该队列绑定的 CPU
中断。**同一条流永远落在同一个队列**，保证不乱序、缓存局部性好。

### 查看与配置

``` bash
ethtool -l eth0                                   # 队列数：Pre-set maximums（硬件最大） / Current（当前）
sudo ethtool -L eth0 combined 8                   # 设为 8 个收发合一的队列（通常 = 物理核数）
ethtool -x eth0                                   # RSS 哈希函数、密钥与间接表
sudo ethtool -X eth0 equal 8                      # 间接表均匀分到前 8 个队列
sudo ethtool -X eth0 weight 3 1 1 1               # 按权重分配
ethtool -n eth0 rx-flow-hash tcp4                 # TCP/IPv4 用哪些字段哈希
sudo ethtool -N eth0 rx-flow-hash udp4 sdfn       # s=源IP d=目的IP f=源端口 n=目的端口
grep eth0 /proc/interrupts                        # 每个队列的中断号与各 CPU 计数
cat /sys/class/net/eth0/queues/rx-0/rps_cpus      # RPS 配置（软件版）
ethtool -S eth0 | grep -E "rx_queue_[0-9]+_packets|rx_q[0-9]+"       # 各队列包数是否均衡
```

### 中断亲和性

``` bash
# 把第 N 个队列的中断绑定到 CPU N（并让 irqbalance 不要乱动）
for i in $(seq 0 7); do
  irq=$(grep -E "eth0-TxRx-$i$|eth0-rx-$i$" /proc/interrupts | awk -F: '{print $1}' | tr -d ' ')
  echo $i | sudo tee /proc/irq/$irq/smp_affinity_list
done
sudo systemctl stop irqbalance                    # 高性能场景手工绑定时关闭
# 脚本：网卡厂商随驱动提供 set_irq_affinity.sh
```

绑定原则：

  - 队列数 ≈ **网卡所在 NUMA 节点的物理核数**（超线程兄弟核通常不再带来收益）；
  - 队列中断绑到**本地 NUMA 节点**的核，避免跨节点访问内存；
  - 业务线程与中断核**分开**或与同队列同核（取决于业务与缓存策略）；
  - 检查 `lscpu`、`numactl -H`、`cat /sys/class/net/eth0/device/numa_node`。

## 哈希与"大象流"问题

RSS 按**流**分散，所以：

  - **只有单条大流**（如一条 iperf3 TCP 连接）永远落在一个队列 / 核，吞吐受单核限制——要多流（`iperf3
    -P 8`）才能用满多核；
  - 流少且哈希碰撞，会出现负载不均：调整哈希字段（加入端口）、间接表权重；
  - 隧道 / 封装流量（VXLAN、GRE、IPsec）外层五元组可能全一样 → 全部落一个队列。VXLAN / Geneve
    常把内层流的哈希写入外层 **UDP 源端口**来保持分散；部分网卡支持**内层头 RSS**；
  - 对称 RSS（正反向同一队列）对有状态处理（IDS、NAT）有用，需要特殊的哈希密钥。

## RPS / RFS / XPS（软件扩展）

网卡不支持多队列（虚拟机常见）或队列不足时用软件分发：

| 机制       | 配置                                              | 作用                         |
| -------- | ----------------------------------------------- | -------------------------- |
| **RPS**  | `/sys/class/net/eth0/queues/rx-N/rps_cpus`      | 在软中断里按哈希把包再分给其他 CPU        |
| **RFS**  | `net.core.rps_sock_flow_entries`、`rps_flow_cnt` | 把包送到**应用线程所在的 CPU**，提高缓存命中 |
| **XPS**  | `/sys/class/net/eth0/queues/tx-N/xps_cpus`      | 按发送的 CPU 选择 TX 队列，减少锁争用    |
| **aRFS** | 硬件支持，`ethtool -K eth0 ntuple on`                | 硬件版 RFS                    |

表中三列：机制、配置、作用。虚拟化中 virtio-net 需要启用多队列（`queues=N`，客户机内 `ethtool -L`）。

## 与其他卸载的配合

  - **TSO / GSO / GRO** 降低每包开销，见 [TSO GSO
    GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)；
  - **Ring 大小**：`ethtool -g eth0` / `-G rx 4096`，突发时避免溢出；
  - **`netdev_budget`、`netdev_max_backlog`**，见 [sysctl
    网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)；
  - **Busy polling**：低延迟场景，`net.core.busy_poll`；
  - **Flow Director / ntuple 规则**：把特定流量（如某端口）导向指定队列：`ethtool -N eth0
    flow-type tcp4 dst-port 80 action 3`；
  - **DPDK / XDP** 完全绕过上述机制，见
    [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)。

## 调优流程

1.  **测量基线**：`mpstat -P ALL 1`（看 `%irq`、`%soft`
    是否集中在个别核）、`/proc/interrupts`、`/proc/softirqs`、`/proc/net/softnet_stat`、`ethtool
    -S`；
2.  **确认瓶颈**：单核软中断饱和 → 增加队列 / RPS；丢包在网卡 → 调大 ring 或增加合并；延迟敏感 → 减小合并；
3.  **调整队列数与亲和性**；
4.  **调整合并**（先试自适应）；
5.  **压测**：多流 `iperf3 -P`、`pktgen`、`TRex`，对比
    pps、延迟（`ping`、`sockperf`）、CPU 占用；
6.  **持久化**：写入 systemd 单元 / udev 规则 / NetworkManager dispatcher /
    `/etc/network/if-up.d`，驱动重载或重启会还原。

<!-- end list -->

``` bash
mpstat -P ALL 1 5 | awk '$3 != "all" {print $3, $5, $8, $9}' | head -20       # 每核 %usr %irq %soft（列因版本略有不同）
sar -n DEV,EDEV 1 5                                                          # pps 与错误
sudo perf top -C 0                                                           # 看被中断 / 软中断占用的核在做什么
```

## 常见问题

1.  **一个核 `%soft` 满，其余空闲**：队列数不足 / 流太集中 / 隧道流量哈希相同；
2.  **增大合并后延迟升高、业务抖动**：改回自适应或调小；
3.  **队列数设置失败**：硬件上限，或驱动 / 固件限制；
4.  **`ethtool -L` 后中断亲和性丢失**：需要重新绑定；
5.  **虚拟机内队列不起作用**：宿主机侧 vhost 线程与队列数也要匹配；
6.  **只有 UDP 分散不好**：默认 RSS 对 UDP 可能只用 IP 对，需要 `rx-flow-hash udp4 sdfn`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)
  - [TSO GSO
    GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)
  - [SR-IOV
    与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)

## Reference

  - [Scaling in the Linux Networking
    Stack](https://www.kernel.org/doc/html/latest/networking/scaling.html)
  - [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html)
  - [Red Hat - Network Performance
    Tuning](https://access.redhat.com/sites/default/files/attachments/20150325_network_performance_tuning.pdf)
  - [Microsoft RSS Toeplitz
    hash](https://learn.microsoft.com/en-us/windows-hardware/drivers/network/rss-hashing-functions)
