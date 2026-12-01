---
Title | Network TCP Header
-- | --
Created @ | `2026-12-01T12:24:50Z`
Updated @| `2026-12-01T12:24:50Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/570)

---
# TCP 报文格式

TCP（Transmission Control Protocol）在 IP 之上提供**面向连接、可靠、按字节流有序**的传输。理解 TCP 的一切机制（握手、窗口、重传、拥塞控制），第一步是看懂它的**报文头**：每个控制行为都对应头里的某个字段。

## 报文头结构

TCP 头至少 20 字节，后面可跟选项（最多再 40 字节）：

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-------------------------------+-------------------------------+
|          源端口 (16)          |         目的端口 (16)         |
+-------------------------------+-------------------------------+
|                         序号 Sequence (32)                    |
+---------------------------------------------------------------+
|                       确认号 Acknowledgment (32)              |
+-------+-----+-+-+-+-+-+-+-+-+-+-------------------------------+
| 数据  | 保留|C|E|U|A|P|R|S|F|          窗口 Window (16)       |
| 偏移  |     |W|E|R|C|S|S|Y|I|                                 |
| (4)   |     |R|C|G|K|H|T|N|N|                                 |
+-------+-----+-+-+-+-+-+-+-+-+-------------------------------+
|         校验和 Checksum (16)  |       紧急指针 Urgent (16)    |
+-------------------------------+-------------------------------+
|                    选项 Options（可变）+ 填充                 |
+---------------------------------------------------------------+
```

图中：每一行 32 位。前 8 字节是端口和序号，随后是确认号、控制标志与窗口、校验和，最后是可选项；数据偏移（Data Offset）以 4 字节为单位，给出头部总长度，所以头部最长为 $15\times4=60$ 字节。

## 字段详解

字段 | 长度 | 作用
-- | -- | --
源端口 / 目的端口 | 16 位 | 标识两端的应用；和两端 IP 一起构成**四元组**，唯一确定一条连接
序号 | 32 位 | 本报文数据的**第一个字节**在整条字节流中的编号；SYN 和 FIN 各占一个序号
确认号 | 32 位 | 期望收到的**下一个字节**的序号，同时表示该序号之前的数据都已收到（累计确认）
数据偏移 | 4 位 | 头部长度（单位 4 字节），用于找到数据起点
标志位 | 9 位 | 见下表，控制连接的建立、关闭和拥塞通告
窗口 | 16 位 | **接收窗口**：接收方告诉发送方"我还能再收多少字节"，用于流量控制（可用窗口缩放选项扩大）
校验和 | 16 位 | 覆盖头部、数据和一个伪头部（源/目的 IP、协议号、长度），检测传输错误
紧急指针 | 16 位 | 与 URG 标志配合标记紧急数据的位置，现代应用基本不用

表中三列：字段名、长度、作用。

### 标志位

标志 | 含义 | 出现场景
-- | -- | --
SYN | 同步序号，发起连接 | 三次握手的前两步
ACK | 确认号有效 | 除第一个 SYN 外几乎所有报文
FIN | 发送方数据发完，请求关闭 | 四次挥手
RST | 重置连接，立即中止 | 端口无人监听、异常关闭、防火墙拒绝
PSH | 提示接收方尽快把数据交给应用 | 一次写入的最后一个段
URG | 紧急指针有效 | 极少使用
ECE / CWR | 显式拥塞通告（ECN）相关 | 路由器标记拥塞但不丢包时

表中三列：标志、含义、出现场景。抓包时看到的 `Flags [S]`、`[S.]`、`[P.]`、`[F.]`、`[R]` 就是这些位的组合（`.` 表示只有 ACK），详见 [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)。

## 常见选项

选项 | 作用 | 说明
-- | -- | --
MSS（最大段长度） | 声明自己一次最多接收多少字节数据 | 只在 SYN 中出现；通常是 MTU 减去 40（IPv4 + TCP 头），以太网上为 1460
窗口缩放（Window Scale） | 把 16 位窗口左移若干位 | 只在 SYN 中协商；让窗口最大可达约 1 GiB，解决"长肥管道"吞吐问题
SACK Permitted / SACK | 选择性确认 | 允许接收方告知"我收到了哪些不连续的段"，见 [重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)
时间戳（Timestamp） | 测量往返时延 RTT、防止序号回绕（PAWS） | 每个段带两个 32 位时间戳
TCP Fast Open | SYN 中携带数据，省一个 RTT | 需要双方内核支持并启用

表中三列：选项、作用、说明。

窗口缩放后，实际窗口为：

$$
W_{\text{real}} = W_{\text{header}} \times 2^{S}
$$

其中：

- $W_{\text{real}}$：实际生效的接收窗口（字节）；
- $W_{\text{header}}$：报文头里 16 位窗口字段的值（最大 65535）；
- $S$：握手时协商的缩放因子（0–14），例如 $S=7$ 时窗口最大约 $65535\times128\approx 8$ MiB。

## 用 tcpdump 对照看一个报文

```bash
sudo tcpdump -ni eth0 -S -vv 'tcp port 8080' -c 3
```

```text
IP (tos 0x0, ttl 64, id 1234, proto TCP (6), length 60)
    10.0.0.2.51000 > 10.0.0.5.8080: Flags [S], cksum 0x1234, seq 3000000000, win 64240,
        options [mss 1460,sackOK,TS val 1111 ecr 0,nop,wscale 7], length 0
```

对照读法：`Flags [S]` 是 SYN；`seq` 是初始序号（随机，防止被猜测）；`win 64240` 是头部窗口字段；`options` 里有 MSS、SACK、时间戳和窗口缩放；`length 0` 表示没有数据。IP 头 `length 60` = 20（IP 头）+ 40（TCP 头含 20 字节选项）。

## 与 UDP 头的对比

UDP 头只有 8 字节（源端口、目的端口、长度、校验和），没有序号、确认、窗口，因此**不保证可靠与有序**，也没有连接状态；TCP 多出的这些字段，正是它实现可靠传输、流量控制和拥塞控制的代价与基础。

## 常见问题

1. **为什么端口只有 16 位？**最多 65535 个，其中 0–1023 为知名端口，客户端使用临时端口（Linux 默认约 32768–60999，见 `sysctl net.ipv4.ip_local_port_range`）。
2. **TCP 是"流"，没有消息边界**：应用一次 `send` 的数据可能被拆成多个段，也可能多次 `send` 被合并成一个段，应用层要自己定义分隔（长度前缀、分隔符）。
3. **头部的窗口只有 16 位，不够用？**靠窗口缩放选项扩展，且只能在握手时协商，中间设备若剥掉该选项，吞吐会受限。

## 所属系列

本文属于 xwiki [网络 RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4 传输层」章节。

## 相关文章

- 下一篇：[TCP 三次握手与四次挥手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)
- [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
- [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

- [RFC 9293 - Transmission Control Protocol (TCP)](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 7323 - TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323)
- [RFC 2018 - TCP Selective Acknowledgment Options](https://www.rfc-editor.org/rfc/rfc2018)

