-----

| Title     | Network WebRTC Signaling Media                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:53Z`                               |
| Updated @ | `2026-12-01T15:13:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/712) |

-----

# WebRTC 信令与媒体

[WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)
一文给出了整体认识。本文深入两个方面：**信令**（双方如何交换"怎么连接"的信息）与**媒体**（编码、传输、拥塞控制与扩展架构）。WebRTC
规范**刻意不规定信令协议**，信令通道由应用自行实现（WebSocket、HTTP、MQTT 都行），WebRTC
只规定"交换什么信息"（SDP 与 ICE 候选）。

## 信令：交换什么

两个对等端要建立连接，需要互相知道：

1.  **会话描述（SDP）**：我支持哪些媒体、编码、方向、加密指纹、ICE 凭据；
2.  **ICE 候选（candidate）**：我可能的网络地址（host / srflx / relay），见 [NAT 穿透 STUN
    TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)。

这些通过**信令服务器**中转，一旦 P2P 连接建立，信令通道就不再参与媒体传输（只在重新协商时使用）。

### Offer / Answer 流程

``` mermaid
sequenceDiagram
    participant A as 浏览器 A（呼叫方）
    participant S as 信令服务器（WebSocket）
    participant B as 浏览器 B（被叫方）
    A->>A: new RTCPeerConnection + addTrack + createOffer + setLocalDescription
    A->>S: offer（SDP）
    S->>B: offer（SDP）
    B->>B: setRemoteDescription(offer) + createAnswer + setLocalDescription
    B->>S: answer（SDP）
    S->>A: answer（SDP）
    A->>A: setRemoteDescription(answer)
    A->>S: ICE candidate（Trickle，逐个发送）
    S->>B: ICE candidate
    B->>S: ICE candidate
    S->>A: ICE candidate
    Note over A,B: ICE 连通性检查 → DTLS 握手 → SRTP / SCTP 通道建立
```

图中：呼叫方生成 **Offer** 并通过信令发给对方；被叫方设置远端描述后生成 **Answer** 返回；双方同时用 **Trickle
ICE** 把收集到的候选地址逐个（不必等收集完）交换给对方；候选对通过连通性检查后，开始 DTLS 与媒体传输。

``` javascript
// 呼叫方（简化）
const pc = new RTCPeerConnection({ iceServers: [{ urls: "stun:stun.l.google.com:19302" }, { urls: "turn:turn.example.com:3478", username: "u", credential: "p" }] });
(await navigator.mediaDevices.getUserMedia({ audio: true, video: true })).getTracks().forEach(t => pc.addTrack(t, stream));
pc.onicecandidate = e => e.candidate && ws.send(JSON.stringify({ type: "candidate", candidate: e.candidate }));
pc.ontrack = e => (remoteVideo.srcObject = e.streams[0]);
await pc.setLocalDescription(await pc.createOffer());
ws.send(JSON.stringify({ type: "offer", sdp: pc.localDescription }));

ws.onmessage = async ({ data }) => {
  const m = JSON.parse(data);
  if (m.type === "answer")    await pc.setRemoteDescription(m.sdp);
  if (m.type === "candidate") await pc.addIceCandidate(m.candidate);
};
```

### SDP 解读

``` text
v=0
o=- 4611731400430051336 2 IN IP4 127.0.0.1
s=-
t=0 0
a=group:BUNDLE 0 1                         ← 多路媒体复用同一个传输（同一端口）
a=msid-semantic: WMS
m=audio 9 UDP/TLS/RTP/SAVPF 111            ← 一路音频：UDP + DTLS + SRTP
c=IN IP4 0.0.0.0
a=ice-ufrag:abcd                           ← ICE 用户名片段与密码（连通性检查的认证）
a=ice-pwd:...
a=fingerprint:sha-256 AB:CD:...             ← DTLS 证书指纹：防中间人（需信令通道可信）
a=setup:actpass                            ← DTLS 角色协商
a=mid:0
a=sendrecv                                 ← 方向：sendrecv / sendonly / recvonly / inactive
a=rtcp-mux                                 ← RTP 与 RTCP 复用同一端口
a=rtpmap:111 opus/48000/2                  ← 负载类型 111 = Opus
a=fmtp:111 minptime=10;useinbandfec=1       ← 编码参数：开启带内 FEC
a=rtcp-fb:111 transport-cc                 ← 拥塞控制反馈
m=video 9 UDP/TLS/RTP/SAVPF 96 97
a=rtpmap:96 VP8/90000
a=rtpmap:97 H264/90000
a=rtcp-fb:96 nack                          ← 支持 NACK 重传
a=rtcp-fb:96 nack pli                      ← 支持 PLI（请求关键帧）
a=rtcp-fb:96 goog-remb
a=extmap:3 http://www.ietf.org/id/draft-holmer-rmcat-transport-wide-cc-extensions-01      ← 传输序号扩展头，用于 GCC
a=ssrc:1234 cname:xxxx
```

