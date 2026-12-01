-----

| Title     | Network TCP Reliable                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:24:59Z`                               |
| Updated @ | `2026-12-01T12:24:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/573) |

-----

# TCP 可靠传输

IP 层只"尽力而为"：包可能丢失、重复、乱序、损坏。TCP
在其上用**序号、确认、校验和、重传、窗口**这套组合，给应用呈现出可靠、有序的字节流。本文讲前两项和整体思路，窗口和重传分别见后续文章。

## 可靠性靠哪些机制

| 问题        | TCP 的对策                 |
| --------- | ----------------------- |
| 数据损坏      | 校验和；校验失败的段直接丢弃，等同于丢包    |
| 丢包        | 接收方确认，发送方超时 / 收到重复确认后重传 |
| 乱序        | 序号：接收方按序号重新排列后再交给应用     |
| 重复        | 序号：已收到的字节再来一次直接丢弃       |
| 发送过快淹没接收方 | 接收窗口（流量控制）              |
| 发送过快淹没网络  | 拥塞窗口（拥塞控制）              |

表中两列：问题和对策。

## 序号：给每个字节编号

TCP 把应用数据看作**字节流**，序号标识的是字节位置，而不是"第几个包"：

  - 一个段的序号 = 该段**第一个字节**的编号；
  - 段的下一个序号 = 序号 + 段内数据长度（SYN、FIN 各额外占 1）；
  - 序号是 32 位，到达 $2^{32}$ 后回绕到 0，在高速链路上要靠**时间戳选项**（PAWS）区分新旧报文。

<!-- end list -->

``` text
发送 A→B：
  seq=1000 len=500  → 覆盖字节 1000..1499
  seq=1500 len=500  → 覆盖字节 1500..1999
  seq=2000 len=500  → 覆盖字节 2000..2499
B 的确认： ack=2500  ← 表示 2500 之前的字节都收到了，期待 2500
```

## 确认：累计确认

确认号 `ack=N` 的含义是："序号**小于 N** 的所有字节我都已按序收到，请从 N 开始发"。这是**累计确认**：

  - 只要前面的数据连续到达，一个 ACK 就能确认多个段，所以接收方可以**每两个段回一个 ACK**（延迟确认，见 [Nagle
    与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)）；
  - ACK 丢了没关系，后面更大的 ACK 会覆盖它；
  - 缺点：中间丢了一段，后面即使收到了更多数据，ACK 也只能停在缺口处，发送方无法知道缺口之后哪些已到达——这由 **SACK**
    选项补充。

<!-- end list -->

``` mermaid
sequenceDiagram
    participant A as 发送方
    participant B as 接收方
    A->>B: seq=1000 len=500
    A->>B: seq=1500 len=500（丢失）
    A->>B: seq=2000 len=500
    B-->>A: ack=1500（收到 1000-1499）
    B-->>A: ack=1500（重复 ACK：2000 到了但 1500 缺）
    Note over A: 超时或收到 3 个重复 ACK 后重传 seq=1500
    A->>B: seq=1500 len=500
    B-->>A: ack=2500（缺口补上，一次确认到 2499）
```

图中：第二个段丢失后，接收方对随后到达的段只能重复发 `ack=1500`（重复确认）；发送方重传缺失的段后，接收方的 ACK 一次性跳到
2500，因为 2000–2499 早已缓存。这个过程说明：**接收方缓存乱序数据、ACK 只推进连续部分**，是可靠传输的关键。

## 发送方需要记录什么

发送方为每条连接维护三个关键点（以字节序号表示）：

``` text
已确认 | 已发送未确认（在途） | 可发送（窗口内未发） | 窗口外（暂不能发）
       ^SND.UNA              ^SND.NXT                ^SND.UNA + 窗口
```

  - `SND.UNA`：最早一个**未被确认**的序号；
  - `SND.NXT`：下一个要发送的新序号；
  - 在途数据量 = `SND.NXT − SND.UNA`，不能超过发送窗口（见
    [滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)）。

每个发出的段进入**重传队列**，直到被确认才释放，期间保持一个重传定时器。

## 超时时间 RTO 如何估计

重传超时（RTO）不能太短（造成无谓重传）也不能太长（丢包后等待久）。TCP 持续测量往返时间 RTT，并用指数加权平均估计：

$$ \\text{SRTT} \\leftarrow (1-\\alpha),\\text{SRTT} + \\alpha, R,
\\qquad \\text{RTTVAR} \\leftarrow (1-\\beta),\\text{RTTVAR} +
\\beta,\\lvert \\text{SRTT} - R\\rvert $$

$$ \\text{RTO} = \\text{SRTT} + \\max(G,; 4\\times\\text{RTTVAR}) $$

其中：

  - $R$：本次测得的 RTT 样本（用时间戳选项测量，不对重传过的段采样，避免歧义，即 Karn 算法）；
  - $\\text{SRTT}$：平滑后的 RTT 平均值；$\\alpha=1/8$；
  - $\\text{RTTVAR}$：RTT 的平均偏差，衡量抖动；$\\beta=1/4$；
  - $G$：定时器粒度；
  - $\\text{RTO}$：重传超时时间。Linux 下限为 200 ms（`TCP_RTO_MIN`），上限 120 秒；超时重传时
    RTO **指数退避**（每次翻倍）。

抖动大的链路 RTO 会自动变大，所以 `ss -ti` 里看到的 `rto:` 能反映链路质量，见
[ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)。

## 校验和

校验和覆盖 **TCP 头 + 数据 + 伪头部**（源/目的 IP、协议号、TCP 长度），是 16
位反码求和。它只能检测较简单的错误；现代网卡通常做**校验和卸载**，所以在**本机**抓包看到发出的包校验和显示
`incorrect` 往往是误报（包还没经过网卡计算）。

## 动手：观察确认与重传

``` bash
# 用 tc 在回环或虚拟网卡上人为制造 10% 丢包，观察重传
sudo tc qdisc add dev lo root netem loss 10%
iperf3 -s &                 # 或 nc / curl 到本机服务
iperf3 -c 127.0.0.1 -t 5
ss -ti dst 127.0.0.1        # 查看 retrans、rto、cwnd 的变化
nstat -az TcpRetransSegs
sudo tc qdisc del dev lo root        # 实验完记得清理
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP 状态机与
    TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)
  - 下一篇：[TCP
    滑动窗口与流量控制](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)
  - [TCP
    重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)

## Reference

  - [RFC 9293 - Transmission Control Protocol
    (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
  - [RFC 6298 - Computing TCP's Retransmission
    Timer](https://www.rfc-editor.org/rfc/rfc6298)
  - [RFC 7323 - TCP Extensions for High
    Performance](https://www.rfc-editor.org/rfc/rfc7323)
