-----

| Title     | Network Packet Path                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:16Z`                               |
| Updated @ | `2026-12-01T14:43:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/667) |

-----

# 一个包的接收与发送路径

从应用调用 `send()` 到比特上线，或从网线收到比特到 `recv()`
返回数据，包在内核里经过了很多层。把这条路径走一遍，你就知道每个**计数器、队列、sysctl、工具**对应在哪一环，也就知道遇到丢包、延迟、CPU
高占用该去哪里看。

## 总览

``` mermaid
flowchart TB
    subgraph TX[发送路径]
      A1[应用 send / write] --> A2[socket 发送缓冲 sk_wmem]
      A2 --> A3["TCP / UDP：分段、拥塞控制、重传队列"]
      A3 --> A4["IP：路由查找、netfilter OUTPUT / POSTROUTING"]
      A4 --> A5["邻居子系统：ARP / NDP 获取目的 MAC"]
      A5 --> A6["qdisc 队列规则（fq_codel / pfifo_fast）"]
      A6 --> A7["驱动 TX ring → 网卡 DMA 发送"]
    end
    subgraph RX[接收路径]
      B1["网卡 DMA 到 RX ring → 硬中断"] --> B2["NAPI 软中断轮询：GRO 合并"]
      B2 --> B3["netfilter PREROUTING → 路由决策"]
      B3 -->|本机| B4["INPUT → TCP / UDP 处理：序号、ACK、窗口"]
      B3 -->|转发| B7["FORWARD → POSTROUTING → 发送"]
      B4 --> B5["socket 接收缓冲 sk_rmem"]
      B5 --> B6[应用 recv / read]
    end
```

图中：上半部分是发送，下半部分是接收；两边都经过传输层、IP 层、netfilter 钩子、网卡驱动。关键的**缓冲点**有：socket
缓冲、qdisc、网卡 ring、`netdev_backlog`；每个缓冲满都意味着丢包或阻塞。

## 发送路径详解

### 1\. 应用与 socket 层

  - `send()/write()` 把用户数据拷贝进 **socket 发送缓冲**（`SO_SNDBUF`，由
    `net.ipv4.tcp_wmem` 控制）；缓冲满则阻塞（阻塞 socket）或返回 `EAGAIN`（非阻塞）；
  - `sendfile()` / `splice()` / `MSG_ZEROCOPY` 可避免用户态到内核态的拷贝；
  - `TCP_NODELAY`、`TCP_CORK` 影响何时真正发出，见
    [Nagle](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)。

### 2\. 传输层（TCP）

  - 根据 MSS、`cwnd`、`rwnd` 决定可发多少，分成**段**（segment）；
  - 保存到**重传队列**，等待 ACK；
  - 为提高效率，可交给网卡做**分段卸载（TSO/GSO）**：内核只构造一个"超大包"（最大 64 KB），由网卡硬件切成 MTU
    大小的帧，见 [TSO GSO
    GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)；
  - 工具：`ss -tmi`（cwnd、rtt、重传、skmem）。

### 3\. IP 层与 netfilter

  - **路由查找**：决定出接口与下一跳（`ip route get`）；
  - netfilter 钩子：`OUTPUT`（本机产生的包）→ `POSTROUTING`（SNAT/MASQUERADE），见
    [iptables 与
    nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)；
  - **conntrack** 在这里记录连接状态，见
    [conntrack](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)；
  - 需要时分片（UDP / 非 DF）。

### 4\. 邻居子系统

