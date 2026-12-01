-----

| Title     | Network TCP Retransmission                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:09Z`                               |
| Updated @ | `2026-12-01T12:25:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/576) |

-----

# TCP 重传 快速重传 SACK

丢包是网络的常态。TCP
通过**重传**恢复丢失的数据，但"什么时候重传、重传哪些"直接决定了丢包后的性能。本文讲三种触发方式（超时、快速重传、SACK
驱动）以及相关的改进。

## 两种基本触发：超时与重复 ACK

| 触发方式     | 判断依据                                   | 代价                                       |
| -------- | -------------------------------------- | ---------------------------------------- |
| **超时重传** | 一个段发出后在 RTO 内没有被确认                     | 等待时间长（至少 200 ms，且指数退避）；同时 cwnd 回到 1，吞吐骤降 |
| **快速重传** | 收到 **3 个重复 ACK**（共 4 次相同 ACK），不等超时直接重传 | 只需约 1 个 RTT；窗口只减半，影响较小                   |

表中三列：触发方式、判断依据、代价。

### 为什么是 3 个重复 ACK

每收到一个乱序段，接收方就对缺口前的位置再发一次相同的 ACK。网络中偶尔的**乱序**也会产生 1～2 个重复 ACK，如果收到 1
个就重传会造成大量无谓重传；3 是在"尽快发现丢包"与"容忍乱序"之间的经验折中。Linux
会根据观测到的乱序程度动态调整（见 `ss -ti` 的
`reordering`）。

``` mermaid
sequenceDiagram
    participant A as 发送方
    participant B as 接收方
    A->>B: seq=1
    A-xB: seq=2（丢失）
    A->>B: seq=3
    A->>B: seq=4
    A->>B: seq=5
    B-->>A: ack=2
    B-->>A: dup ack=2 (1)
    B-->>A: dup ack=2 (2)
    B-->>A: dup ack=2 (3)
    Note over A: 3 个重复 ACK，立即重传
    A->>B: seq=2
    B-->>A: ack=6（缺口补齐）
```

图中：段 2 丢失，段 3、4、5 到达后接收方每次都回 `ack=2`；发送方收到 3 个重复确认后不再等待超时，立刻重传段
2，接收方此前缓存了 3–5，因此 ACK 一次跳到 6。

## 快速重传的局限与 SACK

累计 ACK 的缺点：重复 ACK 只说明"2 没到"，**不知道 3、4、5
是否到达**。若同一窗口丢了多个段，发送方要么一次只能重传一个（每个
RTT 恢复一个段），要么把后面的全部重发（浪费）。

\*\*SACK（Selective Acknowledgment，选择性确认）\*\*在 ACK
中附带"我已收到的不连续区间"，让发送方精确重传缺失部分：

``` text
ack=2, SACK: 3-6, 8-10          # 已收到 [3,6) 和 [8,10)，缺 2 以及 6、7
→ 发送方只重传 2、6、7
```

抓包里写作 `options [nop,nop,sack 1 {3:6}{8:10}]`。SACK 在握手时协商（`SACK
permitted`），Linux 默认开启：

``` bash
sysctl net.ipv4.tcp_sack                  # 1 = 启用
nstat -az TcpExtTCPSackRecovery TcpExtTCPSackFailures TcpExtTCPLostRetransmit
```

在丢包较多的链路上，SACK 能把恢复时间从"多个 RTT"缩短到约 1 个 RTT，是现代 TCP 性能的基础功能。

**D-SACK**（Duplicate SACK）还能告诉发送方"这个段我收到了两次"，帮助判断刚才的重传是不是多余的（可能是乱序或 ACK
丢失而不是真的丢包）。

## 更多改进

  - **Early Retransmit / Tail Loss Probe（TLP）**：窗口末尾的丢包因为后面没有数据，凑不齐 3
    个重复 ACK，只能等 RTO。TLP 在约 2×SRTT 后主动重发最后一个段来"探测"，避免长时间超时，Linux
    默认开启；
  - **RACK（Recent ACK）**：基于时间而不是重复 ACK 个数判断丢包，对乱序更鲁棒，Linux 4.4+
    默认启用，是现代内核丢包检测的主要机制；
  - **F-RTO**：超时之后检测是否为"虚假超时"（段其实没丢，只是延迟），避免无谓的窗口收缩；
  - **重传退避**：连续超时时 RTO 翻倍，上限 120 秒，总重传次数由 `net.ipv4.tcp_retries2`（默认
    15，约 13–30 分钟）决定，超过后才断开连接；握手阶段由 `tcp_syn_retries` 控制，见
    [三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)。

## 如何判断重传是否严重

``` bash
nstat -az TcpRetransSegs TcpOutSegs                # 累计重传段数 / 累计发送段数
ss -ti dst 10.0.0.5 | grep -o 'retrans:[^ ]*'     # 单连接重传
```

重传率的计算：

$$ \\text{retrans rate} =
\\frac{\\Delta,\\text{TcpRetransSegs}}{\\Delta,\\text{TcpOutSegs}} $$

其中：

  - $\\Delta,\\text{TcpRetransSegs}$：采样间隔内新增的重传段数；
  - $\\Delta,\\text{TcpOutSegs}$：同一间隔内发送的总段数。

经验值：局域网应低于 0.1%；公网 1% 以内较常见；超过 2–3% 说明链路存在明显问题，吞吐会大幅下降（参见
[拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
中的 Mathis 公式）。

``` bash
# 在抓包文件里统计重传（Wireshark / tshark）
tshark -r cap.pcap -Y 'tcp.analysis.retransmission' | wc -l
tshark -r cap.pcap -Y 'tcp.analysis.fast_retransmission or tcp.analysis.duplicate_ack' | head
```

Wireshark 的"TCP Retransmission""TCP Dup ACK""TCP Previous segment not
captured"等专家信息就是在标注这些现象，见
[Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)。

## 动手：制造丢包观察重传

``` bash
sudo tc qdisc add dev lo root netem loss 5%
(nc -l 9000 > /dev/null &) ; sleep 1
head -c 20M /dev/zero | nc 127.0.0.1 9000 &
watch -n1 "nstat -az TcpRetransSegs; ss -ti dst 127.0.0.1 | grep -o 'cwnd:[0-9]*\|retrans:[^ ]*'"
sudo tc qdisc del dev lo root
```

观察到 cwnd 在丢包后下降再爬升，累计重传数持续增加。

## 常见现象与判断

1.  **抓包看到大量 `[TCP Retransmission]`，且间隔 200 ms、400 ms、800
    ms…**：超时重传，对端或链路中断；
2.  **成批的 `dup ack`**：中间丢了包或严重乱序；
3.  **重传包的 `seq` 与原包相同，但 TTL / IP id 不同**：正常重传；
4.  **同一方向看不到对方 ACK**：可能单向丢包（只抓到一端的数据时要在两端同时抓）；
5.  **大量重传集中在特定时刻**：路径切换、队列溢出或链路瞬断。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
  - 下一篇：[TCP Nagle
    与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 2018 - TCP Selective Acknowledgment
    Options](https://www.rfc-editor.org/rfc/rfc2018)
  - [RFC 8985 - The RACK-TLP Loss Detection Algorithm for
    TCP](https://www.rfc-editor.org/rfc/rfc8985)
  - [RFC 6298 - Computing TCP's Retransmission
    Timer](https://www.rfc-editor.org/rfc/rfc6298)
  - [RFC 2883 - An Extension to SACK Option
    (D-SACK)](https://www.rfc-editor.org/rfc/rfc2883)
