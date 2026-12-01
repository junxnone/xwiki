-----

| Title     | Network GCC                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:14:04Z`                               |
| Updated @ | `2026-12-01T15:14:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/715) |

-----

# 拥塞控制 GCC

[TCP
拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
靠**丢包**感知拥塞：先把队列填满再降速，必然带来较高延迟与锯齿状的速率——这对实时音视频不可接受。**GCC**（Google
Congestion Control，WebRTC 的默认拥塞控制，IETF 草案
draft-ietf-rmcat-gcc）改为**基于延迟**：在队列**刚开始堆积**、尚未丢包时就**提前降速**，同时保持较高的利用率，让延迟保持很低。其他
RTP 拥塞控制见 RMCAT 工作组（NADA、SCReAM）。

## 为什么实时媒体要专用的拥塞控制

  - **UDP 没有内置拥塞控制**：媒体发送端自己必须探测可用带宽并限速，否则会压垮链路、也对其他流量不公平；
  - **TCP 式（丢包驱动）不合适**：
      - 填满瓶颈队列（Bufferbloat）→ 排队延迟数百毫秒；
      - 速率锯齿大，编码码率难以平稳；
      - 无线随机丢包会被误判为拥塞，过度降速；
  - **媒体源的特殊性**：码率可调（编码器可以降码率 / 帧率 / 分辨率），但有范围、响应有延迟，且**需要平滑**而不是抖动；
  - **目标**：**低延迟 + 高利用率 + 与 TCP 公平共存 + 对丢包鲁棒**。

## GCC 的结构

GCC 由两部分估计取**较小值**：

``` mermaid
flowchart LR
    A[接收端：记录每个包的到达时间<br/>(transport-wide CC 反馈)] --> B["基于延迟的控制器 Ar<br/>到达时间梯度 → 过载检测 → 速率调整"]
    S[发送端：丢包统计 RTCP RR] --> C["基于丢包的控制器 As<br/>丢包率 → 速率调整"]
    B --> M["目标码率 A = min(As, Ar)"]
    C --> M
    M --> E[编码器码率 + Pacer 发送速率 + FEC / 重传预算]
```

图中：基于延迟的控制器根据"包到达的时间变化"判断队列是否在堆积；基于丢包的控制器作为保险；两者取最小得到目标码率，再分配给编码器、发送节奏器（Pacer）和冗余
/ 重传。

### 1\. 基于延迟的估计（核心）

发送端给每个包打上**传输序号（transport-wide sequence number，RTP
头扩展）**和发送时间；接收端把**每个包的到达时间**通过
**RTCP Transport-wide CC feedback** 周期性（约 50–100
ms）反馈给发送端；发送端比较"包组的发送间隔"与"到达间隔"：

$$ d(i) = (t\_i - t\_{i-1}) - (T\_i - T\_{i-1}) $$

其中：$T$ 是包组的发送时间，$t$ 是到达时间；$d(i)$
是**单向排队延迟梯度**（延迟变化）：队列堆积时，后到的包越来越晚，$d\>0$；队列排空时
$d\<0$；稳定时 $d\\approx0$。

对 $d$ 做**滤波**（早期用卡尔曼滤波，新版用**趋势线估计器 / 线性回归**得到斜率 $m$），与**自适应阈值**
$\\gamma$ 比较，判决当前网络状态：

| 状态               | 判决条件                            | 含义                       |
| ---------------- | ------------------------------- | ------------------------ |
| **Overuse（过载）**  | $m \> \\gamma$（持续一小段时间）         | 队列在增长 → **降低速率**         |
| **Normal（正常）**   | $\\lvert m\\rvert \\le \\gamma$ | 稳定                       |
| **Underuse（欠载）** | $m \< -\\gamma$                 | 队列在排空 → **保持**当前速率，让队列排干 |

表中三列：状态、判决条件、含义。阈值 $\\gamma$ **自适应**（跟随噪声大小，避免与基于丢包的 TCP 竞争时被饿死）。

**速率控制状态机**（AIMD 风格）：

  - **Increase**：Normal 时**乘性（远低于已知容量时）或加性（接近容量时）增长**，约每秒 +8%（远离已知上限）或按
    1 个包的增量（接近上限）；
  - **Hold**：Underuse 时保持；
  - **Decrease**：Overuse 时降到**接收到的吞吐 ×
    β（β≈0.85）**，即用**实测接收速率**而不是当前发送速率做基准，使速率迅速回落到真实容量以下，把队列排空。

$$ A\_r \\leftarrow \\beta \\cdot R\_{\\text{recv}} \\quad
(\\text{Overuse},\\ \\beta\\approx 0.85) $$

其中：$R\_{\\text{recv}}$ 是最近窗口内接收端实测的吞吐；$\\beta$
是降速系数；这样降速不是盲目减半，而是直接对准"链路实际能送出多少"。

### 2\. 基于丢包的估计

发送端根据 RTCP RR 的丢包率 $p$：

$$ A\_s = \\begin{cases} A\_s \\times (1 - 0.5,p) & p \> 10%\\
(\\text{严重丢包，降速}) \\ A\_s & 2% \\le p \\le 10%\\ (\\text{保持}) \\
1.05,A\_s & p \< 2%\\ (\\text{缓慢增长}) \\end{cases} $$

其中：$p$ 是反馈周期内的丢包率；阈值 2% 与 10%
是经验值——低丢包允许继续探测带宽，中等丢包保持，高丢包明显降速。它作为**保险**，在延迟控制器失效（如缓冲浅的链路上只丢包不增延迟）时仍能保护网络。

### 3\. 发送节奏器（Pacer）与探测

  - **Pacer**：媒体帧（尤其关键帧）很大，若一次性突发发出会造成队列堆积。Pacer 按目标码率**均匀地分散**发送包（如每 5
    ms 发一批，略高于目标码率 ×2.5 的突发容忍），再叠加重传与 FEC；
  - **带宽探测（Probing）**：启动阶段与长时间稳定后，发送**短时探测包簇**（Probe
    cluster，高于当前速率的突发）以快速发现新增的可用带宽，避免只靠线性增长缓慢爬升；
  - **冷启动**：初始码率约 300 kbit/s，加速探测；**ALR（Application-Limited
    Region）**：编码器产出码率低于估计时，不增加估计（防止虚高）。

## 传输流程与反馈

``` mermaid
sequenceDiagram
    participant S as 发送端
    participant R as 接收端
    S->>R: RTP（带 transport-wide 序号，发送时间记录）
    S->>R: RTP ...
    R->>S: RTCP Transport-CC 反馈（每包到达时间的紧凑编码，约 50 ms 一次）
    Note over S: 计算排队延迟梯度 → 过载检测 → 目标码率 A
    S->>S: 通知编码器调整码率、调节 Pacer、分配 FEC / 重传预算
    R->>S: RTCP RR（丢包率、抖动）
```

图中：发送端为每个包记录发送时间；接收端用 Transport-CC 反馈把到达时间交回；发送端计算出目标码率并作用于编码器与
Pacer。早期的 **REMB**（接收端估计后直接把码率上限告诉发送端）已被 **发送端估计（Transport-CC）**
取代，因为发送端能综合更多信息（丢包、探测、ALR）。

## 与编码器的联动

目标码率改变后，编码器通过以下方式适配（**降级顺序**因场景而异）：

  - **会议 / 摄像头**：优先**保持帧率**，降低分辨率 / 量化参数（QP）；
  - **屏幕共享**：优先**保持分辨率清晰**，降低帧率（`degradationPreference:
    maintain-resolution`）；
  - **音频优先**：必要时先降视频，保音频质量（Opus 6–510 kbit/s 可调，也可降到 DTX）；
  - **Simulcast / SVC**：SFU 为各接收端选择合适层，上行用 GCC 估计的码率决定发送哪些层；
  - `RTCRtpSender.setParameters({ encodings: [{ maxBitrate }]
    })`、`contentHint`（`motion` / `detail`）、`degradationPreference`。

## GCC 与其他算法的对比

| 算法                                                                                    | 信号                   | 特点                            |
| ------------------------------------------------------------------------------------- | -------------------- | ----------------------------- |
| **GCC**（WebRTC 默认）                                                                    | **延迟梯度 + 丢包**，发送端估计  | 低延迟、与 TCP 共存性较好；基于趋势，对抖动敏感需调参 |
| **NADA**（RFC 8698）                                                                    | 排队延迟、丢包、ECN          | 接收端 / 发送端协作；RMCAT 候选          |
| **SCReAM**（RFC 8298）                                                                  | 排队延迟 + 窗口（类似 LEDBAT） | 面向视频与蜂窝网络，窗口式控制               |
| **TFRC**（RFC 5348）                                                                    | 丢包事件率，TCP 吞吐公式       | 平滑但丢包驱动，延迟较高                  |
| **BBR**（见 [TCP 拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)） | 带宽 + 最小 RTT 建模       | 面向 TCP / QUIC；也有实时版本研究        |
| **LEDBAT**（RFC 6817）                                                                  | 排队延迟，**让路于**其他流量     | 后台传输（BitTorrent uTP）          |

表中三列：算法、信号、特点。

## 观察与调优

``` javascript
// 浏览器：观察 GCC 的输出与受限原因
const stats = await pc.getStats();
stats.forEach(r => {
  if (r.type === "candidate-pair" && r.nominated) console.log("可用出码率估计", r.availableOutgoingBitrate, "RTT", r.currentRoundTripTime);
  if (r.type === "outbound-rtp" && r.kind === "video") console.log("目标码率", r.targetBitrate, "实际发送", r.bytesSent, "受限原因", r.qualityLimitationReason);   // none / cpu / bandwidth / other
});
```

``` text
chrome://webrtc-internals            查看 availableOutgoingBitrate、targetBitrate、qualityLimitationReason 随时间曲线
```

``` bash
# 在链路上设置带宽瓶颈与队列，观察 GCC 如何逼近容量并控制延迟
sudo tc qdisc add dev eth0 root handle 1: tbf rate 2mbit burst 32kbit latency 200ms     # 2 Mbit/s 瓶颈
sudo tc qdisc add dev eth0 parent 1:1 netem delay 40ms 10ms loss 0.5%
# 突然降带宽 / 升带宽，观察恢复时间
sudo tc qdisc change dev eth0 root tbf rate 500kbit burst 16kbit latency 200ms
```

调优与实践要点：

  - **启用 transport-cc**：SDP 中的 `a=rtcp-fb:96 transport-cc` 与 RTP 扩展
    `transport-wide-cc-extensions`（缺失会退回 REMB，反应较慢）；
  - **瓶颈队列过大**时 GCC 的延迟检测起作用较晚；配合 AQM（fq\_codel）更好，见
    [缓冲区与窗口大小](https://junxnone.github.io/xwiki/#/0672_Network_Buffers)；
  - **与 TCP 流量共享链路**：基于延迟的算法容易被基于丢包的 TCP 压制（TCP 填满队列延迟升高，GCC 就降速）；GCC
    的自适应阈值就是为缓解；
  - **多路流共享同一瓶颈**：使用同一 PeerConnection / BUNDLE 让拥塞控制统一；
  - **无线网络**：随机丢包不应被误判，延迟梯度比丢包可靠；
  - **服务端 SFU**：下行链路使用 GCC / REMB 估计各接收者带宽，选层转发。

## 常见问题

1.  **带宽估计很低、码率爬升慢**：缺少 transport-cc、冷启动、探测被禁用、`ALR` 状态；
2.  **码率大幅震荡**：反馈延迟、Wi-Fi 抖动、与 TCP 竞争；
3.  **有丢包但延迟低**：链路误码丢包，靠 FEC / NACK 而非降速；
4.  **延迟逐渐增大**：队列堆积但没触发过载（阈值太宽松），或被 TCP 流量占满队列；
5.  **画质不降反而卡顿**：`qualityLimitationReason=cpu`，是 CPU 不足而非带宽；
6.  **SFU 下行不公平**：每个接收者独立估计，层选择要有迟滞（防止频繁切换）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
  - [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)
  - [WebRTC
    信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)

## Reference

  - [draft-ietf-rmcat-gcc - A Google Congestion Control Algorithm for
    Real-Time
    Communication](https://datatracker.ietf.org/doc/html/draft-ietf-rmcat-gcc-02)
  - [Carlucci et al. - Analysis and Design of the Google Congestion
    Control for WebRTC
    (MMSys 2016)](https://dl.acm.org/doi/10.1145/2910017.2910605)
  - [RFC 8298 - SCReAM](https://www.rfc-editor.org/rfc/rfc8298)
  - [RFC 8698 - NADA](https://www.rfc-editor.org/rfc/rfc8698)
  - [RFC 8888 - RTP Control Protocol (RTCP) Feedback for Congestion
    Control](https://www.rfc-editor.org/rfc/rfc8888)
