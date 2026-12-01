-----

| Title     | Network RTP RTCP                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:39Z`                               |
| Updated @ | `2026-12-01T15:13:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/708) |

-----

# RTP 与 RTCP

TCP
为**可靠**牺牲了延迟，对**实时音视频**并不合适：晚到的数据已经没有意义，宁可丢弃也不要等待重传。**RTP**（Real-time
Transport Protocol，RFC 3550）运行在 **UDP** 之上，专门承载实时媒体；**RTCP**
是它的**控制伙伴**，反馈传输质量。VoIP、视频会议、IPTV、监控（RTSP）、WebRTC
都以此为基础。UDP 基础见 [UDP
协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)。

## RTP 做什么

RTP **不保证**可靠或有序，它在 UDP 之上增加了实时媒体需要的元数据：

  - **序号**：检测丢包与乱序；
  - **时间戳**：按媒体时钟标记采样时刻，接收端据此**还原播放节奏**、同步音视频、计算抖动；
  - **负载类型**：标识编码格式（Opus、H.264、VP8、AV1……）；
  - **SSRC**：同步源标识，区分同一会话中的不同发送者 / 流。

## RTP 报文头

``` text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-----+-+-+-------+-+-------------+-------------------------------+
|V=2 |P|X|  CC   |M|     PT      |       序号 Sequence (16)      |
+-----+-+-+-------+-+-------------+-------------------------------+
|                         时间戳 Timestamp (32)                   |
+-----------------------------------------------------------------+
|                         SSRC (32)                               |
+-----------------------------------------------------------------+
|                         CSRC 列表（0–15 个，可选）              |
+-----------------------------------------------------------------+
|                  扩展头（可选） | 负载（编码后的媒体）          |
+-----------------------------------------------------------------+
```

| 字段          | 含义                                                  |
| ----------- | --------------------------------------------------- |
| V（2 位）      | 版本，固定为 2                                            |
| P           | 填充标志                                                |
| X           | 是否有扩展头（如音量、视频方向、传输序号 transport-cc）                  |
| CC          | CSRC 个数（混音时的贡献源数量）                                  |
| **M**       | 标记位：视频表示一帧的**最后一个包**；音频表示一段静音后的第一个包                 |
| **PT**（7 位） | 负载类型（0 = PCMU、8 = PCMA、96–127 动态，由 SDP 约定）          |
| **序号**      | 每发一个包加 1，用于丢包检测与重排                                  |
| **时间戳**     | 采样时刻，单位是**媒体时钟**（音频常 8k / 48k Hz，视频 90 kHz）         |
| **SSRC**    | 随机的流标识                                              |
| 负载          | 一个或部分编码帧（视频大帧会被**分片**到多个 RTP 包，每包 ≤ MTU，常约 1200 字节） |

表中两列：字段、含义。

时间戳与墙钟的关系：

$$ t = \\frac{\\text{timestamp}}{\\text{clock rate}}\\ \\text{(秒)} $$

其中：timestamp 是 RTP 头里的 32 位值；clock rate 是该负载类型的时钟频率（视频 90000 Hz；Opus
48000 Hz）。例：30 fps 视频每帧时间戳增加 $90000/30=3000$。**同一帧的多个 RTP
包时间戳相同**，帧之间的间隔决定播放节奏；序号则逐包递增。

## RTCP：质量反馈与同步

RTCP 与 RTP 配套（通常使用相邻端口，RTP 偶数 / RTCP 奇数，或用 **rtcp-mux**
复用同一端口），以较低的频率（占会话带宽约 5%）定期发送控制包：

| 类型  | 名称                      | 作用                                                           |
| --- | ----------------------- | ------------------------------------------------------------ |
| 200 | **SR**（Sender Report）   | 发送者报告：已发包 / 字节数、**NTP 墙钟时间 ↔ RTP 时间戳**映射（用于**音视频同步**）        |
| 201 | **RR**（Receiver Report） | 接收者报告：**丢包率、累计丢包数、抖动、最近 SR 的时间（用于计算 RTT）**                   |
| 202 | SDES                    | 源描述：CNAME（跨流绑定同一个参与者）                                        |
| 203 | BYE                     | 离开会话                                                         |
| 205 | RTPFB（传输层反馈）            | **NACK**（请求重传某些序号）、**transport-wide CC**（拥塞控制反馈）、TMMBR（请求限速） |
| 206 | PSFB（负载特定反馈）            | **PLI / FIR**（请求关键帧）、**REMB**（接收端估计的带宽）、SLI                  |
| 207 | XR                      | 扩展报告：更详细的丢包 / 延迟 / VoIP 质量指标（MOS）                            |

表中三列：类型、名称、作用。

### 抖动（interarrival jitter）

接收端用 RTP 时间戳与到达时间的差计算相邻包的传输时间变化，再做指数平滑：

$$ J\_i = J\_{i-1} + \\frac{|D(i-1,i)| - J\_{i-1}}{16}, \\qquad D(i-1,i)
= (R\_i - R\_{i-1}) - (S\_i - S\_{i-1}) $$

其中：$R$ 是包到达时刻，$S$ 是包的 RTP 时间戳换算成的发送时刻；$D$ 是相邻两个包"到达间隔与发送间隔之差"；$J$
是平滑后的抖动估计（除以 16 是平滑系数）。抖动大小决定接收端抖动缓冲应当设多大，见
[抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)。

### RTT 与丢包

发送者在 SR 里放入时间；接收者在 RR 里回写"最后收到的 SR 时间 LSR"与"延迟 DLSR"；发送者收到 RR 后：

$$ \\text{RTT} = A - \\text{LSR} - \\text{DLSR} $$

