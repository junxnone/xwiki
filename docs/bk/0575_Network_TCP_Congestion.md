-----

| Title     | Network TCP Congestion                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:06Z`                               |
| Updated @ | `2026-12-01T12:25:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/575) |

-----

# TCP 拥塞控制

流量控制保护的是**接收方**；**拥塞控制**保护的是**网络**：如果所有发送方都全速发送，路由器队列会溢出、丢包，重传又加剧拥塞，造成"拥塞崩溃"。TCP
的拥塞控制让发送方通过**探测网络容量**自行调节发送速率。

## 拥塞窗口 cwnd

发送方维护一个**拥塞窗口** $\\text{cwnd}$，实际在途数据不超过：

$$ \\min(\\text{cwnd},\\ \\text{rwnd}) $$

其中：$\\text{cwnd}$ 是发送方根据网络反馈估计的"网络能承受的在途数据量"，$\\text{rwnd}$ 是接收窗口（见
[滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)）。平均发送速率约为
$\\text{cwnd}/\\text{RTT}$。

## 经典算法 Reno 的四个阶段

``` mermaid
stateDiagram-v2
    [*] --> 慢启动
    慢启动 --> 拥塞避免: cwnd >= ssthresh
    慢启动 --> 慢启动: 每个 ACK，cwnd 加 1 MSS（每 RTT 翻倍）
    拥塞避免 --> 拥塞避免: 每 RTT，cwnd 加 1 MSS
    拥塞避免 --> 快速恢复: 3 个重复 ACK
    慢启动 --> 快速恢复: 3 个重复 ACK
    快速恢复 --> 拥塞避免: 新 ACK，cwnd = ssthresh
    拥塞避免 --> 慢启动: 超时，cwnd = 1 MSS
    快速恢复 --> 慢启动: 超时
```

图中：连接开始是**慢启动**，窗口指数增长；达到慢启动阈值 $\\text{ssthresh}$ 后转入**拥塞避免**，窗口线性增长；收到
3 个重复 ACK 说明只丢了个别包，进入**快速恢复**，窗口减半后继续；发生**超时**说明情况严重，窗口回到 1 个 MSS 重新慢启动。

| 阶段          | 窗口变化                                       | 触发条件                                    |
| ----------- | ------------------------------------------ | --------------------------------------- |
| 慢启动         | 每收到一个 ACK，cwnd 增加 1 MSS，等于每个 RTT 翻倍        | 连接开始、超时之后；Linux 初始窗口 10 MSS（`initcwnd`） |
| 拥塞避免        | 每个 RTT 增加约 1 MSS（加性增）                      | cwnd ≥ ssthresh                         |
| 快速重传 / 快速恢复 | ssthresh = cwnd/2，cwnd = ssthresh + 3（乘性减） | 收到 3 个重复 ACK                            |
| 超时          | ssthresh = cwnd/2，cwnd = 1 MSS，重新慢启动       | RTO 超时（网络严重拥塞）                          |

表中三列：阶段、窗口变化、触发条件。这个"**加性增、乘性减**"（AIMD）规则能使多条竞争的连接趋向公平地共享带宽。

稳态下 Reno 的吞吐有一个经典近似（Mathis 公式）：

$$ \\text{Throughput} \\approx
\\frac{\\text{MSS}}{\\text{RTT}}\\cdot\\frac{C}{\\sqrt{p}}, \\quad
C\\approx 1.22 $$

其中：

  - $\\text{MSS}$：最大段长度；
  - $\\text{RTT}$：往返时延；
  - $p$：丢包率；
  - $C$：与具体实现相关的常数，约 1.22。

结论：吞吐与 RTT 成反比、与丢包率的平方根成反比——**长距离、有少量丢包的链路上，Reno 很难跑满带宽**，这催生了 Cubic 和
BBR。

## Cubic：Linux 默认算法

Reno 的线性增长在高 BDP 链路上太慢。**Cubic** 把窗口增长改为时间的**三次函数**，与 RTT 无关：

$$ W(t) = C,(t-K)^3 + W\_{\\max}, \\qquad
K=\\sqrt\[3\]{\\frac{W\_{\\max},\\beta}{C}} $$

其中：

  - $W(t)$：丢包后经过时间 $t$ 时的窗口大小；
  - $W\_{\\max}$：上一次丢包时的窗口；
  - $\\beta$：丢包后窗口下降的比例（Linux 取约 0.3，即降到 0.7 倍）；
  - $C$：缩放常数（0.4）；
  - $K$：窗口回到 $W\_{\\max}$ 所需的时间。

