-----

| Title     | Network Loss Retransmission Analysis                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:37:01Z`                               |
| Updated @ | `2026-12-01T14:37:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/664) |

-----

# 丢包与重传分析

丢包是网络质量问题的核心症状：TCP 会因此重传并降速，UDP 则直接表现为卡顿、花屏。本文给出一套**定位丢包发生在哪里**的方法：本机网卡
→ 内核协议栈 → 网络路径 → 对端。指标含义见 [带宽 延迟 丢包
抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)，TCP
重传机制见 [TCP
重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)。

## 先量化：丢了多少

``` bash
# 主动探测
ping -c 200 -i 0.2 10.0.0.5 | tail -3                  # packet loss 百分比
mtr -rwzbc 200 10.0.0.5                                # 逐跳，见 [traceroute 与 mtr]

# TCP 重传率：累计计数相减
nstat -az TcpOutSegs TcpRetransSegs                    # 两次读取求差：Δ重传 / Δ发出
ss -ti dst 10.0.0.5 | grep -oE "retrans:[0-9]+/[0-9]+|bytes_retrans:[0-9]+|rto:[0-9]+"
# 每秒重传速率（nstat 默认显示自上次以来的增量）
nstat -t 1                                             # 1 秒窗口
```

重传率：

$$ r =
\\frac{\\Delta,\\text{TcpRetransSegs}}{\\Delta,\\text{TcpOutSegs}} $$

其中：$\\Delta,\\text{TcpRetransSegs}$
是采样期间新增的重传段数，$\\Delta,\\text{TcpOutSegs}$
是同期发出的总段数；注意用**增量**计算，累计值会掩盖当前状况。粗略标准：局域网 \< 0.1%，公网 1%
以内可接受，\> 2–3% 明显影响性能。

## 丢包可能发生在哪

``` mermaid
flowchart LR
    A[发送应用] --> B[发送端协议栈 / qdisc]
    B --> C[发送端网卡 TX]
    C --> D[链路 / 交换机 / 路由器]
    D --> E[接收端网卡 RX]
    E --> F[接收端协议栈 / socket 缓冲]
    F --> G[接收应用]
```

图中：数据从发送应用到接收应用要经过 6
个环节，每一处都可能丢包：发送端队列溢出、网卡错误、网络设备队列溢出或链路误码、接收网卡环形缓冲溢出、协议栈（防火墙
/ conntrack / 路由）丢弃、socket 缓冲溢出。**定位的关键是找到"计数开始增加"的那一环。**

## 逐环节检查

### 1\. 发送端：qdisc 与网卡

``` bash
tc -s qdisc show dev eth0                             # dropped / overlimits / requeues
ip -s link show eth0                                  # TX: errors / dropped / carrier / collisions
ethtool -S eth0 | grep -i -E "tx_.*(err|drop|dropped|timeout|fifo)"
```

`tc -s qdisc` 中 `dropped` 增长表示**发送队列满**（应用发得比链路快，或链路限速）。`carrier`
错误表示链路问题。

### 2\. 链路与网络设备

``` bash
ethtool eth0 | grep -E "Speed|Duplex|Link detected"                # 速率 / 双工是否降级（1000 → 100）
ethtool -S eth0 | grep -i -E "crc|fcs|align|symbol|rx_err|rx_frame"   # 物理层误码：线缆 / 光模块 / 接口问题
ethtool -m eth0                                                    # 光模块 DOM：功率、温度（SFP）
```

**CRC / FCS 错误增长** →
物理链路问题（网线、接头、光模块、双工不匹配）；**交换机端口的错误计数**同样重要。**拥塞丢包**在交换机上显示为
`output drops`（队列溢出），在主机上看不到。

### 3\. 接收端网卡与内核

``` bash
ip -s link show eth0                                  # RX: errors, dropped, overrun, missed
ethtool -S eth0 | grep -i -E "rx_(missed|no_buffer|fifo|over|dropped)"      # 环形缓冲溢出
ethtool -g eth0                                       # 当前与最大 ring 大小
sudo ethtool -G eth0 rx 4096                          # 调大 RX ring
cat /proc/net/softnet_stat                            # 每 CPU：第 2 列 dropped（backlog 满），第 3 列 time_squeeze
sysctl net.core.netdev_max_backlog                    # 软中断前的队列，高 pps 时调大
nstat -az IpInHdrErrors IpInAddrErrors IpInDiscards TcpExtTCPBacklogDrop
```

`rx_missed` / `rx_no_buffer`：网卡收包时主机来不及处理（CPU 忙、中断集中在一个核，见
[网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)）；`softnet_stat`
的 dropped 增长 → 调大 `netdev_max_backlog`、使用 RSS / RPS 分散负载。

### 4\. 协议栈、防火墙与连接跟踪

``` bash
dmesg -T | grep -i -E "nf_conntrack|table full|dropping packet|neighbour table overflow"
sudo conntrack -S                                     # drop / insert_failed / early_drop
sudo nft list ruleset -nn | grep -B1 -A1 "counter packets [1-9]" | grep -i drop       # 命中 drop 的规则
sudo iptables -L -n -v | grep -E "DROP|REJECT" | awk '$1>0'
nstat -az TcpExtListenOverflows TcpExtListenDrops UdpRcvbufErrors UdpInErrors
sysctl net.ipv4.conf.all.rp_filter                    # 严格反向路径过滤会丢"来源不对"的包
cat /proc/net/snmp | grep -E "^(Ip|Icmp|Tcp|Udp):"
```

