-----

| Title     | Network RTSP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:43Z`                               |
| Updated @ | `2026-12-01T15:13:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/709) |

-----

# RTSP

**RTSP**（Real Time Streaming Protocol，RFC 2326 / RFC
7826）是一个**流媒体控制协议**：像"遥控器"一样，让客户端对媒体服务器发出
`PLAY`、`PAUSE`、`TEARDOWN` 等命令。它**本身不传输媒体**——媒体数据通常由 [RTP /
RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)
承载。最广泛的应用是 **IP 摄像头 / 安防监控**、视频会议终端、广播级设备。默认端口
**554**（TCP / UDP）。

## 它的位置

``` mermaid
flowchart LR
    C[客户端<br/>VLC / ffplay / NVR] -- "RTSP 控制（TCP 554）：DESCRIBE SETUP PLAY ..." --> S[摄像头 / 流媒体服务器]
    S -- "RTP / RTCP 媒体（UDP 或 TCP 交织）" --> C
```

图中：控制通道（RTSP，文本协议，类似 HTTP）负责协商和控制；媒体通道（RTP）独立传输视频 / 音频；客户端通过 RTSP
告诉服务器"我要看这个流，用这种传输方式，现在开始播放"。

## 协议交互

RTSP 的语法与 HTTP 相似（请求行 + 头 + 空行，`CSeq` 序号配对请求和响应）：

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    C->>S: OPTIONS rtsp://cam/stream1 RTSP/1.0
    S-->>C: 200 OK（Public: OPTIONS, DESCRIBE, SETUP, PLAY, TEARDOWN）
    C->>S: DESCRIBE（Accept: application/sdp）
    S-->>C: 200 OK + SDP（媒体描述：编码、端口、track）
    C->>S: SETUP track0（Transport: RTP/AVP;unicast;client_port=5000-5001）
    S-->>C: 200 OK（Session: 12345678; server_port=6000-6001）
    C->>S: SETUP track1（音频，可选）
    C->>S: PLAY（Range: npt=0-）
    S-->>C: 200 OK（RTP-Info: url=...;seq=...;rtptime=...）
    S->>C: RTP 媒体流 + RTCP
    C->>S: TEARDOWN
    S-->>C: 200 OK
```

图中：客户端先 `OPTIONS` 询问能力，`DESCRIBE` 获取 **SDP**（媒体描述），再为每路媒体 `SETUP`
协商传输参数，`PLAY` 开始播放，结束 `TEARDOWN`。

主要方法：

| 方法                                | 作用                                      |
| --------------------------------- | --------------------------------------- |
| `OPTIONS`                         | 查询服务器支持的方法                              |
| `DESCRIBE`                        | 获取媒体描述（SDP）                             |
| `SETUP`                           | 建立一路媒体的传输（协商 RTP / RTCP 端口或交织）          |
| `PLAY`                            | 开始（或恢复）播放，可带 `Range`、`Scale` 实现点播的跳转与倍速 |
| `PAUSE`                           | 暂停                                      |
| `RECORD`                          | 推流到服务器（录制）                              |
| `ANNOUNCE`                        | 推流前通告 SDP（推流端使用）                        |
| `GET_PARAMETER` / `SET_PARAMETER` | 保活、读写参数                                 |
| `TEARDOWN`                        | 结束会话                                    |

表中两列：方法、作用。**保活**：会话有超时（`Session: xxx;timeout=60`），客户端需周期性发
`GET_PARAMETER` / `OPTIONS` 保持。

## 传输方式

`SETUP` 里的 `Transport` 头决定媒体怎么送：

| 模式                               | `Transport` 示例                                           | 说明                                                                                    | 适用                                 |
| -------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------- | ---------------------------------- |
| **RTP over UDP**（单播）             | `RTP/AVP;unicast;client_port=5000-5001`                  | 媒体走 UDP，延迟最低；NAT / 防火墙下常被阻断                                                           | 局域网                                |
| **RTP over UDP（组播）**             | `RTP/AVP;multicast;destination=239.1.1.1;port=5000-5001` | 一路流给多个观众，见 [组播与 IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP) | IPTV、局域网广播                         |
| **RTP over TCP（交织 interleaved）** | `RTP/AVP/TCP;unicast;interleaved=0-1`                    | 媒体与 RTCP **复用在 RTSP 的 TCP 连接里**（`$` 开头加通道号与长度的二进制帧）                                   | **穿越 NAT / 防火墙 / 代理**；公网访问摄像头的常用方式 |
| **RTSP over HTTP**（隧道）           | 使用 HTTP 的 GET + POST 双连接包装                               | 穿透仅允许 HTTP 的网络                                                                        | 受限网络                               |
| **RTSP over TLS（RTSPS，322 端口）**  | 控制通道加密，配合 SRTP                                           | 安全                                                                                    | 对外暴露、合规                            |

表中四列：模式、`Transport` 示例、说明、适用。TCP 交织模式更可靠但**有队头阻塞**，丢包时延迟上升；UDP
低延迟但会丢包花屏。

## SDP：媒体描述

``` text
v=0
o=- 0 0 IN IP4 192.168.1.64
s=Camera 1
t=0 0
m=video 0 RTP/AVP 96
a=rtpmap:96 H264/90000
a=fmtp:96 packetization-mode=1;profile-level-id=640028;sprop-parameter-sets=Z2QAKK...,aO4Bzw==
a=control:track1
m=audio 0 RTP/AVP 97
a=rtpmap:97 MPEG4-GENERIC/16000/1
a=control:track2
```

含义：`m=` 一路媒体（类型、端口、负载格式）；`a=rtpmap` 负载类型与时钟频率；`a=fmtp` 编码参数（H.264 的 SPS
/ PPS 通过 `sprop-parameter-sets` 带外传递）；`a=control` 每个 track 的 URL 后缀。

## 在 Linux 上使用

``` bash
ffprobe -rtsp_transport tcp rtsp://admin:pass@192.168.1.64:554/Streaming/Channels/101        # 探测流信息
ffplay -rtsp_transport tcp rtsp://192.168.1.64/stream1                                       # 播放（tcp 更稳；udp 延迟低）
ffplay -fflags nobuffer -flags low_delay -framedrop rtsp://192.168.1.64/stream1              # 低延迟
vlc rtsp://192.168.1.64/stream1
ffmpeg -rtsp_transport tcp -i rtsp://192.168.1.64/stream1 -c copy -t 60 out.mp4              # 录制 60 秒（不转码）
ffmpeg -i rtsp://cam/stream1 -c:v copy -an -f hls -hls_time 2 -hls_list_size 5 out.m3u8      # 转成 HLS 供浏览器播放
gst-launch-1.0 rtspsrc location=rtsp://cam/stream1 latency=100 ! rtph264depay ! h264parse ! avdec_h264 ! autovideosink
# 手写 RTSP 看交互
printf 'OPTIONS rtsp://192.168.1.64/ RTSP/1.0\r\nCSeq: 1\r\n\r\n' | nc 192.168.1.64 554
sudo tcpdump -ni eth0 'tcp port 554 or udp portrange 5000-6000' -w rtsp.pcap     # Wireshark 过滤 rtsp
```

## 服务器与推流

  - **服务端 / 网关**：**MediaMTX（rtsp-simple-server）**、live555、GStreamer RTSP
    Server、Wowza、Nginx-RTMP（RTMP 为主）、ZLMediaKit、SRS；
  - **摄像头推流到服务器**：`ANNOUNCE` + `RECORD`；常见做法是服务器**拉流**（主动连摄像头）后再分发，或把
    RTSP 转 **RTMP / HLS / WebRTC / WebSocket**，因为**浏览器不支持 RTSP**：

<!-- end list -->

``` bash
# MediaMTX：拉取摄像头，同时提供 RTSP、HLS、WebRTC、RTMP 输出
# mediamtx.yml:
#   paths:
#     cam1:
#       source: rtsp://admin:pass@192.168.1.64/stream1
./mediamtx &
ffplay rtsp://localhost:8554/cam1                      # RTSP
# 浏览器：http://localhost:8889/cam1  (WebRTC)  或  http://localhost:8888/cam1  (HLS)
```

## 认证与安全

  - **Digest 认证**（`Authorization: Digest`，MD5 / SHA-256）或
    Basic（明文，不安全）；很多摄像头默认口令弱——**必须修改默认密码**；
  - URL 中带用户名密码（`rtsp://user:pass@host/...`）会出现在日志与进程列表，注意保护；
  - **不要把摄像头 554 端口直接暴露到公网**：是互联网上最常被扫描的服务之一，历史上有大量摄像头漏洞被入侵（僵尸网络）；使用 VPN
    / 反向代理 / 云转发，并开启 RTSPS / SRTP、访问控制与 ACL，见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)；
  - 隔离摄像头网络（独立 VLAN），限制其出站访问。

