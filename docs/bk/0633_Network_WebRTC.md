-----

| Title     | Network WebRTC                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:40Z`                               |
| Updated @ | `2026-12-01T14:19:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/633) |

-----

# WebRTC

**WebRTC**（Web Real-Time
Communication）让浏览器和应用之间可以**直接**进行实时音视频和任意数据的传输，无需插件。它由浏览器
API（`RTCPeerConnection`、`getUserMedia`、`RTCDataChannel`）和一整套协议（ICE、DTLS、SRTP、SCTP）组成。信令与媒体的细节见
[WebRTC
信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)，这里先建立全局认识。

## 组成

``` mermaid
flowchart TB
    A[应用 JS：getUserMedia / RTCPeerConnection / DataChannel] --> B[信令：SDP Offer-Answer，自定义通道]
    A --> C[ICE：STUN / TURN 打洞与候选选择]
    C --> D[DTLS：握手与密钥]
    D --> E["SRTP：加密的音视频（RTP）"]
    D --> F["SCTP over DTLS：DataChannel"]
    E --> G[UDP]
    F --> G
```

图中：应用通过信令交换会话描述（SDP）；ICE 找出可用的网络路径；在选定的路径上先做 DTLS 握手得到密钥，再用 SRTP 传加密媒体、用
SCTP 传数据通道消息；底层几乎都是 UDP。

## 关键协议

| 协议                    | 作用                                                                                      |
| --------------------- | --------------------------------------------------------------------------------------- |
| **SDP**               | 描述会话：编解码器、IP/端口、指纹、媒体方向                                                                 |
| **ICE / STUN / TURN** | NAT 穿透，选择最优路径，见 [NAT 穿透](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal) |
| **DTLS**              | UDP 上的 TLS，协商密钥并验证证书指纹                                                                  |
| **SRTP / SRTCP**      | 加密的 RTP / RTCP，见 [RTP 与 RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP) |
| **SCTP over DTLS**    | DataChannel 的可靠/不可靠消息通道                                                                 |
| **RTCP 反馈**           | NACK、PLI、REMB / Transport-CC，用于拥塞控制和丢包恢复                                                |

表中两列：协议、作用。

## 连接建立流程

1.  **获取媒体**：`navigator.mediaDevices.getUserMedia({ audio: true, video:
    true })`；
2.  A 创建 `RTCPeerConnection`，加入媒体轨道，`createOffer()` 生成
    **Offer（SDP）**，`setLocalDescription`；
3.  通过**信令服务器**（WebSocket、HTTP 等，WebRTC **不规定**信令协议）把 Offer 发给 B；
4.  B `setRemoteDescription(offer)`，`createAnswer()` 生成 **Answer** 发回；
5.  双方收集并交换 **ICE 候选**（`onicecandidate`），进行连通性检查；
6.  选出候选对 → DTLS 握手 → 开始 SRTP 传输。

<!-- end list -->

``` javascript
const pc = new RTCPeerConnection({ iceServers: [{ urls: "stun:stun.l.google.com:19302" }] });
const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
stream.getTracks().forEach(t => pc.addTrack(t, stream));
const dc = pc.createDataChannel("chat", { ordered: false, maxRetransmits: 0 });   // 不可靠、无序：低延迟
pc.onicecandidate = e => e.candidate && signaling.send({ candidate: e.candidate });
pc.ontrack = e => remoteVideo.srcObject = e.streams[0];
await pc.setLocalDescription(await pc.createOffer());
signaling.send({ sdp: pc.localDescription });
```

## 拓扑

| 方式                                 | 说明                                               | 适用                                |
| ---------------------------------- | ------------------------------------------------ | --------------------------------- |
| Mesh（P2P）                          | 每对参与者直连，N 人需要 $N(N-1)/2$ 条连接，上行带宽 $\\propto N-1$ | 2–4 人                             |
| **SFU**（Selective Forwarding Unit） | 每人上传一路，服务器转发给其他人，不解码                             | 多人会议主流方案（mediasoup、Janus、LiveKit） |
| **MCU**                            | 服务器解码并混流，再编码发送                                   | 低端终端、录制，成本高                       |
| 单向广播                               | WHIP/WHEP 把 WebRTC 用于直播推拉流                       | 低延迟直播                             |

表中三列：方式、说明、适用。

## 为什么低延迟

  - **UDP**：丢包不阻塞后面的包（避免 TCP 队头阻塞）；
  - 媒体丢包用 **NACK 重传 / FEC / 丢弃**，不一律等待，见 [丢包恢复 FEC
    NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)；
  - **拥塞控制**根据延迟和丢包动态调整码率，见 [拥塞控制
    GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)；
  - 自适应**抖动缓冲**，见
    [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)；
  - 端到端延迟目标 \< 200–400 ms。

## 调试

``` text
chrome://webrtc-internals     实时图表：候选对状态、码率、丢包、抖动、RTT、帧率、编码器
about:webrtc                  Firefox 的对应页面
```

``` javascript
const stats = await pc.getStats();
stats.forEach(r => { if (r.type === "inbound-rtp" && r.kind === "video")
  console.log(r.packetsLost, r.jitter, r.framesPerSecond, r.framesDropped); });
```

命令行：

``` bash
sudo tcpdump -ni any udp -w webrtc.pcap       # Wireshark 里"电话 → RTP 流"可分析 SRTP 之外的 STUN/RTCP
turnutils_uclient -u user -w pass turn.example.com     # 测试 TURN 服务器
```

## 常见问题

1.  **能连接但无画面 / 声音**：媒体方向、编解码器协商、静音、权限被拒；
2.  **连接失败**：ICE 不通——缺少 TURN、UDP 被封（需要 TURN over TCP/TLS 443）、对称 NAT；
3.  **质量差**：带宽不足、WiFi 干扰、CPU 编码跟不上；调低分辨率或启用硬件编码；
4.  **回声 / 噪声**：回声消除、自动增益需要启用，使用耳机；
5.  **安全**：浏览器强制 HTTPS 才允许使用摄像头；媒体端到端用 DTLS-SRTP 加密，但经过 SFU
    时服务器可见（需要端到端加密时用 Insertable Streams）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [NAT 穿透 STUN TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)
  - [WebRTC
    信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)
  - [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)

## Reference

  - [WebRTC.org](https://webrtc.org/)
  - [RFC 8825 - Overview: Real-Time Protocols for Browser-Based
    Applications](https://www.rfc-editor.org/rfc/rfc8825)
  - [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
  - [MDN - WebRTC
    API](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API)
