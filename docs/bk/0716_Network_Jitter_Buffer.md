-----

| Title     | Network Jitter Buffer                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:14:07Z`                               |
| Updated @ | `2026-12-01T15:14:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/716) |

-----

# 抖动缓冲

网络里每个包的传输时间并不相同（排队、路径、无线重传）——这种**延迟变化**就是抖动。发送端按固定节奏发包（音频每 20 ms
一个），到达接收端的间隔却忽长忽短，乱序、成团到达。若来一个播一个，声音就会断续 /
视频卡顿。**抖动缓冲（Jitter
Buffer）**在接收端先**暂存**一小段数据，再按**均匀的节奏**取出播放，用一点延迟换取平滑。指标定义见
[带宽 延迟 丢包
抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)，媒体传输见
[RTP 与 RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)。

## 工作原理

``` mermaid
flowchart LR
    N["网络：到达时间不均匀、可能乱序<br/>t=0, 25, 38, 80, 82, 120 ms"] --> B["抖动缓冲区<br/>按 RTP 序号 / 时间戳排序，暂存"]
    B -- "按固定节拍取出<br/>每 20 ms 一帧" --> D[解码器 / 播放设备]
```

图中：到达时刻不均匀的包进入缓冲区，按序号排序、去重；播放侧按**固定的 20 ms
节拍**取出，使输出均匀。缓冲区的"深度"（暂存时长）决定能吸收多大的抖动。

每个包有**播放时刻**：

$$ t\_{\\text{play}}(i) = T\_{\\text{ts}}(i) + t\_{\\text{offset}} +
D\_{\\text{jb}} $$

其中：$T\_{\\text{ts}}(i)$ 是该包 RTP 时间戳对应的发送时刻（换算为秒）；$t\_{\\text{offset}}$
是发送端与接收端时钟的偏移（以第一个包建立）；$D\_{\\text{jb}}$ 是**抖动缓冲延迟**（目标深度）。若某包在
$t\_{\\text{play}}$ 之前**还没到**，就是**迟到包**，只能丢弃或被丢包隐藏替代。

## 深度的取舍

缓冲深度 $D\_{\\text{jb}}$ 的两难：

  - **太小**：抖动大于缓冲 → 大量**迟到丢包**，声音断续、画面卡顿（underrun / 欠载）；
  - **太大**：端到端**延迟增加**，互动感变差（语音 \> 150 ms 单向延迟明显影响对话）；overrun（溢出）时要丢包。

经验：

$$ D\_{\\text{jb}} \\approx k \\cdot \\sigma\_J \\quad\\text{或}\\quad
D\_{\\text{jb}} \\ge J\_{p99} $$

其中：$\\sigma\_J$ 是抖动的标准差；$k$ 常取 2–4；$J\_{p99}$ 是抖动分布的第 99
百分位。让缓冲覆盖绝大多数抖动，同时尽量小。

## 静态 vs 自适应抖动缓冲

| 类型                | 说明                               | 特点                                                         |
| ----------------- | -------------------------------- | ---------------------------------------------------------- |
| **静态（固定）**        | 缓冲深度固定（如 60 ms）                  | 简单、延迟恒定；网络状况变化时不是过大就是过小                                    |
| **自适应（Adaptive）** | 根据**实时测得的抖动**动态调整深度，随网络变坏增大、变好缩小 | **主流**：WebRTC 的 NetEq、WebRTC 视频的 Jitter Estimator、VoIP 软电话 |

自适应的关键问题：**何时、怎样调整而不被听出来**。

  - **音频**：用**时间伸缩（WSOLA / Accelerate / Preemptive Expand）**
    在不改变音调的前提下**加速或减慢播放**来平滑地缩小 /
    增大缓冲，**不丢数据**；仅在静音段（语音活动检测 VAD）时可以直接丢
    / 加静音；
  - **视频**：通过调整**帧的显示时刻**（略微加速 / 放慢），或在帧边界丢弃 / 重复帧；
  - **趋势**：快速增大（防止连续欠载）、缓慢减小（避免震荡）。

### 抖动估计