## 延迟与优化

典型延迟：RTSP 本身开销小，**总延迟主要来自编码（GOP、B 帧、缓冲）、网络抖动缓冲、解码端缓冲**。降低延迟：

  - 摄像头侧：缩短 **GOP（I 帧间隔）**、禁用 B 帧、低延迟编码预设（`zerolatency`）、合理码率；
  - 传输：UDP 且网络质量好；TCP 要接受重传的延迟；
  - 播放端：减小抖动缓冲（`-fflags nobuffer`、`latency=` 参数）、硬件解码；
  - 如需跨公网低延迟播放，用 **WebRTC**（亚秒），见 [WebRTC
    信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)；HLS
    延迟通常数秒到十几秒，见 [HLS 与
    DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)。

## 常见问题

1.  **能连接但无画面**：UDP 被防火墙阻断 → 改 `-rtsp_transport tcp`；
2.  **画面花屏 / 马赛克**：UDP 丢包 + 缺少关键帧，换 TCP 或增大缓冲；
3.  **`401 Unauthorized`**：账号密码错误、认证方式不匹配（Digest vs Basic）、特殊字符需 URL 编码；
4.  **多个客户端同时拉同一摄像头失败**：摄像头并发连接数有限（常 4–10 路），用媒体服务器做**一拉多分发**；
5.  **断流**：会话超时（缺少保活）、摄像头重启、网络抖动，客户端要自动重连；
6.  **URL 不对**：不同厂商路径不同（海康 `/Streaming/Channels/101`、大华
    `/cam/realmonitor?channel=1&subtype=0`、ONVIF 获取 profile
    URL）。**ONVIF** 是摄像头发现 / 管理标准，可通过 WS-Discovery 找到设备并获取 RTSP 地址。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [RTP 与
    RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)
  - [RTMP](https://junxnone.github.io/xwiki/#/0710_Network_RTMP)
  - [HLS 与
    DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)

## Reference

  - [RFC 7826 - RTSP 2.0](https://www.rfc-editor.org/rfc/rfc7826)
  - [RFC 2326 - RTSP 1.0](https://www.rfc-editor.org/rfc/rfc2326)
  - [MediaMTX](https://github.com/bluenviron/mediamtx)
  - [ONVIF](https://www.onvif.org/)
