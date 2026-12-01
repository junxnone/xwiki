-----

| Title     | Network FEC NACK                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:14:00Z`                               |
| Updated @ | `2026-12-01T15:14:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/714) |

-----

# 丢包恢复 FEC NACK

实时音视频跑在 UDP 上，网络丢包不可避免。TCP
的做法是"一直重传直到成功"，这在实时场景会带来不可接受的延迟。实时系统用一组**丢包恢复**手段：**重传（NACK
/ ARQ）**、**前向纠错（FEC）**、**丢包隐藏（PLC）**、**关键帧请求（PLI /
FIR）**，并按延迟预算与丢包情况**组合**使用。传输背景见 [RTP 与
RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)。

## 基本取舍

两条路：**事后补救**（等到发现丢包再请求重传，需要至少一个
RTT）与**事前冗余**（多发一些校验数据，丢了直接算出来，不需要等待但永远要付带宽）。

| 方案                   | 恢复延迟               | 带宽开销                     | 适合                      |
| -------------------- | ------------------ | ------------------------ | ----------------------- |
| **NACK 重传（ARQ）**     | **≥ 1 个 RTT**      | 只在丢包时花费（≈ 丢包率）           | RTT 小（\< 100 ms）、丢包低的场景 |
| **FEC（前向纠错）**        | **几乎为 0**（等同一组包到齐） | **固定冗余**（如 20–50%），无论丢不丢 | RTT 大或延迟预算极小；丢包突发 / 持续  |
| **PLC（丢包隐藏）**        | 0                  | 0                        | 音频：用算法"猜出"丢失片段，掩盖听感     |
| **关键帧请求（PLI / FIR）** | ≥ 1 RTT + 编码时间     | 一个大的 I 帧                 | 视频无法恢复，重新同步解码           |
| **降码率 / 降分辨率**       | 取决于反馈              | 降低                       | 拥塞导致的丢包的根本解决            |

表中四列：方案、恢复延迟、带宽开销、适合。

## NACK：选择性重传

接收端通过**序号**发现缺口（收到 seq=10、12，缺 11），发送 **RTCP NACK**（RFC 4585 的 Generic
NACK，一个包可以用位图列出多个缺失序号）请求重传。发送端缓存最近发送的包（几百毫秒）以便重传。

``` mermaid
sequenceDiagram
    participant S as 发送端
    participant R as 接收端
    S->>R: RTP seq=10
    S-xR: RTP seq=11（丢失）
    S->>R: RTP seq=12
    Note over R: 发现缺口 11；抖动缓冲中等待一小段时间（避免把乱序当作丢包）
    R->>S: RTCP NACK（seq=11）
    S->>R: RTP 重传 seq=11（可经独立 RTX 流，带原始序号）
    Note over R: 11 在播放期限之前到达 → 补上；超过期限 → 放弃，PLC / 请求关键帧
```

图中：接收端发现缺口后请求重传；只有重传包能在**该帧播放时刻之前**到达才有意义，所以 NACK 的可行性取决于 **RTT
与抖动缓冲深度**：

$$ \\text{可恢复} \\iff \\text{RTT} + T\_{\\text{处理}} \< T\_{\\text{缓冲}} $$

其中：RTT 是往返时延；$T\_{\\text{处理}}$ 是发现缺口 + 重传的处理时间；$T\_{\\text{缓冲}}$
是接收端愿意等待的抖动缓冲深度（见
[抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)）。RTT
50 ms 时，缓冲 ≥ 100–150 ms 才能放心靠 NACK；RTT 300 ms 的跨洋链路，NACK 往往来不及，需要 FEC。

要点：

  - **RTX**（RFC 4588）：重传包用独立的 SSRC / 负载类型发送，避免与原始序号混淆，使丢包统计准确；
  - NACK 不能无限制：设置**最多重传次数、最大重传带宽占比**，防止拥塞时重传加剧拥塞（重传风暴）；
  - 对延迟敏感的**音频**常不重传（或只在 RTT 很小时），视频更依赖 NACK；
  - **PLI / FIR**：当丢包无法恢复（重传超时或参考帧已丢），请求关键帧——但 I 帧很大，容易引发新的拥塞，要限频。

## FEC：前向纠错

**思想**：发送 $k$ 个数据包同时发送 $n-k$ 个**校验包**，接收端收到任意足够多的包就能恢复全部原始数据。