要点：`m=` 行描述每一路媒体；`a=rtpmap` / `fmtp` 描述编码；`a=rtcp-fb`
表明支持哪些反馈机制；`a=fingerprint` 保证 DTLS 对端身份；`BUNDLE` 与
`rtcp-mux` 减少端口使用，利于 NAT 穿透。**Offer / Answer 模型**：Answer 只能是 Offer
的子集（选择双方都支持的编码）。

### 信令服务器的实现与选型

  - **最小实现**：WebSocket 服务器，按房间转发 JSON（`offer` / `answer` / `candidate` /
    `join` / `leave`）——几十行代码；
  - 需要处理：**房间 / 用户管理、鉴权、重连、多方呼叫、重新协商（renegotiation）、ICE 重启**；
  - **标准化的信令协议**：SIP over WebSocket（对接电话系统，JsSIP / SIP.js + Asterisk /
    FreeSWITCH / Kamailio）、XMPP Jingle、**WHIP / WHEP**（HTTP 推 / 拉流信令：一次
    `POST` 携带 SDP offer，响应携带 answer，**极简，直播场景**）；
  - 多方会议通常把信令与媒体服务器集成在一起：**LiveKit、mediasoup、Janus、Jitsi（Videobridge）、Pion、Ant
    Media、SRS**。

## 媒体：采集、编码与传输

### 管线

``` mermaid
flowchart LR
    A["采集：摄像头 / 麦克风 / 屏幕"] --> B["预处理：降噪、回声消除 AEC、自动增益 AGC、美颜"]
    B --> C["编码：VP8 / VP9 / H.264 / AV1 · Opus"]
    C --> D["RTP 打包 + 加密 SRTP"]
    D --> E["网络：UDP + ICE 选出的路径"]
    E --> F["抖动缓冲 + NACK / FEC 恢复"]
    F --> G["解码 → 渲染 / 播放"]
    E -.RTCP 反馈 丢包 RTT 带宽估计.-> C
```

图中：发送端采集后经预处理、编码、打包加密发出；接收端用抖动缓冲和丢包恢复后解码播放；**RTCP
反馈形成闭环**，发送端据此调整码率、分辨率、帧率。RTP
细节见 [RTP 与
RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)。

### 编解码器

| 类型 | 编码                                                | 说明                                           |
| -- | ------------------------------------------------- | -------------------------------------------- |
| 音频 | **Opus**（必须支持）、G.711（PCMU / PCMA）                 | Opus 6–510 kbit/s，自带 FEC / DTX / PLC，语音 + 音乐 |
| 视频 | **VP8**、**H.264**（必须支持）、**VP9**、**AV1**、H.265（部分） | H.264 硬件编码普遍；VP9 / AV1 压缩率更高（AV1 + SVC 用于会议） |

### 带宽估计与拥塞控制

网络带宽随时在变，发送端必须持续估计可用带宽并调整码率，否则会拥塞丢包。WebRTC 的 **GCC**（Google Congestion
Control）结合**基于延迟的估计**（观察包到达时间梯度，在队列开始堆积、丢包发生**之前**就降速）与**基于丢包的估计**，通过
**transport-wide CC** 的 RTCP 反馈实现，详见 [拥塞控制
GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)。常见的适配手段：降码率 →
降帧率 → 降分辨率；**保音频优先**。

### 丢包恢复

  - **NACK 重传**：接收端发现序号缺口，发 RTCP NACK，发送端重传（延迟允许时，RTT 小）；
  - **FEC**（前向纠错）：发送冗余包（RED / ULPFEC / FlexFEC），不需 RTT 即可恢复；Opus 带内 FEC；
  - **PLI / FIR**：丢失无法恢复时请求关键帧；
  - **抖动缓冲** 与 **PLC**（丢包隐藏）； 详见 [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)、[抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)。

## 多方通信的架构

