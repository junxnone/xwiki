-----

| Title     | Network Capture Reading                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:51Z`                               |
| Updated @ | `2026-12-01T14:36:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/661) |

-----

# 解读抓包 握手与重传

会抓包不等于会读包。本文用一些典型的 **tcpdump / Wireshark
输出**，教你从抓包里读出**连接建立、数据传输、重传、窗口、关闭**的故事，并快速判断问题在网络、服务端还是客户端。TCP
协议基础见 [TCP
三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)、[重传](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)。

## 读懂 tcpdump 一行

``` text
10:00:00.100000 IP 10.0.0.2.51000 > 10.0.0.5.8080: Flags [S], seq 3000000000, win 64240, options [mss 1460,sackOK,TS val 100 ecr 0,nop,wscale 7], length 0
```

| 部分                                  | 含义                                                          |
| ----------------------------------- | ----------------------------------------------------------- |
| `10:00:00.100000`                   | 时间戳（微秒）                                                     |
| `IP 10.0.0.2.51000 > 10.0.0.5.8080` | 源 IP.端口 \> 目的 IP.端口                                         |
| `Flags [S]`                         | TCP 标志：`S` SYN，`.` ACK，`P` PSH，`F` FIN，`R` RST，`S.` SYN+ACK |
| `seq`                               | 序号；常用 `-S` 显示绝对值，否则显示相对序号                                   |
| `ack`                               | 确认号（期望收到的下一个字节）                                             |
| `win`                               | 通告的接收窗口（需乘以 wscale 因子）                                      |
| `options`                           | MSS、SACK、时间戳、窗口缩放                                           |
| `length`                            | 载荷字节数                                                       |

表中两列：部分、含义。常用选项：`-n` 不解析名字、`-S` 绝对序号、`-ttt` 与上一个包的间隔、`-tttt` 日期时间、`-vv`
详细、`-X` 十六进制+ASCII。

## 场景 1：正常的连接建立与关闭

``` text
00.000 C > S: Flags [S],  seq 100, win 64240, options [mss 1460,sackOK,TS val 1,ecr 0,wscale 7]
00.010 S > C: Flags [S.], seq 500, ack 101, win 65160, options [mss 1460,sackOK,TS val 9,ecr 1,wscale 7]
00.010 C > S: Flags [.],  ack 501, win 502
00.011 C > S: Flags [P.], seq 101:201, ack 501, length 100         ← 请求
00.012 S > C: Flags [.],  ack 201                                    ← 服务端确认
00.060 S > C: Flags [P.], seq 501:1961, ack 201, length 1460         ← 响应
00.060 C > S: Flags [.],  ack 1961
00.200 C > S: Flags [F.], seq 201, ack 1961                          ← 客户端关闭
00.201 S > C: Flags [F.], seq 1961, ack 202
00.201 C > S: Flags [.],  ack 1962
```

要点：**SYN → SYN+ACK → ACK** 的间隔就是 **RTT**（这里 10 ms）；`seq 101:201` 表示发送了序号
101–200 共 100 字节；对方 `ack 201` 表示"201 之前都收到了"；时间间隔 `00.012 → 00.060` 的 48
ms 是**服务端处理时间**（应用思考时间）。

## 场景 2：连接失败的三种形态

``` text
# A. 无响应（SYN 重传，间隔 1、2、4 秒）→ 超时
00.000 C > S: Flags [S], seq 100
01.000 C > S: Flags [S], seq 100
03.000 C > S: Flags [S], seq 100
07.000 C > S: Flags [S], seq 100
# B. 端口未监听 / 被 reject → 立刻 RST
00.000 C > S: Flags [S], seq 100
00.001 S > C: Flags [R.], seq 0, ack 101        ← "Connection refused"
# C. 防火墙返回 ICMP 不可达
00.000 C > S: Flags [S]
00.001 R > C: ICMP host 10.0.0.5 unreachable - admin prohibited       ← "No route to host / administratively prohibited"
```

| 现象                   | 含义                                                    |
| -------------------- | ----------------------------------------------------- |
| SYN 反复发送无回应          | 丢包 / 防火墙 DROP / 目标不可达 / 路由不通（**要在服务端同时抓包**，看是否收到 SYN） |
| SYN 后立刻 RST          | 端口无服务或被拒绝                                             |
| SYN+ACK 返回但客户端不回 ACK | 客户端侧丢弃（防火墙、`rp_filter`、非对称路由）                         |
| SYN+ACK 重复发出         | 服务端没收到客户端的 ACK，三次握手没完成                                |

表中两列：现象、含义。

## 场景 3：重传与丢包

``` text
00.100 C > S: Flags [P.], seq 1:1461, ack 1, length 1460
00.300 C > S: Flags [P.], seq 1:1461, ack 1, length 1460      ← 同一序号再次出现 = 重传（间隔 200ms ≈ RTO）
00.700 C > S: Flags [P.], seq 1:1461, ack 1, length 1460      ← RTO 翻倍：400ms
```

``` text
# 乱序/丢包引起的重复 ACK 与快速重传
00.100 C > S: seq 1:1461
00.100 C > S: seq 1461:2921   （丢失，服务端没收到）
00.100 C > S: seq 2921:4381
00.101 S > C: ack 1461                    ← 收到第一个
00.102 S > C: ack 1461, options [sack 2921:4381]    ← 重复 ACK + SACK：收到了 2921 之后的
00.102 S > C: ack 1461, options [sack 2921:5841]    ← 再一个重复 ACK
00.103 S > C: ack 1461, options [sack 2921:7301]    ← 第 3 个重复 ACK → 触发快速重传
00.103 C > S: seq 1461:2921               ← 快速重传，不等 RTO
00.104 S > C: ack 7301                    ← 缺口补齐，一次确认到 7301
```