$$ \\text{冗余率} = \\frac{n-k}{k},\\qquad \\text{码率} = \\frac{k}{n} $$

其中：$k$ 是一组中的数据包数；$n$ 是总发送包数（数据 + 校验）；冗余率是额外开销。例：$k=10,\\ n=12$ → 冗余
20%，**最多可恢复 2 个丢包**（理想 MDS 码，如 Reed-Solomon）。

### 常见 FEC 方案

| 方案                                   | 原理                             | 特点                                           |
| ------------------------------------ | ------------------------------ | -------------------------------------------- |
| **简单异或（XOR）**                        | 把几个包异或成一个校验包，丢一个可恢复            | 简单、低开销，只能恢复一个；**ULPFEC / FlexFEC（RFC 8627）** |
| **Reed-Solomon（RS）**                 | 最优纠删码，$n-k$ 个校验可恢复任意 $n-k$ 个丢失 | 恢复能力强，计算较重；有线 / 广播、存储                        |
| **Raptor / RaptorQ（RFC 6330）、LDPC**  | 喷泉码 / 稀疏码，随机冗余，接近最优            | 大块数据 / 组播（DVB-H、3GPP MBMS）                   |
| **Opus 带内 FEC（LBRR）**                | 在下一个音频包里附带上一帧的**低码率副本**        | 无额外包，只对 1 帧丢包有效；SDP 里 `useinbandfec=1`       |
| **RED**（Redundant Encoding，RFC 2198） | 当前包里带上前几个包的数据                  | 音频常用（Opus RED），简单                            |
| **应用层 / 交织 FEC**                     | 把校验分布到不同包，抗**突发丢包**            | 交织深度增加延迟                                     |
| **WebRTC FlexFEC / ULPFEC**          | 对 RTP 包做 2D（行 + 列）异或           | 默认 VP8 + ULPFEC 在部分实现里                       |

表中三列：方案、原理、特点。

### FEC 的局限

  - **固定带宽成本**：丢包少时浪费，丢包多时可能不够；需要**自适应 FEC**：根据 RTCP 反馈的丢包率动态调整冗余比例；
  - **突发丢包**：连续丢失多个包超过校验能力就无法恢复；用**交织**把相邻包分到不同 FEC 组，但会增加延迟（需等整组到达）；
  - **延迟与组大小**：$k$ 越大效率越高（冗余比例相同时可恢复更多），但要等 $k$ 个包都到才能解码，**增加 $k\\times$
    包间隔的延迟**——实时视频常用小分组（按帧）；
  - **拥塞丢包不应靠 FEC 解决**：多发冗余只会加重拥塞（拥塞丢包是**相关的**）；FEC 适合**随机 /
    链路误码丢包**（如无线、跨洋），拥塞靠降码率。

## PLC 与音频

音频丢包的隐藏：

  - **Opus PLC / DTX / FEC**：解码器根据前面的信号**外推**出丢失的帧（重复 / 渐弱 / 基音外推），丢 1–2
    帧（20–40 ms）基本听不出；
  - **波形相似叠加（WSOLA）**、神经网络 PLC（PLCNet、Lyra）在高丢包下更自然；
  - 抖动缓冲决定"等多久才算丢"（见
    [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)）。

## 视频的特殊性：参考帧依赖

视频帧之间有依赖（P 帧引用前帧）：**一个包丢失可能让后续多帧都无法正确解码**（错误传播），所以视频丢包恢复要考虑：

  - **FEC + NACK 联合**：先用 FEC 尝试恢复，不行再 NACK；
  - **分层 / 可伸缩编码（SVC / 时间层）**：丢弃高层不影响基础层，只对**基础层**加强保护（**UEP，不等差错保护**）；
  - **参考帧选择**：确认参考帧已收到后再引用（RPS），避免引用丢失帧；**LTR（长期参考帧）** 作为恢复锚点；
  - **帧内刷新（intra refresh）**：逐块刷新代替整帧 I 帧，平滑码率与恢复；
  - **错误隐藏**：解码端用相邻帧 / 运动向量掩盖丢失块；
  - **关键帧**：最终手段（PLI / FIR），限频防风暴。

## 动手：观察与测试

