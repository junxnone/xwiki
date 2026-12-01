-----

| Title     | Network Performance Metrics                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:23Z`                               |
| Updated @ | `2026-12-01T14:04:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/601) |

-----

# 带宽 延迟 丢包 抖动

描述网络质量的四个基本指标：**带宽、延迟、丢包、抖动**。它们彼此影响，不同应用关心的重点也不同：下载大文件看带宽，网页和 API
看延迟，视频会议看丢包与抖动，游戏看延迟与抖动。

## 带宽（Bandwidth）

链路**每秒能传输的最大数据量**，像水管的粗细。

  - 带宽是上限（容量），实际吞吐量受丢包、延迟、窗口、对端性能影响；
  - 瓶颈在**路径上最窄的那一段**；
  - 上行与下行常不对称（家庭宽带）。

<!-- end list -->

``` bash
iperf3 -s                           # 服务端
iperf3 -c <server> -t 10            # 测 TCP 带宽
iperf3 -c <server> -u -b 100M       # 测 UDP（可同时看丢包与抖动）
speedtest-cli                       # 测到公网测速点的带宽
```

## 延迟（Latency）

数据从发出到到达（或往返）所需的时间，由四部分组成：

$$ D = D\_{\\text{传输}} + D\_{\\text{传播}} + D\_{\\text{排队}} +
D\_{\\text{处理}} $$

其中：

  - $D\_{\\text{传输}} = L/R$：把 $L$ 比特放到速率 $R$ 的链路上需要的时间（序列化延迟）；
  - $D\_{\\text{传播}} = d/v$：信号在介质中走过距离 $d$ 的时间，光纤中速度 $v\\approx
    2\\times10^8$ m/s，约 5 μs/km；
  - $D\_{\\text{排队}}$：在路由器队列里等待的时间，拥塞时会急剧增加（bufferbloat）；
  - $D\_{\\text{处理}}$：设备处理包头、查表所需的时间，通常微秒级。

例：北京到上海约 1300 km，仅传播延迟单程就约 6.5 ms，RTT 至少 13 ms——**光速限制无法通过加带宽消除**。

``` bash
ping -c 20 8.8.8.8                  # RTT 的 min/avg/max/mdev
mtr -rwzbc 100 8.8.8.8              # 逐跳延迟与丢包
curl -o /dev/null -s -w 'connect:%{time_connect} ttfb:%{time_starttransfer} total:%{time_total}\n' https://example.com
```

## 丢包（Packet Loss）

数据包在传输中丢失的比例。原因：

  - 路由器**队列溢出**（拥塞，最常见）；
  - 链路误码（无线干扰、线缆故障、光模块劣化）；
  - 设备限速、ACL 丢弃、CPU 过载；
  - 路由或 MTU 问题。

丢包对 TCP 的影响很大：每次丢包触发重传并缩小拥塞窗口。稳态吞吐近似（Mathis）：

$$ \\text{Throughput} \\approx
\\frac{\\text{MSS}}{\\text{RTT}}\\cdot\\frac{1.22}{\\sqrt{p}} $$

其中：$\\text{MSS}$ 是最大段长度，$\\text{RTT}$ 是往返时延，$p$ 是丢包率。丢包率 1%、RTT 50
ms、MSS 1460 B 时，吞吐上限约 $1460\\times8/0.05\\times 12.2\\approx 2.8$
Mbit/s，不管链路有多宽——见
[拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)。UDP
不重传，丢包直接表现为卡顿或花屏。

``` bash
ping -c 100 -i 0.2 10.0.0.5 | tail -3          # packet loss 百分比
nstat -az TcpRetransSegs TcpOutSegs            # TCP 重传率
ip -s link show eth0                           # 接口的 errors / dropped
```

## 抖动（Jitter）

**延迟的变化量**。平均延迟 30 ms 但在 10–200 ms 之间波动，实时音视频就会卡顿。常用定义（RFC 3550）：

$$ J\_i = J\_{i-1} + \\frac{|D(i-1,i)| - J\_{i-1}}{16} $$

其中：$J\_i$ 是第 $i$ 个包处的抖动估计；$D(i-1,i)$ 是相邻两个包的"到达间隔与发送间隔之差"；除以 16
是指数平滑，使估计平稳。

接收端用**抖动缓冲**抹平它，见
[抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)。测量：`ping`
的 `mdev`、`iperf3 -u` 输出的 Jitter、`mtr` 的 `StDev`。

## 四者的关系

  - **带宽 × 延迟 = BDP**：决定窗口要多大才能跑满链路，见
    [滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)；
  - **拥塞同时导致丢包、排队延迟和抖动**增加；
  - **丢包 + 高延迟**让 TCP 吞吐远低于带宽；
  - 带宽增加不能降低传播延迟。

## 不同应用的需求（经验值）

| 应用      | 带宽            | 延迟           | 丢包      | 抖动       |
| ------- | ------------- | ------------ | ------- | -------- |
| 网页浏览    | 中             | \< 100 ms    | 低       | 不敏感      |
| 大文件下载   | 越大越好          | 不敏感          | \< 1%   | 不敏感      |
| 视频会议    | 1–4 Mbit/s    | \< 150 ms 单向 | \< 1%   | \< 30 ms |
| 云游戏     | 15–50 Mbit/s  | \< 50 ms     | \< 0.5% | \< 10 ms |
| VoIP 语音 | \< 0.1 Mbit/s | \< 150 ms 单向 | \< 1%   | \< 30 ms |

表中五列：应用与四项指标要求，都是经验值。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [网络术语与单位速查](https://junxnone.github.io/xwiki/#/0600_Network_Terms_Units)
  - [带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure)
  - [TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)

## Reference

  - [RFC 3550 - RTP（含抖动计算）](https://www.rfc-editor.org/rfc/rfc3550)
  - [RFC 2544 - Benchmarking Methodology for Network Interconnect
    Devices](https://www.rfc-editor.org/rfc/rfc2544)
  - [Mathis et al. - TCP throughput
    model](https://dl.acm.org/doi/10.1145/263932.264023)