常见的"隐形丢包"：

| 丢包点             | 现象 / 计数                                     | 排查                                                                                                 |
| --------------- | ------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| conntrack 表满    | `nf_conntrack: table full, dropping packet` | 调大 `nf_conntrack_max`，见 [conntrack](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)     |
| 半 / 全连接队列满      | `ListenOverflows`、`ListenDrops`             | 调大 `somaxconn` 与 backlog，见 [连接队列 backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog) |
| UDP 接收缓冲溢出      | `UdpRcvbufErrors` 增长                        | 调大 `rmem_max` 与 `SO_RCVBUF`，应用读得更快                                                                 |
| rp\_filter / 路由 | 包到达但不被处理                                    | 非对称路由，`rp_filter=2`                                                                                |
| 防火墙 DROP        | 规则计数增长                                      | 检查规则                                                                                               |
| MTU / PMTU 黑洞   | 小包通，大包丢                                     | 见 [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)                        |
| 邻居表溢出           | `neighbour table overflow`                  | 调大 `gc_thresh*`                                                                                    |

表中三列：丢包点、现象 / 计数、排查。

### 5\. Socket 缓冲与应用

``` bash
ss -tmi dst 10.0.0.5                                  # skmem 中 Recv-Q / Send-Q 与缓冲上限
ss -tn | awk '$2>0 || $3>0'                           # Recv-Q 长期不为 0：应用读得慢；Send-Q 不为 0：对端慢 / 网络慢
ss -ulnp                                              # UDP 的 Recv-Q（rmem 已用）
sar -n DEV 1; sar -n EDEV 1                           # 每秒错误与丢包（rxdrop/s、txdrop/s）
```

## 抓包验证丢包位置

**在发送端和接收端同时抓包并对比**，是定位丢在哪一段最可靠的办法：

``` bash
# 两端同时抓同一个流
sudo tcpdump -ni eth0 -w send.pcap 'host 10.0.0.5 and tcp port 8080' &     # 发送端
sudo tcpdump -ni eth0 -w recv.pcap 'host 10.0.0.2 and tcp port 8080' &     # 接收端
# 对比：发送端有而接收端没有的 seq → 丢在中间网络；接收端有而发送端没收到 ACK → 回程丢
tshark -r send.pcap -Y 'tcp.analysis.retransmission' -T fields -e frame.time_relative -e tcp.seq | head
tshark -r recv.pcap -Y 'tcp.analysis.lost_segment || tcp.analysis.out_of_order' | head
```

时间戳要对齐（两台机器 NTP 同步，见
[NTP](https://junxnone.github.io/xwiki/#/0636_Network_NTP)）。抓包点自身也可能丢包（`tcpdump`
退出时显示 `packets dropped by kernel`），需排除。

## 规律与线索

  - **周期性丢包**（每隔一定时间）：定时任务、备份占满带宽、拥塞周期；
  - **与流量负载正相关**：队列溢出，需限速 / 扩容 / QoS；
  - **随机、持续的低比例丢包**：链路误码（无线干扰、线缆、光模块）；
  - **只在某个方向**：单向链路问题、非对称路由、策略；
  - **只在大包 / 特定协议**：MTU、ACL、QoS 分类；
  - **只在某个时刻**：路由收敛、链路 flap（`dmesg | grep "Link is Down"`）、STP 拓扑变化；
  - **TCP 重传高但 `ping` 无丢包**：ICMP 不代表 TCP 路径（不同队列 / ECMP 路径），改用 TCP
    探测（`hping3 -S`）。

## 缓解措施

| 根因                | 措施                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| 链路误码              | 换线 / 光模块 / 端口，修正双工，使用 FEC                                                                                      |
| 队列拥塞              | 扩容、限速整形、QoS、AQM（fq\_codel / cake），见 [TCP 拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion) |
| 网卡 ring / softirq | 调大 ring、RSS / RPS / RFS、绑定中断                                                                                   |
| socket 缓冲         | 调大缓冲、应用多线程读取、批处理                                                                                               |
| conntrack / 防火墙   | 调大表、绕过 conntrack（raw 表 NOTRACK）、优化规则                                                                           |
| 无线干扰              | 换信道 / 频段、靠近 AP、有线连接                                                                                            |
| TCP 受丢包影响         | 启用 SACK / BBR、增大初始窗口                                                                                           |
| UDP 应用            | 应用层 FEC / NACK / 抖动缓冲，见 [丢包恢复 FEC NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)              |

## 模拟丢包做验证

``` bash
sudo tc qdisc add dev eth0 root netem loss 2%         # 注入 2% 丢包
iperf3 -c 10.0.0.5 -t 20                              # 观察吞吐、重传
sudo tc qdisc del dev eth0 root                        # 清理
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [TCP 重传 快速重传
    SACK](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)
  - [解读抓包
    握手与重传](https://junxnone.github.io/xwiki/#/0661_Network_Capture_Reading)
  - [带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure)

## Reference

  - [Linux Networking - Monitoring and
    Tuning](https://www.kernel.org/doc/html/latest/networking/scaling.html)
  - [ethtool(8)](https://man7.org/linux/man-pages/man8/ethtool.8.html)
  - [Brendan Gregg - Linux Performance
    (Network)](https://www.brendangregg.com/linuxperf.html)
