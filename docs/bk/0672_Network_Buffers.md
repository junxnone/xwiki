-----

| Title     | Network Buffers                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:32Z`                               |
| Updated @ | `2026-12-01T14:43:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/672) |

-----

# 缓冲区与窗口大小

数据在网络上流动，要经过多处**缓冲**：应用缓冲、socket 发送 / 接收缓冲、qdisc、网卡 ring。**TCP 窗口**（接收窗口
`rwnd`、拥塞窗口 `cwnd`）决定能同时在途多少数据，而 **socket
缓冲区大小**直接限制窗口上限。缓冲太小跑不满带宽，太大浪费内存并造成延迟（bufferbloat）。相关概念见
[滑动窗口与流量控制](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)。

## 为什么缓冲区决定吞吐

TCP 想跑满链路，**在途未确认数据量要 ≥ 带宽时延积（BDP）**：

$$ \\text{BDP} = \\text{Bandwidth} \\times \\text{RTT} $$

其中：$\\text{Bandwidth}$ 是瓶颈带宽（字节 / 秒）；$\\text{RTT}$ 是往返时延（秒）。例：1
Gbit/s、RTT 50 ms →
$\\text{BDP}=125,\\text{MB/s}\\times0.05=6.25,\\text{MB}$。

可达吞吐受三者中最小者限制：

$$ \\text{Throughput} \\le \\frac{\\min(\\text{cwnd},\\ \\text{rwnd},\\
\\text{SndBuf})}{\\text{RTT}} $$

其中：$\\text{rwnd}$ 取决于**接收缓冲**空闲量；$\\text{SndBuf}$
是**发送缓冲**大小（未确认数据必须保留在发送缓冲里等待重传）；$\\text{cwnd}$
是拥塞窗口。**任何一个小于 BDP，吞吐就上不去**。默认缓冲约 128 KB 时，RTT=50 ms 的链路最大只有
$128\\text{KB}/0.05\\text{s}\\approx 20\\ \\text{Mbit/s}$。

## 缓冲的层次

| 缓冲              | 位置       | 控制                              | 观察                     |
| --------------- | -------- | ------------------------------- | ---------------------- |
| 应用缓冲            | 用户态      | 应用代码                            | —                      |
| **socket 接收缓冲** | 内核       | `net.ipv4.tcp_rmem`、`SO_RCVBUF` | `ss -m` 的 `rb`、`skmem` |
| **socket 发送缓冲** | 内核       | `net.ipv4.tcp_wmem`、`SO_SNDBUF` | `ss -m` 的 `tb`         |
| qdisc           | 内核（网卡之前） | `txqueuelen`、qdisc 参数           | `tc -s qdisc`          |
| 网卡 ring         | 驱动 / 硬件  | `ethtool -G`                    | `ethtool -g`           |
| 交换机 / 路由器缓冲     | 网络设备     | 设备配置                            | 设备计数                   |

表中四列：缓冲、位置、控制、观察。

## Linux TCP 缓冲参数

``` bash
sysctl net.ipv4.tcp_rmem net.ipv4.tcp_wmem                 # min default max（字节）
# 例如 4096  131072  6291456   ← 默认 128 KB，最大 6 MB（随内存增大而变）
sysctl net.core.rmem_max net.core.wmem_max                 # 手动 setsockopt 的上限（对自动调节无影响）
sysctl net.core.rmem_default net.core.wmem_default
sysctl net.ipv4.tcp_moderate_rcvbuf                        # 1：接收缓冲自动调节
sysctl net.ipv4.tcp_mem                                    # 整机 TCP 内存：low pressure high（单位：页）
sysctl net.ipv4.tcp_window_scaling net.ipv4.tcp_adv_win_scale   # 窗口缩放；接收缓冲中有多少份额作为通告窗口
```

要点：

  - **自动调节（auto-tuning）**：内核根据实际吞吐在 `[min, max]`
    范围内动态增长接收缓冲（`tcp_moderate_rcvbuf=1`），发送缓冲同理按需增长。所以**调大
    `tcp_rmem` 的 max 与 `tcp_wmem` 的 max 就够了**；
  - **`setsockopt(SO_RCVBUF/SO_SNDBUF)`
    会关闭该连接的自动调节**，并且设置的值被翻倍（内核预留开销），受
    `rmem_max`/`wmem_max` 限制，所以**一般不要手动设置**，除非明确知道需要；
  - 接收缓冲中一部分用于元数据（skb 开销），所以实际通告窗口约为缓冲的一部分：`tcp_adv_win_scale` 控制（默认 1 →
    约 1/2；新内核改为按 skb 实际使用估算）；
  - **`tcp_mem`**：整机上限，超过 pressure 值时内核开始收缩缓冲、可能丢包。

### 调到多少合适

``` bash
# 例：10 Gbit/s，RTT 20 ms → BDP = 1.25 GB/s × 0.02 = 25 MB
sudo sysctl -w net.ipv4.tcp_rmem="4096 131072 33554432"      # max 32 MB ≥ BDP
sudo sysctl -w net.ipv4.tcp_wmem="4096 65536 33554432"
sudo sysctl -w net.core.rmem_max=33554432 net.core.wmem_max=33554432
```

经验：max 取 **BDP 的 1–2 倍**。连接很多时**不要**盲目调大 max——每条高吞吐连接可占数十 MB
内存；只对少数大流所在的机器放大。内存估算：

$$ M \\approx N\_{\\text{active}} \\times (\\text{rmem} + \\text{wmem})
$$

其中：$N\_{\\text{active}}$ 是同时高吞吐的连接数；`rmem`、`wmem` 是每条连接实际使用的缓冲（自动调节后接近
BDP）。

## 窗口缩放