RFC 3550 的指数平滑估计（见 [RTP 与
RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)）：

$$ J\_i = J\_{i-1} + \\frac{|D(i-1,i)| - J\_{i-1}}{16} $$

其中：$D(i-1,i)$ 是相邻包"到达间隔 − 发送间隔"；$J$ 是平滑的平均抖动。NetEq
等实现还用**包间到达时间（IAT，inter-arrival
time）直方图**估计缓冲目标：取分布的某个分位数作为目标深度，更能应对\*\*突发（成团到达）\*\*的非高斯抖动。

## NetEq：WebRTC 的音频抖动缓冲

Google WebRTC 的 **NetEq** 把抖动缓冲、解码、丢包隐藏、时间伸缩集成在一起：

``` mermaid
flowchart LR
    P[RTP 包] --> PB["Packet Buffer<br/>排序、去重、丢弃过期"]
    PB --> DM["决策模块 DecisionLogic<br/>目标延迟 vs 当前缓冲"]
    DM -->|正常| N[Normal：正常解码输出]
    DM -->|缓冲过多| A["Accelerate：时间伸缩加速播放（缩小缓冲）"]
    DM -->|缓冲不足| E["Preemptive Expand：减慢播放（增大缓冲）"]
    DM -->|包丢失 / 迟到| X["Expand：PLC 丢包隐藏（外推）"]
    DM -->|欠载后恢复| M["Merge：把新包平滑拼接到隐藏的信号上"]
    N --> O[PCM 输出 10 ms 一帧]
    A --> O
    E --> O
    X --> O
    M --> O
```

图中：决策模块比较"目标缓冲延迟"与"当前缓冲量"，选择**正常播放 / 加速 / 减速 / 丢包隐藏 /
合并**；这些操作都在波形层面平滑地完成，听众几乎感觉不到。WebRTC
的统计里可以读取
`jitterBufferDelay`、`concealedSamples`、`insertedSamplesForDeceleration`、`removedSamplesForAcceleration`
判断缓冲行为。

## 视频抖动缓冲

视频的抖动缓冲与音频不同：

  - 以**帧**为单位：把属于同一帧（相同 RTP 时间戳）的多个包重组成完整帧，等到**所有包到齐**或超时才能送解码；
  - **帧间依赖**：丢包会让后续依赖帧无法解码，需要结合 NACK / FEC / PLI，见 [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)；
  - **帧抖动估计**：用**帧延迟**（到达时间差与时间戳差）的卡尔曼滤波，同时考虑**帧大小**（大帧 /
    关键帧需要更长传输时间，导致"正常"的延迟波动，要从抖动里扣除）；
  - **与音频同步**（口型同步）：音视频各有自己的缓冲，播放时需按 **RTCP SR 的 NTP
    映射**对齐；视频缓冲通常比音频大，所以会让音频**等视频**；
  - 参数：WebRTC 的 `playoutDelayHint`（`RTCRtpReceiver.playoutDelayHint`）和
    `jitterBufferTarget` 允许应用建议最小 / 最大缓冲，以在**延迟与流畅**之间取舍；
  - **追帧**：缓冲堆积（如从后台切回）时快速消耗或丢帧。

## 流媒体播放器的"缓冲"

HLS / DASH
播放器的缓冲是更大尺度的（数秒到数十秒），目的是应对网络**带宽波动**与下载分片的间隔，原理类似，但调节的是**下载与播放的平衡**，与
ABR 码率切换联动，见 [HLS 与
DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)。直播低延迟模式需要把缓冲压到极小，对网络稳定性要求高，见
[视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)。

## 配置与观察

``` javascript
// WebRTC 接收端：建议抖动缓冲目标（毫秒），范围 0–4000；浏览器会综合自身估计
receiver.jitterBufferTarget = 100;
receiver.playoutDelayHint = 0.1;         // 秒；Chrome 提供
// 观察
const s = await pc.getStats();
s.forEach(r => { if (r.type === "inbound-rtp" && r.kind === "audio") {
  const avgJb = r.jitterBufferDelay / r.jitterBufferEmittedCount;            // 平均抖动缓冲延迟（秒）
  console.log("平均 JB(ms)", avgJb * 1000, "抖动", r.jitter, "隐藏样本", r.concealedSamples, "总样本", r.totalSamplesReceived, "丢包", r.packetsLost);
}});
```

