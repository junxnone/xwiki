-----

| Title     | Network Video Latency                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:57Z`                               |
| Updated @ | `2026-12-01T15:13:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/713) |

-----

# 视频流延迟分析

"这路视频延迟多少？延迟都花在哪了？"是流媒体、安防监控、云游戏、远程控制、视频会议里最常被问的问题。**端到端延迟**（glass-to-glass
latency：镜头采集到屏幕显示）由十几个环节累加，要想降低，必须先**逐段测量**。协议背景见
[RTSP](https://junxnone.github.io/xwiki/#/0709_Network_RTSP)、[RTMP](https://junxnone.github.io/xwiki/#/0710_Network_RTMP)、[HLS
与
DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)、[WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)。

## 延迟的构成

``` mermaid
flowchart LR
    A["采集<br/>传感器曝光 + 读出"] --> B["编码前处理<br/>ISP、缩放、降噪"]
    B --> C["编码<br/>帧缓冲 + 编码器延迟"]
    C --> D["封装 / 打包 / 发送队列"]
    D --> E["网络传输<br/>传播 + 排队 + 重传"]
    E --> F["CDN / 服务器 / 转码 / 切片"]
    F --> G["接收 + 抖动缓冲 / 播放缓冲"]
    G --> H["解码"]
    H --> I["渲染 / 显示<br/>垂直同步 + 屏幕刷新"]
```

图中：从采集到显示共经历 9
段，每一段都会增加延迟；总延迟是它们的**和**，瓶颈通常在**编码缓冲、播放缓冲、切片**这几段，而不是网络传播本身。

$$ T\_{\\text{g2g}} = T\_{\\text{采集}} + T\_{\\text{编码}} +
T\_{\\text{打包}} + T\_{\\text{网络}} + T\_{\\text{服务端}} +
T\_{\\text{缓冲}} + T\_{\\text{解码}} + T\_{\\text{显示}} $$

其中：每一项是对应环节的延迟；$T\_{\\text{缓冲}}$ 包含接收端的抖动缓冲或播放器缓冲，往往是最大且最可调的一项。

各环节的典型量级：

| 环节              | 典型延迟                 | 影响因素                                                         |
| --------------- | -------------------- | ------------------------------------------------------------ |
| 传感器曝光 + 读出      | 5–35 ms（一帧时间的一部分到整帧） | 帧率（30 fps = 33 ms/帧；60 fps 更低）、曝光时间、快门类型                     |
| ISP / 缩放 / 降噪   | 5–30 ms              | 摄像头算法                                                        |
| **编码**          | 10–200 ms            | **B 帧**（引入重排序延迟）、**lookahead**、GOP、编码预设、码控缓冲；低延迟预设可 \< 20 ms |
| 打包与发送缓冲         | 1–50 ms              | MTU 分片、编码器输出缓冲、Nagle                                         |
| **网络**          | 1–300 ms             | 传播（光速约 5 μs/km）、排队、重传（TCP）、Wi-Fi                             |
| 服务器 / CDN       | 0–数秒                 | 转码、**切片（HLS 2–6 秒）**、回源                                      |
| **抖动缓冲 / 播放缓冲** | 20 ms–数秒             | WebRTC 20–200 ms；RTSP 播放器默认 0.5–2 s；HLS 3 片 × 切片时长           |
| 解码              | 5–50 ms              | 硬解 / 软解、帧重排序（B 帧）                                            |
| 渲染 / 显示         | 16–50 ms             | 垂直同步、屏幕刷新率（60 Hz = 16.7 ms）、显示器处理                            |

表中三列：环节、典型延迟、影响因素。

## 不同协议的典型端到端延迟

| 方案                             | 典型 g2g 延迟               | 说明                          |
| ------------------------------ | ----------------------- | --------------------------- |
| **WebRTC**（会议 / 云游戏）           | **100–500 ms**          | UDP、小抖动缓冲、拥塞控制、无分片；规模化靠 SFU |
| **RTSP / RTP over UDP**（局域网监控） | 100–500 ms（播放器缓冲调小）     | 默认播放器缓冲常使其到 1–2 s           |
| **RTSP over TCP**              | 300 ms–1 s              | 重传与队头阻塞                     |
| **SRT / RIST**                 | 0.3–2 s（可配置 latency 窗口） | 专业广播传输，抗丢包                  |
| **RTMP**（直播推流）                 | 1–5 s                   | 编码 + 服务器 + 播放缓冲             |
| **HTTP-FLV / WebSocket-FLV**   | 1–3 s                   | 无切片，播放器缓冲                   |
| **LL-HLS / LL-DASH（CMAF）**     | 2–5 s                   | 部分分片                        |
| **标准 HLS / DASH**              | **10–30 s**             | 切片时长 × 缓冲片数                 |
| **HLS + 长 GOP + 大切片**          | 30 s 以上                 | 为稳定和 CDN 缓存牺牲实时性            |