| 方式                | 说明                                                     | 带宽 / 规模                           |
| ----------------- | ------------------------------------------------------ | --------------------------------- |
| **Mesh（全互联 P2P）** | 每对参与者直连                                                | 每人上行带宽 $\\propto N-1$，2–4 人       |
| **SFU**（选择性转发）    | 每人上传一路（可多层 Simulcast / SVC），服务器**不解码**，按每个接收者的带宽转发合适的层 | 每人上行 1 路，服务器出带宽 $N(N-1)$；**主流方案** |
| **MCU**（混流）       | 服务器解码、混合画面、重新编码为一路                                     | 终端负担小，服务器 CPU 巨大                  |
| **级联 SFU**        | 多个 SFU 分布式互联，跨地域                                       | 大规模会议、直播                          |

表中三列：方式、说明、带宽 / 规模。**Simulcast**：发送端同时上传多个分辨率（如 180p / 360p /
720p）；**SVC**：单流内含空间 / 时间 / 质量层；SFU 据此对每个接收端选层，慢网络的观众不会拖累其他人。

## 数据通道（DataChannel）

`pc.createDataChannel("chat", { ordered: true })`，基于 **SCTP over DTLS
over ICE/UDP**：

  - 可配置**可靠 / 不可靠、有序 / 无序**（`maxRetransmits`、`maxPacketLifeTime`）；
  - 用于文本、文件、游戏状态、遥控；
  - 加密由 DTLS 提供；SCTP 的多流避免队头阻塞，见
    [SCTP](https://junxnone.github.io/xwiki/#/0583_Network_SCTP)。

## 调试与统计

``` javascript
const stats = await pc.getStats();
stats.forEach(r => {
  if (r.type === "candidate-pair" && r.state === "succeeded" && r.nominated) console.log("RTT", r.currentRoundTripTime, "出码率", r.availableOutgoingBitrate);
  if (r.type === "inbound-rtp" && r.kind === "video") console.log("丢包", r.packetsLost, "抖动", r.jitter, "fps", r.framesPerSecond, "冻结", r.freezeCount);
  if (r.type === "outbound-rtp" && r.kind === "video") console.log("编码", r.codecId, "码率调节原因", r.qualityLimitationReason);   // cpu / bandwidth / none
});
```

``` text
chrome://webrtc-internals     实时曲线、SDP、ICE 状态、getStats 全部指标，可下载转储
about:webrtc                  Firefox
```

``` bash
sudo tcpdump -ni any 'udp' -w webrtc.pcap        # 看 STUN（binding request/response）、DTLS、SRTP；内容加密
tshark -r webrtc.pcap -Y stun -T fields -e ip.src -e ip.dst -e stun.type
turnutils_uclient -u user -w pass turn.example.com
```

## 常见问题

1.  **无法建立连接（ICE failed）**：缺 TURN / UDP 被封（需 TURN over TCP / TLS 443）、对称
    NAT、防火墙；检查候选类型（只有 host 说明未收集到 srflx / relay）；
2.  **有连接无声音 / 画面**：媒体方向（`sendrecv` /
    `recvonly`）、权限、静音、编码协商失败、自动播放策略（需用户交互后播放）；
3.  **回声 / 啸叫**：未启用 AEC、扬声器与麦克风过近，使用耳机；
4.  **画质差 / 卡顿**：`qualityLimitationReason` 为 `bandwidth` 或 `cpu`；检查丢包 /
    RTT / 抖动；
5.  **跨浏览器兼容**：SDP 格式差异（Plan B vs Unified Plan）、编码支持（H.264
    profile）、`adapter.js`；
6.  **ICE 重启 / 切换网络**：Wi-Fi ↔ 4G 切换后需 `pc.restartIce()` 并重新协商；
7.  **安全**：信令通道必须是 TLS（wss）并带鉴权，否则 SDP 指纹可被篡改导致中间人；TURN 凭据用短期动态凭证；媒体经
    SFU 时 SFU 可见明文，需要端到端加密用 Insertable Streams。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)
  - [NAT 穿透 STUN TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)
  - [RTP 与
    RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)

## Reference

  - [RFC 8829 - JavaScript Session Establishment Protocol
    (JSEP)](https://www.rfc-editor.org/rfc/rfc8829)
  - [RFC 8866 - SDP](https://www.rfc-editor.org/rfc/rfc8866)
  - [RFC 9725 - WHIP](https://www.rfc-editor.org/rfc/rfc9725)
  - [W3C - WebRTC: Real-Time Communication in
    Browsers](https://www.w3.org/TR/webrtc/)
  - [LiveKit](https://livekit.io/) / [mediasoup](https://mediasoup.org/)
    / [Janus](https://janus.conf.meetecho.com/)