其中：$A$ 是收到该 RR 的当前时刻；LSR 是接收者最近一次收到 SR 的时间戳；DLSR 是接收者收到 SR 到发出 RR
之间的延迟。丢包率则由 RR 的 `fraction lost`（过去一个间隔内丢包比例，8 位定点数）给出。

## 一路 RTP 会话的流程

``` mermaid
sequenceDiagram
    participant S as 发送端
    participant R as 接收端
    S->>R: RTP（PT=111 Opus，seq=1，ts=0，SSRC=A）
    S->>R: RTP（seq=2，ts=960）
    S->>R: RTP（seq=3，ts=1920）…
    S->>R: RTCP SR（NTP 时间 + RTP 时间戳 + 发送统计）
    R->>S: RTCP RR（丢包 2%，抖动 8 ms，LSR/DLSR）
    R->>S: RTCP NACK（请求重传 seq=57）
    S->>R: RTP 重传（seq=57，可选 RTX 流）
    R->>S: RTCP PLI（请求关键帧）
    S->>R: 关键帧（I 帧）
```

图中：发送端持续发送带序号与时间戳的 RTP 包；定期发 SR；接收端回 RR 报告丢包与抖动，必要时发 NACK 请求重传、PLI
请求关键帧。这些反馈让发送端能**调整码率、启用 FEC / 重传**，见 [丢包恢复 FEC
NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)、[拥塞控制
GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)。

## 视频分包与关键帧

  - 一个视频帧可能有几十 KB，必须**拆成多个 RTP 包**（`RTP payload format`，如 H.264 的 FU-A
    分片、NAL 单元、STAP-A 聚合）；同一帧的包共享时间戳，**最后一包 M=1**；
  - 编码帧类型：**I 帧**（关键帧，可独立解码，大）、**P / B 帧**（依赖前帧，小）。**丢了一个 I
    帧或其引用帧，后续帧无法解码，画面花屏 / 卡住，直到下一个关键帧**，所以要用
    PLI / FIR 请求关键帧，或周期性发送；
  - 现代做法：**SVC（可伸缩视频编码）/ Simulcast**，一路流同时包含多层或同时发送多个分辨率，SFU 按接收端带宽选择。

## 安全：SRTP 与 DTLS-SRTP

明文 RTP 可被窃听与篡改，应使用 **SRTP**（RFC 3711，加密 + 认证 + 重放保护，AES-CTR /
AES-GCM）。密钥来源：

  - **SDES**（SDP 里明文携带，需要信令通道安全，逐渐淘汰）；
  - **DTLS-SRTP**（RFC 5764）：在媒体通道上做 DTLS 握手协商密钥，**WebRTC 强制使用**，见
    [WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)；
  - **ZRTP**、**MIKEY**。

## 在 Linux 上观察

``` bash
sudo tcpdump -ni any 'udp portrange 10000-20000' -w rtp.pcap             # 抓媒体端口
# Wireshark：Telephony → RTP → RTP Streams，选中一路 → Analyze，看丢包、抖动、序号错误；
# 若是 UDP 但未识别为 RTP：Analyze → Decode As → RTP
tshark -r rtp.pcap -q -z rtp,streams                                       # 每路流：丢包、最大抖动、平均抖动
tshark -r rtp.pcap -Y rtcp -T fields -e rtcp.ssrc.identifier -e rtcp.ssrc.fraction -e rtcp.ssrc.jitter
ffmpeg -re -i input.mp4 -c:v libx264 -f rtp rtp://127.0.0.1:5004          # 发送 RTP 流（生成 SDP 供接收方使用）
ffplay -protocol_whitelist file,udp,rtp -i stream.sdp                      # 接收播放
gst-launch-1.0 audiotestsrc ! opusenc ! rtpopuspay ! udpsink host=127.0.0.1 port=5004    # GStreamer
```

``` text
# SDP 片段：描述媒体、端口、负载类型与编码
m=audio 5004 RTP/AVP 111
a=rtpmap:111 opus/48000/2
m=video 5006 RTP/AVP 96
a=rtpmap:96 H264/90000
a=fmtp:96 packetization-mode=1;profile-level-id=42e01f
```

## 常见问题

1.  **有流量但无画面 / 声音**：负载类型或 SDP 不匹配、防火墙只放行一个方向、**NAT 导致 RTP 源端口与 SDP
    中声明的不同**（需要 symmetric RTP、媒体网关或 ICE，见 [NAT 穿透 STUN TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)）；
2.  **单通**（一方能听到另一方听不到）：NAT / 防火墙、SDP 中的 IP 是内网地址；
3.  **音质断续**：丢包 / 抖动；检查 RR 的丢包与抖动，使用 PLC（丢包隐藏）与 FEC；
4.  **音视频不同步**：缺少 SR 的 NTP 映射、各自独立的抖动缓冲；
5.  **画面花屏**：丢了关键帧，请求 PLI；
6.  **序号回绕 / SSRC 冲突**；
7.  **带宽估算失效**：缺少 transport-cc 扩展头或 REMB。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [RTSP](https://junxnone.github.io/xwiki/#/0709_Network_RTSP)
  - [WebRTC
    信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)
  - [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)

## Reference

  - [RFC 3550 - RTP: A Transport Protocol for Real-Time
    Applications](https://www.rfc-editor.org/rfc/rfc3550)
  - [RFC 3711 - SRTP](https://www.rfc-editor.org/rfc/rfc3711)
  - [RFC 4585 - RTP/AVPF（NACK / PLI
    反馈）](https://www.rfc-editor.org/rfc/rfc4585)
  - [RFC 6184 - RTP Payload Format for
    H.264](https://www.rfc-editor.org/rfc/rfc6184)