表中三列：方案、典型 g2g 延迟、说明。

## 如何测量

### 1\. 最直观：秒表 / 时间戳法（glass-to-glass）

让摄像头拍一个**高精度显示的时钟**（电脑屏幕上的毫秒计时器、或闪烁
LED），然后在**播放端同时拍到"原始时钟"和"播放画面里的时钟"**，两者之差就是
g2g 延迟：

``` bash
# 在被拍摄的屏幕上显示毫秒级时钟（浏览器 / 终端）
while true; do date +%H:%M:%S.%N | cut -c1-12; sleep 0.01; done        # 终端
# 把摄像头对准该屏幕，并让播放窗口与该屏幕并排；用手机高速摄像（240 fps）拍下两者，数帧差计算延迟
# 或用 FFmpeg 的 drawtext 叠加源时间戳，再在接收端比较：
ffmpeg -f lavfi -i testsrc=size=640x360:rate=30 -vf "drawtext=text='%{localtime\:%H\\\:%M\\\:%S}.%{eif\:mod(n\,30)*33\:d\:3}':fontsize=40:x=10:y=10:fontcolor=white" -c:v libx264 -tune zerolatency -f rtsp rtsp://localhost:8554/test
```

精度约 ±1 帧时间，**不依赖时钟同步**，是最可信的方法。

### 2\. 嵌入时间戳（需要时钟同步）

发送端把 **UTC 时间戳**写入视频（SEI 信息、RTP 扩展头
`abs-capture-time`、画面叠加），接收端读出并与本地当前时间相减。要求两端**精确时钟同步**（NTP
约毫秒、PTP 微秒，见 [NTP
时间同步](https://junxnone.github.io/xwiki/#/0636_Network_NTP)、[PTP
与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)）。

### 3\. 分段测量（定位瓶颈）

| 测量点                        | 方法                                                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| **编码延迟**                   | 编码器日志 / `ffmpeg -benchmark`、记录"帧进入 → 码流输出"的时间差                                                                                      |
| **网络延迟 / 抖动 / 丢包**         | `ping`、`mtr`、RTCP 的 RTT / 抖动 / 丢包、`ss -ti`，见 [带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure) |
| **服务端延迟**                  | 比较推流入口与出口的时间戳；CDN 日志                                                                                                                |
| **抖动缓冲 / 播放缓冲**            | 播放器统计：`chrome://webrtc-internals` 的 `jitterBufferDelay / jitterBufferEmittedCount`、hls.js 的 `liveSyncPosition`、VLC / ffplay 的缓冲参数   |
| **解码与渲染**                  | `framesDecoded`、`totalDecodeTime / framesDecoded`、`totalProcessingDelay`                                                            |
| **RTP 抓包**：包到达间隔与 RTP 时间戳差 | Wireshark RTP 流分析（Telephony → RTP → Stream Analysis）                                                                                |

表中两列：测量点、方法。

``` bash
# WebRTC 播放端关键指标（浏览器 getStats()）：
#   inbound-rtp: jitter、jitterBufferDelay/jitterBufferEmittedCount（平均抖动缓冲延迟，秒）、totalDecodeTime/framesDecoded（平均解码时间）、packetsLost、nackCount、pliCount、freezeCount
#   candidate-pair: currentRoundTripTime
# 用 Wireshark / tshark 分析 RTP 流的抖动与间隔
tshark -r cap.pcap -q -z rtp,streams
# 用 ffplay 观察缓冲与丢帧
ffplay -fflags nobuffer -flags low_delay -probesize 32 -analyzeduration 0 -framedrop rtsp://cam/stream1
# 简易 RTP 间隔：看包到达时间与 RTP timestamp 的变化
tshark -r cap.pcap -Y 'rtp.ssrc==0x1234' -T fields -e frame.time_delta_displayed -e rtp.seq -e rtp.timestamp | head -50
```

## 逐段降低延迟

### 采集与编码

  - **提高帧率**（60 fps 使每帧 16.7 ms）；
  - 编码器：**关闭 B 帧**、`-tune zerolatency`、小 lookahead、**低延迟码控**（CBR + 小 VBV
    缓冲）、**缩短 GOP** 与 \*\*帧内刷新（intra refresh）\*\*代替整 I
    帧（避免大关键帧造成的突发）、切片并行编码（slice-based，帧内多线程）；
  - **硬件编码**（NVENC、QSV、VAAPI、VideoToolbox）延迟更低；
  - 摄像头：关闭多余的降噪 / 增强，使用 MJPEG / 原始输出后在主机编码。