图形上：丢包后快速恢复到接近 $W\_{\\max}$（凹形段），在 $W\_{\\max}$
附近放缓（平台），再平滑地向上探测更大带宽（凸形段）。因为增长只依赖时间不依赖
RTT，不同 RTT 的连接竞争更公平。

## BBR：基于带宽和时延建模

Reno / Cubic
把**丢包**当作拥塞信号，在有缓冲膨胀（bufferbloat）的网络里会先把队列填满再退让，延迟很高；在有随机丢包的链路（Wi-Fi、跨洋）上又因误判而过度退让。**BBR**（Bottleneck
Bandwidth and RTT）不依赖丢包，而是持续估计两个量：

  - $BtlBw$：瓶颈链路带宽（最近一段时间的最大交付速率）；
  - $RTprop$：往返传播时延（最近一段时间的最小 RTT）。

目标工作点是**让在途数据等于 BDP，且队列为空**：

$$ \\text{inflight} \\approx BtlBw \\times RTprop $$

其中：

  - $\\text{inflight}$：在途未确认数据量；
  - 乘积就是带宽时延积（BDP），即把"管道"恰好装满而不挤占缓冲队列的数据量。

BBR 通过周期性地小幅提高发送速率（探测带宽）和短暂降低发送量（探测最小
RTT），在不填满队列的前提下跑到接近瓶颈带宽，因此在高带宽高延迟、有随机丢包的链路上通常明显优于
Cubic，同时延迟更低。注意：BBR 与 Cubic 共存时公平性会有问题，BBRv2/v3 针对此做了改进。

## 在 Linux 上查看和切换

``` bash
sysctl net.ipv4.tcp_available_congestion_control   # 可用算法：reno cubic bbr ...
sysctl net.ipv4.tcp_congestion_control             # 当前默认算法
sudo modprobe tcp_bbr                              # 加载 BBR 模块
sudo sysctl -w net.core.default_qdisc=fq           # BBR 建议配合 fq 队列调度（支持 pacing）
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr
ss -ti | grep -E "bbr|cubic" | head                # 查看各连接用的算法与 cwnd、pacing_rate
iperf3 -c <server> -C bbr                          # 为单个测试指定算法
```

要持久化，把配置写进 `/etc/sysctl.d/99-bbr.conf` 并 `sudo sysctl --system`。

## 显式拥塞通告 ECN

路由器在队列快满时，可以给 IP 头打上 CE 标记**而不是丢包**；接收方在 ACK 中回送 ECE
标志，发送方收到后像发生丢包一样降低窗口，并发送 CWR
确认。这样既能提前发出拥塞信号，又避免了重传。`sysctl net.ipv4.tcp_ecn`（0 关闭，1 双向启用，2
仅被动响应，默认 2）。数据中心常配合 DCTCP 使用。

## 与队列管理、bufferbloat

链路瓶颈处的缓冲区太大时，Cubic 会把它填满，造成几百毫秒甚至更高的排队延迟，这叫 **bufferbloat**。缓解：使用主动队列管理
AQM（`fq_codel`、`cake`），Linux 常用 `net.core.default_qdisc=fq_codel`：

``` bash
tc qdisc show dev eth0                      # 查看当前队列调度
sudo tc qdisc replace dev eth0 root fq_codel
```

## 动手：对比不同算法

``` bash
# 用 netem 模拟 100ms 延迟 + 1% 丢包的广域网，比较吞吐
sudo tc qdisc add dev eth0 root netem delay 100ms loss 1%
iperf3 -c <server> -C cubic -t 20
iperf3 -c <server> -C bbr   -t 20
sudo tc qdisc del dev eth0 root
```

在高延迟、有随机丢包的环境里，通常能看到 BBR 吞吐明显高于 Cubic。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    滑动窗口与流量控制](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)
  - 下一篇：[TCP 重传 快速重传
    SACK](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)
  - [sysctl
    参数](https://junxnone.github.io/linux/#/0357_Linux_Kernel_sysctl)

## Reference

  - [RFC 5681 - TCP Congestion
    Control](https://www.rfc-editor.org/rfc/rfc5681)
  - [RFC 8312 - CUBIC for Fast Long-Distance
    Networks](https://www.rfc-editor.org/rfc/rfc8312)
  - [BBR: Congestion-Based Congestion Control (ACM
    Queue)](https://queue.acm.org/detail.cfm?id=3022184)
  - [Mathis et al. - The Macroscopic Behavior of the TCP Congestion
    Avoidance Algorithm](https://dl.acm.org/doi/10.1145/263932.264023)