``` bash
# 注入丢包、延迟，观察 NACK / FEC 行为
sudo tc qdisc add dev eth0 root netem loss 5% delay 40ms 10ms
# Gilbert-Elliott 模型模拟突发丢包
sudo tc qdisc change dev eth0 root netem loss gemodel 1% 10% 70% 0.1%
sudo tc qdisc del dev eth0 root
# WebRTC：chrome://webrtc-internals 查看 nackCount、pliCount、firCount、fecPacketsReceived、fecPacketsDiscarded、packetsLost、framesDropped、freezeCount
# 抓 RTCP NACK：
sudo tcpdump -ni any 'udp' -w cap.pcap && tshark -r cap.pcap -Y 'rtcp.rtpfb.fmt == 1' -T fields -e rtcp.rtpfb.nack.pid
# FFmpeg + FEC（示例：RTP 带 FEC 输出，ULPFEC / FlexFEC 取决于构建）
ffmpeg -re -i in.mp4 -c copy -f rtp_mpegts -fec prompeg=l=5:d=20 rtp://127.0.0.1:5004
# SRT：内置 ARQ + 可选包过滤 FEC（latency 参数 = 重传窗口）
ffmpeg -re -i in.mp4 -c copy -f mpegts 'srt://host:9000?latency=200&packetfilter=fec,cols:10,rows:5,layout:even'
```

## 选择策略（经验）

| 条件                               | 建议                                                                                   |
| -------------------------------- | ------------------------------------------------------------------------------------ |
| **RTT \< 100 ms，丢包低**            | NACK 为主，音频加 Opus 带内 FEC                                                              |
| **RTT 大（\> 150 ms）或延迟预算 \< RTT** | **FEC 为主**（按丢包率自适应），NACK 辅助                                                          |
| **无线 / 弱网，随机丢包**                 | NACK + FEC，**自适应码率**                                                                 |
| **拥塞丢包（队列溢出）**                   | **降码率**，而不是加冗余；拥塞控制见 [拥塞控制 GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC) |
| **组播 / 单向广播（无反馈信道）**             | **FEC**（RaptorQ / RS）为主                                                              |
| **视频，参考帧依赖强**                    | 保护关键层、PLI 限频、SVC                                                                     |
| **音频会议**                         | Opus FEC + PLC + 适度 NACK                                                             |
| **预算：总冗余**                       | 重传 + FEC 的总带宽开销通常限制在 **20–50%** 以内                                                   |

表中两列：条件、建议。**业界常见做法**：WebRTC 自适应（视频 NACK + 可选 FlexFEC / RED，音频 Opus FEC
/ RED，卡顿则 PLI）；视频会议服务端 SFU 做**逐下行链路**的丢包恢复；QUIC 也采用 ACK-based 重传与可选
FEC（早期 gQUIC）；5G / 卫星用 **HARQ + 应用层 FEC** 组合。

## 常见问题

1.  **NACK 越多越卡**：重传风暴加剧拥塞，需限制重传比例、对拥塞响应降码率；
2.  **FEC 开了没效果**：丢包是突发 / 超过校验能力，或接收端没有实现解码；
3.  **画面持续花屏直到下一个关键帧**：参考帧丢失、PLI 没发出 / 被限频；缩短关键帧间隔或用 intra refresh；
4.  **音频卡顿但视频正常**：音频包小而频繁，抖动缓冲过小；
5.  **延迟随丢包升高**：NACK 等待重传（缓冲被拉大），在预算内放弃；
6.  **跨洋链路质量差**：RTT 过大，使用 FEC、就近 SFU / 边缘接入、选择更好的路径。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [RTP 与
    RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)
  - [拥塞控制 GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)
  - [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)

## Reference

  - [RFC 4585 - Extended RTP Profile for RTCP-Based Feedback
    (RTP/AVPF)](https://www.rfc-editor.org/rfc/rfc4585)
  - [RFC 4588 - RTP Retransmission Payload
    Format](https://www.rfc-editor.org/rfc/rfc4588)
  - [RFC 8627 - RTP Payload Format for Flexible Forward Error Correction
    (FEC)](https://www.rfc-editor.org/rfc/rfc8627)
  - [RFC 6330 - RaptorQ Forward Error Correction
    Scheme](https://www.rfc-editor.org/rfc/rfc6330)
  - [Opus Codec - In-band FEC](https://opus-codec.org/docs/)
