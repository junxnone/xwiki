-----

| Title     | Network TCP Window                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:03Z`                               |
| Updated @ | `2026-12-01T12:25:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/574) |

-----

# TCP 滑动窗口与流量控制

如果发送方每发一个段都要等 ACK 才发下一个（停等协议），吞吐会极低。TCP
用**滑动窗口**让发送方可以连续发送多个段而不必逐个等待，同时用**接收窗口**让接收方控制发送速度，这就是**流量控制**。

## 为什么需要窗口

停等协议下，每个 RTT 只能发一个段：

$$ \\text{Throughput}\_{\\text{stop-wait}} =
\\frac{\\text{MSS}}{\\text{RTT}} $$

其中：

  - $\\text{MSS}$：一个段携带的最大数据量（如 1460 字节）；
  - $\\text{RTT}$：往返时延。

例如 RTT = 50 ms、MSS = 1460 B，吞吐仅约 $1460\\times8/0.05\\approx 234$
kbit/s，与链路带宽无关。引入窗口 $W$ 后：

$$ \\text{Throughput} \\le \\frac{W}{\\text{RTT}} $$

其中：

  - $W$：窗口大小（字节），即允许"在途未确认"的数据量上限；
  - 为了跑满带宽 $B$，需要 $W \\ge B\\times \\text{RTT}$，右边称为**带宽时延积（BDP）**。

例如 1 Gbit/s、RTT 50 ms 的链路：$\\text{BDP}=10^9/8\\times0.05=6.25$
MB，窗口至少要这么大才能跑满，这也是需要**窗口缩放选项**和调大缓冲区的原因。

## 滑动窗口

窗口覆盖的字节范围随着 ACK 的到来**向右滑动**：

``` text
          已确认          窗口（可发送范围）                  暂不能发
  ┌────────────────┬──────────────────────────────┬──────────────────┐
  │  1 .. 2000     │ 已发未确认 │ 可发未发       │   窗口外         │
  └────────────────┴──────────────────────────────┴──────────────────┘
                   ^SND.UNA        ^SND.NXT         ^SND.UNA + wnd
```

图中：`SND.UNA` 左侧是已确认的字节；`SND.UNA` 到 `SND.NXT` 是已发送但还没收到确认的在途数据；`SND.NXT`
到窗口右沿是现在还可以继续发送的部分。每收到一个新的 ACK，左沿右移，窗口跟着向右滑动，释放出更多发送空间。

## 接收窗口：流量控制

接收方在每个 ACK 的头部 `Window` 字段里告诉发送方：**接收缓冲区还剩多少空间**。

$$ \\text{rwnd} = \\text{RcvBuffer} - (\\text{LastByteRcvd} -
\\text{LastByteRead}) $$

其中：

  - $\\text{rwnd}$：通告的接收窗口（字节）；
  - $\\text{RcvBuffer}$：接收缓冲区总大小；
  - $\\text{LastByteRcvd}$：已收到的最后一个字节序号；
  - $\\text{LastByteRead}$：应用已读走的最后一个字节序号。两者之差就是缓冲区里"收到但应用还没读"的数据量。

应用读得慢，缓冲区被填满，`rwnd` 就缩小，发送方被迫放慢。

发送方实际可发送的上限取**接收窗口和拥塞窗口的较小值**：

$$ \\text{Window}\_{\\text{send}} = \\min(\\text{rwnd},\\ \\text{cwnd})
$$

其中：$\\text{cwnd}$ 是拥塞窗口（见
[拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)），由发送方依据网络状况自己维护；`rwnd`
反映接收方的处理能力。

## 零窗口与窗口探测

当 `rwnd = 0`，发送方必须停止发送。为了避免"接收方后来腾出空间的更新 ACK
丢失导致双方死锁"，发送方会启动**持续计时器**，周期性发送
1 字节的**零窗口探测**，接收方回复里带有当前窗口。

抓包中看到：

``` text
10.0.0.5.8080 > 10.0.0.2.51000: Flags [.], ack 5001, win 0            # 接收方通告零窗口
10.0.0.2.51000 > 10.0.0.5.8080: Flags [.], seq 5001:5002, ack 1, win 502, length 1    # 发送方探测
10.0.0.5.8080 > 10.0.0.2.51000: Flags [.], ack 5001, win 0            # 仍然为零
10.0.0.5.8080 > 10.0.0.2.51000: Flags [.], ack 5001, win 65535         # 应用读走数据，窗口恢复
```

大量 `win 0` 通常说明**接收端应用处理慢**（CPU 忙、磁盘慢、阻塞），而不是网络问题。

## 窗口缩放与接收缓冲自动调节

  - 头部窗口字段只有 16 位（最大 65535），超过需要**窗口缩放**，只能在握手时协商，因此要保证握手包里的 `wscale`
    选项没有被中间设备剥掉（`net.ipv4.tcp_window_scaling=1`）；
  - Linux 会根据实际需求自动调节接收缓冲：

<!-- end list -->

``` bash
sysctl net.ipv4.tcp_rmem            # 接收缓冲 min default max，如 4096 131072 6291456
sysctl net.ipv4.tcp_wmem            # 发送缓冲 min default max
sysctl net.ipv4.tcp_moderate_rcvbuf # 1 = 自动调节接收缓冲
sysctl net.core.rmem_max net.core.wmem_max    # setsockopt(SO_RCVBUF/SO_SNDBUF) 的上限
```

应用调用 `setsockopt(SO_RCVBUF)` 会**关闭**该连接的自动调节，一般不建议手动设置，除非有明确需求。高 BDP
链路的调参见 [TCP
参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)。

## 糊涂窗口综合征

如果接收方每次只腾出很小空间就通告（比如 1
字节），发送方也立刻发送很小的段，则头部开销远大于数据，这就是**糊涂窗口综合征（SWS）**。避免方法：

  - 接收方：可用窗口小于 $\\min(\\text{MSS},\\ \\text{RcvBuffer}/2)$ 时，通告窗口为
    0，直到腾出足够空间；
  - 发送方：积累到至少一个 MSS（或窗口的一半）才发，这与 [Nagle
    算法](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)
    相关。

## 用 ss 观察窗口

``` bash
ss -tmi dst 10.0.0.5
# skmem:(r0,rb131072,t0,tb87040,...)  接收/发送缓冲占用与上限
# rcv_space:14480                    接收缓冲自动调节的基准
# 在 Recv-Q 持续很大：应用读得慢；Send-Q 持续很大：对端接收窗口小或网络拥塞
ss -tn                               # Recv-Q / Send-Q 的含义：非监听套接字上分别是"收到未读"和"发送未确认"的字节
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP
    可靠传输](https://junxnone.github.io/xwiki/#/0573_Network_TCP_Reliable)
  - 下一篇：[TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [RFC 9293 - Transmission Control Protocol
    (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
  - [RFC 7323 - TCP Extensions for High
    Performance](https://www.rfc-editor.org/rfc/rfc7323)
  - [Linux ip-sysctl -
    tcp](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