判断：

  - **间隔约 200 ms 起、成倍增长**：超时重传（RTO），对端或链路中断/严重丢包；
  - **三个重复 ACK 之后重传**：快速重传，只是轻微丢包；
  - **SACK 块**指出缺口位置，Wireshark 会标注 `[TCP Retransmission]` `[TCP Fast
    Retransmission]` `[TCP Dup ACK]`；
  - **要判断丢包发生在哪一段**：在发送端和接收端**同时抓包**，对比——发送端有、接收端没有 = 中间丢；接收端有而发送端没收到
    ACK = 回程丢。

## 场景 4：窗口问题

``` text
S > C: Flags [.], ack 5001, win 0                ← 接收方通告零窗口：缓冲满，应用读得慢
C > S: Flags [.], seq 5001:5002, length 1        ← 发送方的零窗口探测（Window Probe）
S > C: Flags [.], ack 5001, win 0
...
S > C: Flags [.], ack 5001, win 65535            ← 窗口恢复（Window Update）
```

  - **`win 0` 频繁出现**：**接收端应用处理慢**（CPU 忙、磁盘慢、被阻塞），不是网络问题；
  - **发送方"一次发一包就等"**：窗口太小或被 `cwnd` 限制；
  - **"窗口已满，但迟迟没有更新"**：丢了窗口更新（用 `win` 变化追踪）；
  - 校验窗口缩放：`win` 值要乘以握手里的 `wscale`，抓不到握手时 Wireshark 无法正确显示窗口。

## 场景 5：延迟在哪一段

用 `-ttt` 显示与上一包的间隔，找出**最大间隔**：

``` bash
sudo tcpdump -ni eth0 -ttt 'host 10.0.0.5 and tcp port 8080' -c 30
```

| 间隔位置                 | 说明                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------- |
| SYN → SYN+ACK 慢      | 网络往返慢，或服务端 accept 队列繁忙                                                                  |
| ACK → 请求慢            | 客户端应用准备时间                                                                               |
| **请求 → 响应首包慢**       | **服务端处理慢**（最常见）                                                                         |
| 响应分段之间慢              | 带宽 / 拥塞 / 发送端缓冲；对照 `cwnd`                                                               |
| 最后 → FIN 慢           | 连接保持/空闲，keep-alive                                                                      |
| `[.] ack` 固定 \~40 ms | Nagle + 延迟确认，见 [Nagle 与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle) |

表中两列：间隔位置、说明。

## 场景 6：异常的 RST 与连接中止

``` text
S > C: Flags [R.], seq 1961, ack 201           ← 服务端主动重置：应用崩溃 / 超时 / 连接数限制 / 收到未知连接
C > S: Flags [R]                                ← 客户端 `SO_LINGER=0` 关闭，或进程退出
```

  - **谁先发 RST**很关键：中间设备（防火墙、负载均衡、IPS）注入 RST 的包通常 **TTL / IP id
    与正常流量不一致**；
  - 空闲超时后再发数据收到 RST：中间 NAT / LB 表项过期，见
    [Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)；
  - 向已关闭的连接发数据会触发 RST。

## 在 Wireshark 里读

常用过滤器：

``` text
tcp.analysis.flags                         所有 TCP 分析标记（重传、重复 ACK、零窗口……）
tcp.analysis.retransmission                重传
tcp.analysis.fast_retransmission           快速重传
tcp.analysis.duplicate_ack                 重复 ACK
tcp.analysis.zero_window                   零窗口
tcp.analysis.lost_segment                  抓包中缺少的段（可能是抓包丢失）
tcp.flags.reset == 1                       RST
tcp.time_delta > 0.5                       与同流上一个包间隔超过 0.5 秒
tcp.stream eq 5                            跟踪第 5 条 TCP 流
```

图形化工具：**Statistics → Conversations**（找大流）、**Statistics → TCP Stream
Graphs → Time-Sequence (tcptrace)**（序号随时间曲线：陡峭=吞吐高；水平段=卡顿；台阶=重传）、**I/O
Graph**、**Expert Information**（汇总所有异常）、**Follow TCP Stream**（重组应用数据）。见
[Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)。

## 抓包位置与技巧

  - **在两端同时抓**，用时间戳对齐（两机器 NTP 同步，见
    [NTP](https://junxnone.github.io/xwiki/#/0636_Network_NTP)），才能确定丢包与延迟发生在哪一段；
  - **抓包丢失**：`tcpdump` 退出时显示 `packets dropped by
    kernel`，则文件不完整，缩小过滤、`-s` 截短、加大 `-B`；
  - 注意 **GRO/TSO** 使抓到的包可能是合并的"大包"；本机发出的包校验和显示 `incorrect` 是校验和卸载的假象；
  - 先抓**完整一次问题复现**（从握手到结束），再分析；
  - 把 pcap 与服务日志的**时间点**对齐。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [BPF
    过滤表达式](https://junxnone.github.io/xwiki/#/0660_Network_BPF_Filter)
  - [TCP
    常见故障排查](https://junxnone.github.io/xwiki/#/0580_Network_TCP_Troubleshooting)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [tcpdump Man page](https://www.tcpdump.org/manpages/tcpdump.1.html)
  - [Wireshark User's Guide - TCP
    Analysis](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTCPAnalysis.html)
  - [RFC 9293 - TCP](https://www.rfc-editor.org/rfc/rfc9293)