### 传输

  - **选择低延迟传输**：UDP / WebRTC / SRT 优先，避免 TCP 队头阻塞；
  - **丢包恢复**：延迟允许时 NACK，不允许时 FEC，见 [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)；
  - **拥塞控制**：基于延迟的算法，避免 Bufferbloat（排队延迟），见 [拥塞控制
    GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)；AQM（fq\_codel）；
  - **QoS 标记**（DSCP EF / AF41）；Wi-Fi 使用 WMM、5 GHz；
  - 缩短物理路径：就近接入、边缘节点。

### 服务端

  - **避免转码**（转封装 passthrough）；
  - 减少切片时长或使用 LL-HLS / LL-DASH / HTTP-FLV / WebRTC 分发；
  - CDN 与源站之间用长连接，减少回源。

### 播放端

  - **缩小缓冲**：抖动缓冲（见
    [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)）、播放器
    `latency` / `liveSyncDuration` / `lowLatencyMode`；
  - 追帧：缓冲堆积时\*\*加速播放（1.05–1.5x）\*\*追赶实时；
  - 硬件解码；
  - 显示：关闭垂直同步或使用可变刷新率显示器、减少 compositor 层级、游戏模式；
  - 浏览器：`requestVideoFrameCallback`、`<video>` 的
    `latencyHint`（MSE）、`playoutDelayHint`（WebRTC）。

## 延迟与画质 / 可靠性的权衡

低延迟意味着缓冲更小、对网络抖动 / 丢包更敏感：

$$ T\_{\\text{缓冲}} \\ge J\_{99} \\quad(\\text{否则出现缓冲不足 → 卡顿或丢帧}) $$

其中：$J\_{99}$ 是网络抖动的第 99 百分位。缓冲设得小于抖动峰值，就会频繁欠载（卡顿 /
跳帧）；设得大则延迟高。因此**测量抖动分布，再确定缓冲大小**，并采用自适应缓冲（延迟随网络状况动态伸缩）。其他权衡：缩短
GOP、关 B 帧都会**降低压缩效率**（同等画质需要更高码率）；FEC 增加冗余带宽。

## 场景化目标

| 场景                | 目标 g2g 延迟        | 方案                           |
| ----------------- | ---------------- | ---------------------------- |
| 云游戏 / 远程桌面 / 远程驾驶 | **\< 50–100 ms** | 专用低延迟编码 + WebRTC / QUIC，边缘节点 |
| 视频会议 / 互动连麦       | \< 300–500 ms    | WebRTC                       |
| 互动直播 / 直播带货连麦     | 0.5–2 s          | WebRTC / 低延迟 FLV             |
| 安防监控实时预览          | 0.3–1 s          | RTSP / WebRTC                |
| 大型赛事 / 体育直播       | 3–10 s           | LL-HLS / SRT                 |
| 普通直播 / 点播         | 10–30 s          | 标准 HLS / DASH（追求稳定与规模）       |

表中三列：场景、目标 g2g 延迟、方案。

## 排查流程

1.  **先量总延迟**（秒表法），确定与目标的差距；
2.  **二分定位**：把链路分为"采集编码 → 网络 / 服务端 →
    播放"，看哪一段占比最大（在推流端本地回放、在服务端旁路播放、在网络入口抓包对比时间）；
3.  **看缓冲**：延迟随时间增长（缓冲堆积 / 时钟漂移）、还是恒定；
4.  **看丢包 / 抖动 / RTT** 是否异常；
5.  **一次只改一个参数**并再测；
6.  长时间观察**延迟漂移**：编码端与播放端采样时钟不一致会导致缓冲缓慢累积 / 耗尽。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)
  - [带宽 延迟 丢包
    抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)
  - [HLS 与
    DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)

## Reference

  - [WebRTC Statistics (W3C)](https://www.w3.org/TR/webrtc-stats/)
  - [Apple - Low-Latency
    HLS](https://developer.apple.com/documentation/http-live-streaming/protocol-extension-for-low-latency-hls-preliminary-specification)
  - [FFmpeg - Low-latency
    encoding](https://trac.ffmpeg.org/wiki/Encode/H.264#LowLatency)
  - [SRT Protocol Technical
    Overview](https://haivision.github.io/srt-rfc/draft-sharabayko-srt.html)
