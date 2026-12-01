-----

| Title     | Network ReliableUDP KCP                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:37:45Z`                               |
| Updated @ | `2026-12-01T12:37:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/584) |

-----

# 可靠 UDP 与 KCP

TCP 可靠但延迟较高（队头阻塞、保守的拥塞控制、内核实现难定制）；UDP 快但不可靠。**可靠 UDP**是在 UDP
之上由应用自行实现确认、重传、排序的协议，用较多带宽换更低延迟。典型：KCP、ENet、UDT、QUIC、WebRTC
数据通道、游戏自研协议。

## 为什么要自己做可靠传输

  - **低延迟优先**：游戏、实时控制、弱网下的音视频，宁可多发包也不愿等 TCP 的退避；
  - **按需可靠**：位置同步可以丢，聊天消息必须到；TCP 一条流不能区分，自定义协议可以按消息选择（可靠 / 不可靠、有序 / 无序）；
  - **避免队头阻塞**：多个逻辑流互不阻塞；
  - **灵活的拥塞策略**：弱网丢包高时 TCP 把丢包当拥塞而大幅降速，可以自己选择更激进的策略。

## 可靠 UDP 的基本构件

``` mermaid
flowchart LR
    A[应用数据] --> B[分片与序号]
    B --> C[发送窗口与重传队列]
    C --> D[UDP 发送]
    D -.网络.-> E[UDP 接收]
    E --> F[按序号重组与去重]
    F --> G[ACK 反馈]
    G -.-> C
    F --> H[应用]
```

图中：发送端给每个包编号并保存进重传队列，接收端收到后去重、排序并回 ACK，发送端根据 ACK 或超时决定重传；这与 [TCP
可靠传输](https://junxnone.github.io/xwiki/#/0573_Network_TCP_Reliable)
的机制相同，区别在于参数和策略可自由调整。

## KCP

KCP 是一个纯算法实现的 ARQ 协议（只有几百行 C，不管网络收发），由使用者提供 UDP 发送函数和定时调用
`update`。官方文档强调：相比 TCP，**平均延迟降低 30%–40%，最大延迟降低约 3 倍，代价是多耗
10%–20% 带宽**。它做了几处关键改动：

| 改动     | TCP 的做法           | KCP 的做法                  |
| ------ | ----------------- | ------------------------ |
| RTO 退避 | 超时后 RTO 翻倍（×2）    | 可配置成 ×1.5，更快重传（"快速模式"）   |
| 选择重传   | 累计 ACK，丢一个后面全等    | ACK 带有收到的序号列表，只重传缺失的     |
| 快速重传   | 3 次重复 ACK         | 可设置为 2 次甚至 1 次，即**跳过**判定 |
| 延迟 ACK | 延迟 40ms\~200ms 合并 | 可关闭，并在 `update` 间隔内批量发送  |
| 流控     | 拥塞窗口控制            | 可关闭拥塞控制（`nc=1`），仅用滑动窗口   |

表中三列：改动项、TCP、KCP。

### 常用配置

``` c
ikcpcb *kcp = ikcp_create(conv, user);
ikcp_setoutput(kcp, udp_output);            // 提供 UDP 发送函数
ikcp_nodelay(kcp, 1, 10, 2, 1);             // 快速模式：nodelay=1, interval=10ms, 快速重传=2, 关闭拥塞控制=1
ikcp_wndsize(kcp, 128, 128);                // 发送/接收窗口
ikcp_setmtu(kcp, 1400);
// 主循环：定期 ikcp_update(kcp, now_ms)；收到 UDP 数据时 ikcp_input；读数据 ikcp_recv；写数据 ikcp_send
```

`conv`（会话号）用来区分同一端口上的不同会话。

### 取舍

  - 关闭拥塞控制会**抢占带宽**，在共享网络里对 TCP 流量不公平，也可能加剧拥塞；
  - 纯 KCP 没有加密、没有握手认证，实际使用要加一层（如 AES /
    ChaCha20、FEC），[mKCP](https://junxnone.github.io/linux/#/0158_Tools_Networks_Proxy_Transport_mKCP)
    就是 V2Ray 的 KCP 传输；
  - 不适合大文件批量传输，那种场景用 TCP / QUIC 的拥塞控制更合理。

## 其他方案对比

| 协议                 | 特点                                                                               |
| ------------------ | -------------------------------------------------------------------------------- |
| KCP                | 轻量、低延迟、可调，只有算法，无加密                                                               |
| UDT                | 为高速广域网的批量传输设计，带拥塞控制，适合大数据                                                        |
| ENet               | 游戏常用：可靠/不可靠通道、多通道                                                                |
| QUIC               | 标准化，含 TLS、多流、拥塞控制，见 [QUIC](https://junxnone.github.io/xwiki/#/0582_Network_QUIC) |
| WebRTC DataChannel | 浏览器内，基于 SCTP over DTLS，可选可靠 / 不可靠                                                |
| FEC（前向纠错）          | 不是协议，常与 UDP 搭配：发送冗余校验包，丢少量包时不重传直接恢复                                              |

表中两列：协议、特点。FEC 的代价是固定的带宽冗余，收益是**不增加 RTT 就能恢复丢包**，适合实时音视频。

## 如何选择

1.  要可靠、有序、通用，且没有极低延迟要求：**TCP**；
2.  要低延迟、多流、连接迁移，并且能接受 UDP 的部署限制：**QUIC**；
3.  游戏 / 实时控制，自研可调：**KCP / ENet**；
4.  实时音视频：**RTP + FEC / NACK**，见实时章节。

## 测试方法

``` bash
# 用 netem 模拟弱网，对比 TCP 与 KCP 的延迟
sudo tc qdisc add dev eth0 root netem delay 80ms 20ms loss 5%
# 用 iperf3 -u 测 UDP 丢包与抖动
iperf3 -c <server> -u -b 10M
sudo tc qdisc del dev eth0 root
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[SCTP](https://junxnone.github.io/xwiki/#/0583_Network_SCTP)
  - 下一篇：[组播与
    IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)

## Reference

  - [skywind3000/kcp - GitHub](https://github.com/skywind3000/kcp)
  - [RFC 8085 - UDP Usage
    Guidelines](https://www.rfc-editor.org/rfc/rfc8085)
  - [ENet](http://enet.bespin.org/)