``` bash
# FFmpeg / ffplay：RTP / RTSP 播放缓冲
ffplay -fflags nobuffer -flags low_delay -reorder_queue_size 0 -max_delay 0 rtsp://cam/stream      # 最低延迟（不重排序，网络差时会花屏）
ffplay -reorder_queue_size 50 -max_delay 500000 rtp://@:5004                                           # 容忍乱序，增加缓冲（max_delay 单位 μs）
# GStreamer：rtpjitterbuffer 的 latency 参数（毫秒）
gst-launch-1.0 udpsrc port=5004 caps="application/x-rtp,media=audio,encoding-name=OPUS,payload=96" ! rtpjitterbuffer latency=80 ! rtpopusdepay ! opusdec ! autoaudiosink
# 测量到达抖动
tshark -r cap.pcap -q -z rtp,streams                               # Max Jitter / Mean Jitter
sudo tc qdisc add dev eth0 root netem delay 50ms 30ms distribution normal          # 注入抖动做测试
```

## 设计与调优建议

| 场景            | 建议的缓冲目标                        |
| ------------- | ------------------------------ |
| 局域网 VoIP / 对讲 | 20–60 ms                       |
| 公网语音通话        | 自适应 40–200 ms（NetEq）           |
| 视频会议          | 帧级缓冲约 50–200 ms，音视频同步          |
| Wi-Fi / 蜂窝    | 抖动大，适当增大并启用自适应，必要时 FEC         |
| 安防监控 RTSP 预览  | 100–500 ms（播放器默认常 1–3 s，需手工调小） |
| 云游戏 / 远程操控    | 尽量接近 0–30 ms，配合优质网络与低延迟编码      |

表中两列：场景、建议的缓冲目标。要点：

1.  **测量抖动分布**再设缓冲，不凭感觉；
2.  优先**自适应**；对延迟极端敏感的场景可设上限，宁可丢包；
3.  与**重传 / FEC** 联动：NACK 要求缓冲 ≥ RTT + 处理时间；
4.  **缩短包间隔**（音频 10 ms 帧）能降低延迟，但头部开销上升；
5.  对**网络源头**优化比放大缓冲更有效：QoS / DSCP、有线替代 Wi-Fi、AQM（减少排队抖动）；
6.  注意**时钟漂移**：发送端与接收端采样时钟略有差异，缓冲会缓慢增长或耗尽，需要时钟漂移补偿（时间伸缩）。

## 常见问题

1.  **声音断断续续（机器人声）**：缓冲欠载、丢包 / 迟到包太多 → 增大目标缓冲或改善网络；
2.  **延迟越来越大**：时钟漂移或缓冲只增不减 → 自适应缩小、时间伸缩追帧；
3.  **视频卡一下然后快进**：帧缓冲欠载后突发到达，播放器"追帧"；
4.  **音画不同步**：两路缓冲不一致或缺少 SR 同步；
5.  **突然的延迟尖峰**：路由切换、Wi-Fi 漫游、ARQ 重传；缓冲需要吸收，或预警；
6.  **PLC 听感差**：连续丢包超过 PLC 能力，需 FEC / 重传，见 [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [RTP 与
    RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)
  - [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)
  - [视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)

## Reference

  - [RFC 3550 - RTP（附录 A.8
    抖动估计）](https://www.rfc-editor.org/rfc/rfc3550#appendix-A.8)
  - [WebRTC NetEq
    设计](https://webrtc.googlesource.com/src/+/refs/heads/main/modules/audio_coding/neteq/)
  - [W3C - WebRTC Statistics](https://www.w3.org/TR/webrtc-stats/)
  - [GStreamer
    rtpjitterbuffer](https://gstreamer.freedesktop.org/documentation/rtpmanager/rtpjitterbuffer.html)