用 ARP / NDP 得到下一跳的 MAC（查邻居表，见
[ARP](https://junxnone.github.io/xwiki/#/0614_Network_ARP)）。未解析完成的包先排队等待，邻居表满或解析失败会丢包（`neighbour
table overflow`）。

### 5\. qdisc 与网卡

  - 包进入网卡的**排队规则（qdisc）**：默认 `fq_codel`（或
    `pfifo_fast`/`fq`），负责排队、公平调度、整形、AQM；`tc
    -s qdisc` 可见 `dropped`、`backlog`；
  - 驱动把包放入网卡的 **TX ring**，网卡 **DMA** 取出并发送；发送完成后产生中断，由软中断回收缓冲（`NET_TX`）。

<!-- end list -->

``` bash
tc -s qdisc show dev eth0
ethtool -S eth0 | grep -i tx_
ip -s link show eth0                  # TX packets/errors/dropped/carrier
```

## 接收路径详解

### 1\. 网卡到内存

  - 网卡收到帧，校验 FCS；
  - 通过 **DMA** 把帧直接写入驱动预先分配的 **RX ring** 中的缓冲（零 CPU 拷贝）；
  - 触发硬中断，驱动调度 **NAPI**，见
    [网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)。

### 2\. 软中断轮询与 GRO

  - `NET_RX` 软中断中，`napi_poll` 批量取包；
  - **GRO**（Generic Receive
    Offload）把同一流的连续小包**合并**成大包再往上送，减少协议栈的每包开销（所以抓包能看到大于
    MTU 的"包"）；
  - 每包分配 `sk_buff`（skb）：内核里的包描述符，贯穿整个协议栈，包含指针、元数据，数据尽量不拷贝。

### 3\. 链路层到 IP 层

  - 解析以太网头，按 EtherType 分发（IPv4 / IPv6 / ARP）；
  - netfilter：`PREROUTING`（DNAT、conntrack 创建 / 查找）→ **路由决策**：目的是本机 →
    `INPUT`；否则 → `FORWARD`（需 `ip_forward=1`）→ `POSTROUTING` → 发送；
  - `rp_filter` 反向路径检查、IP 分片重组（受 `ipfrag_*` 限制）。

### 4\. 传输层

  - 按四元组在**哈希表**中查找 socket（`ss` 看到的就是这张表）；
  - TCP：检查序号与窗口、处理 ACK、乱序队列、更新 `rwnd`、触发 ACK；
  - 找不到 socket：TCP 回 RST，UDP 回 ICMP 端口不可达；
  - 数据放入 socket **接收缓冲**（`tcp_rmem`），唤醒等待的应用（`epoll`/`recv`），见 [阻塞 非阻塞
    多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)。

### 5\. 应用读取

`recv()`/`read()` 把数据从内核缓冲**拷贝**到用户缓冲；`MSG_ZEROCOPY`/`io_uring`/`AF_XDP`
可减少拷贝。读得慢 → 接收缓冲满 → TCP 窗口变小甚至为 0（见
[滑动窗口](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)）→
发送方被限速；UDP 则直接丢包（`UdpRcvbufErrors`）。

## 每一环的队列与丢包计数

| 环节          | 缓冲 / 队列                           | 满了的后果                         | 观察                                |
| ----------- | --------------------------------- | ----------------------------- | --------------------------------- |
| 网卡 RX ring  | `ethtool -g`                      | `rx_missed`、`rx_no_buffer`    | `ethtool -S`                      |
| 软中断 backlog | `netdev_max_backlog`              | `softnet_stat` 第 2 列 dropped  | `/proc/net/softnet_stat`          |
| 半 / 全连接队列   | `tcp_max_syn_backlog`、`somaxconn` | SYN / ACK 被丢                  | `ss -ltn`、`nstat ListenOverflows` |
| socket 接收缓冲 | `tcp_rmem` / `rmem_max`           | 窗口缩小 / UDP 丢包                 | `ss -m`、`nstat UdpRcvbufErrors`   |
| socket 发送缓冲 | `tcp_wmem`                        | `send` 阻塞 / EAGAIN            | `ss -m`                           |
| qdisc       | `txqueuelen`、qdisc limit          | `dropped`                     | `tc -s qdisc`                     |
| 网卡 TX ring  | `ethtool -g`                      | 发送停顿                          | `ethtool -S`                      |
| conntrack   | `nf_conntrack_max`                | `table full, dropping packet` | `conntrack -S`、`dmesg`            |

表中四列：环节、缓冲 / 队列、满了的后果、观察。排查丢包按这张表**从下到上、从上到下**逐点核对，见
[丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)。

## 用工具跟踪

``` bash
# 路径上的函数调用与耗时（需要 root 与 perf / bpftrace）
sudo perf trace -e 'net:*' --no-syscalls -a sleep 1
sudo perf record -g -a -e 'skb:kfree_skb' -- sleep 5 && sudo perf report         # 哪里丢弃了 skb（kfree_skb）
sudo bpftrace -e 'tracepoint:skb:kfree_skb { @[args->location] = count(); }'      # 统计丢包发生的内核位置
sudo dropwatch -l kas                                                           # 实时显示丢包的内核函数
sudo bpftrace -e 'kprobe:tcp_retransmit_skb { @[comm] = count(); }'               # 谁在重传
sudo bpftrace -e 'tracepoint:net:netif_receive_skb { @pkts = count(); }'
ftrace / trace-cmd record -p function_graph -g ip_rcv                              # 函数调用图
nstat -az | grep -i -E "drop|err"
```

`kfree_skb` 的 `location`（内核函数地址）加上 `/proc/kallsyms`
能指出包是在**哪个函数里被丢弃**——如
`nf_hook_slow`（防火墙）、`tcp_v4_rcv`（校验失败 / socket
缺失）、`ip_rcv_finish`（路由问题）、`__netif_receive_skb_core`（VLAN /
无处理者）。

## 优化思路对应的位置

| 目标          | 手段                                       | 作用的环节                                                                            |
| ----------- | ---------------------------------------- | -------------------------------------------------------------------------------- |
| 降低每包 CPU 开销 | TSO / GSO / GRO、Jumbo Frame、批处理          | 传输层、驱动                                                                           |
| 扩展到多核       | RSS / RPS / RFS / XPS、多队列、`SO_REUSEPORT` | 网卡、软中断、socket                                                                    |
| 绕过内核        | DPDK、AF\_XDP、io\_uring                   | 整条路径                                                                             |
| 早期丢弃        | XDP / eBPF 过滤（DDoS）                      | 驱动入口，见 [eBPF 与 XDP 网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP) |
| 减少拷贝        | `sendfile`、`splice`、`MSG_ZEROCOPY`       | socket 层                                                                         |
| 降低延迟        | 中断合并调小、busy polling、`TCP_NODELAY`        | 网卡、socket                                                                        |

表中三列：目标、手段、作用的环节。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)
  - [conntrack
    连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)
  - [缓冲区与窗口大小](https://junxnone.github.io/xwiki/#/0672_Network_Buffers)

## Reference

  - [Monitoring and Tuning the Linux Networking Stack: Sending
    Data](https://blog.packagecloud.io/monitoring-tuning-linux-networking-stack-sending-data/)
  - [Illustrated Guide to Monitoring and Tuning the Linux Networking
    Stack: Receiving
    Data](https://blog.packagecloud.io/illustrated-guide-monitoring-tuning-linux-networking-stack-receiving-data/)
  - [Linux Kernel Networking
    documentation](https://www.kernel.org/doc/html/latest/networking/index.html)
  - [Netfilter Packet
    Flow](https://upload.wikimedia.org/wikipedia/commons/3/37/Netfilter-packet-flow.svg)