TCP 头里窗口字段仅 16 位（最大 64 KB），**窗口缩放选项**（握手时协商，移位 0–14）使窗口最大可达约 1 GB：

``` bash
sysctl net.ipv4.tcp_window_scaling                # 必须为 1
ss -ti dst 10.0.0.5 | grep -o "wscale:[0-9,]*"     # 协商的缩放因子（本端,对端）
sudo tcpdump -ni eth0 'tcp[tcpflags] & tcp-syn != 0' -vv | grep -o "wscale [0-9]*"
```

若中间设备（老旧防火墙、负载均衡）**剥除 wscale 选项**，窗口被限制在 64
KB，长距离吞吐会极低——典型表现：本地快、跨地域很慢，抓包看
SYN 里没有 `wscale`。

## 观察当前连接

``` bash
ss -tmi dst 10.0.0.5
# skmem:(r0,rb131072,t0,tb87040,f4096,w0,o0,bl0,d0)
#       r  已用接收内存   rb 接收缓冲上限   t 已用发送内存  tb 发送缓冲上限
# rcv_space:14480      接收缓冲自动调节使用的基准
# cwnd:10 ssthresh:20  rcv_ssthresh:64088  send 36Mbps
# rwnd_limited:200ms(15.0%)  sndbuf_limited:0ms     ← 受接收窗口 / 发送缓冲限制的时间占比
ss -tn                                           # Recv-Q / Send-Q：非 LISTEN 时分别为"收到未读"和"已发未确认"字节
cat /proc/net/sockstat                           # TCP: inuse orphan tw alloc mem（mem 单位页）
nstat -az TcpExtTCPMemoryPressures TcpExtTCPRcvCollapsed TcpExtTCPRcvQDrop
```

解读：

  - **`rwnd_limited` 占比高** → 接收端窗口小：应用读得慢，或接收缓冲 max 太小；
  - **`sndbuf_limited` 占比高** → 发送缓冲不够：调大 `tcp_wmem` max；
  - **`cwnd` 小** → 丢包导致拥塞窗口收缩，见 [TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)；
  - **`Recv-Q` 持续很大**：应用没有及时 `read`；
  - **`Send-Q` 持续很大**：对端慢或网络拥塞；
  - `TcpExtTCPMemoryPressures` 增长：整机 `tcp_mem` 紧张。

## UDP 缓冲

UDP 没有流控，**接收缓冲满就直接丢包**：

``` bash
sysctl net.core.rmem_default net.core.rmem_max
nstat -az UdpRcvbufErrors UdpSndbufErrors UdpInErrors     # UdpRcvbufErrors 增长 = 缓冲溢出
ss -ulnp                                                  # Recv-Q 堆积
# 应用：setsockopt(SO_RCVBUF, 16MB)，且受 rmem_max 限制
sudo sysctl -w net.core.rmem_max=26214400
```

高速 UDP（视频流、日志收集、DNS）常需要调大 `rmem_max` 并在应用里设置 `SO_RCVBUF`，同时让应用读得更快（多线程 /
`recvmmsg` 批量读取）。

## Bufferbloat：缓冲并非越大越好

路由器 / 网卡 / qdisc 里**过大的缓冲**让队列被填满，造成几百毫秒甚至秒级的排队延迟，而吞吐没有提升。症状：下载大文件时 ping
延迟暴涨。

缓解：

  - 主动队列管理：`fq_codel`、`cake`（`tc qdisc replace dev eth0 root fq_codel`）；
  - BBR（不靠填满队列探测带宽），见 [TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)；
  - `net.ipv4.tcp_notsent_lowat`：限制已写入但尚未发出的数据量，降低发送端内部排队；
  - 在瓶颈链路出口做整形，让队列留在自己可控的设备上。

<!-- end list -->

``` bash
ping 8.8.8.8 & iperf3 -c <server> -t 20           # 观察满载时 ping 延迟是否暴涨
tc -s qdisc show dev eth0
```

## 应用层缓冲与背压

  - 读：应用读得慢 → 接收缓冲满 → 窗口为 0 → 发送方暂停（TCP 内置的**背压**）；
  - 写：非阻塞 `write` 返回部分写入或 `EAGAIN`，应用要保存剩余数据并等待可写事件，不要无限堆积在内存；
  - 使用合适的缓冲区大小（64 KB–1 MB）和批量读写（`readv`/`writev`、`sendfile`）；
  - 代理 / 转发程序要把"一端慢"传递成对另一端的**限速**，否则内存暴涨。

## 常见问题

1.  **跨地域传输慢但本地快**：缓冲 / 窗口 \< BDP；检查 `wscale`、调大缓冲、多流并行；
2.  **单个连接吞吐上不去，多个连接合计正常**：窗口限制或丢包导致 cwnd 小；
3.  **`SO_RCVBUF` 设了反而慢**：关闭了自动调节，且受 `rmem_max` 限制；
4.  **内存暴涨**：缓冲 max 太大 × 连接太多；`tcp_mem` 压力；
5.  **延迟高**：Bufferbloat，使用 AQM；
6.  **容器里的缓冲参数**：`tcp_rmem` / `tcp_wmem` 命名空间化，需在容器 / Pod 内设置。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [TCP
    滑动窗口与流量控制](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)
  - [sysctl
    网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)
  - [TCP
    参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)

## Reference

  - [Linux ip-sysctl - tcp\_rmem /
    tcp\_wmem](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
  - [RFC 7323 - TCP Extensions for High
    Performance](https://www.rfc-editor.org/rfc/rfc7323)
  - [Bufferbloat.net](https://www.bufferbloat.net/)
  - [ESnet - Host Tuning](https://fasterdata.es.net/host-tuning/linux/)
