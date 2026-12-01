-----

| Title     | Network RTMP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:46Z`                               |
| Updated @ | `2026-12-01T15:13:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/710) |

-----

# RTMP

**RTMP**（Real-Time Messaging Protocol）最初是 Macromedia / Adobe 为 Flash
Player 与媒体服务器之间传输音视频设计的协议，运行在 **TCP 1935** 端口。Flash 已退出历史舞台，但 **RTMP
仍是直播"推流（ingest）"的事实标准**：OBS、FFmpeg、手机推流 SDK、编码器几乎都支持把流推到
YouTube、Twitch、B 站、抖音、各种 CDN 直播平台的 RTMP 入口，再由平台转成 HLS / DASH / WebRTC
分发给观众。分发协议见 [HLS 与
DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)。

## 在直播链路中的位置

``` mermaid
flowchart LR
    C["主播端<br/>OBS / FFmpeg / 手机 App"] -- "RTMP 推流（TCP 1935）" --> I["直播接入服务器<br/>(Nginx-RTMP / SRS / 云直播)"]
    I -- "转码 / 转封装" --> P["流处理<br/>多码率、录制、截图、水印"]
    P --> D1["HLS / DASH → CDN → 播放器（延迟数秒）"]
    P --> D2["HTTP-FLV / WebRTC → 低延迟播放器（亚秒–1 秒）"]
```

图中：主播用 RTMP 把流推到接入服务器；服务器转码并转封装成适合大规模分发的格式（HLS / DASH 走 CDN，HTTP-FLV /
WebRTC 用于低延迟）；观众的播放器从 CDN 拉流。**推流用 RTMP（简单、稳定、编码器普遍支持），分发用 HTTP
系协议（可缓存、穿透防火墙）。**

## 协议要点

### 握手

RTMP 连接建立先做**三步握手**（C0/C1/C2 与 S0/S1/S2，各 1536 字节的随机数据 +
时间戳，用于版本协商与往返确认）；然后在其上交换"消息"。

### Chunk 与消息

  - 音视频与命令被封装成**消息（Message）**：类型（8 音频、9 视频、18 数据 / 元数据、20 AMF0 命令、17
    AMF3 命令、1 设置块大小……）、长度、时间戳、流 ID；
  - 为了**多路复用、避免大消息阻塞小消息**，消息被切成\*\*块（Chunk）\*\*传输，默认块大小 **128 字节**（可通过
    `Set Chunk Size` 调大，常设 4096–65536）；不同流的块可以交错；
  - 命令（connect、createStream、publish、play）使用 **AMF**（Action Message
    Format）序列化。

<!-- end list -->

``` mermaid
sequenceDiagram
    participant E as 编码器（推流端）
    participant S as RTMP 服务器
    E->>S: TCP 连接 + 握手 C0 C1 / S0 S1 S2 / C2
    E->>S: connect（app = live，tcUrl = rtmp://host/live）
    S-->>E: _result（NetConnection.Connect.Success）
    E->>S: createStream
    S-->>E: _result（stream id）
    E->>S: publish（streamKey, "live"）
    S-->>E: onStatus（NetStream.Publish.Start）
    E->>S: @setDataFrame onMetaData（分辨率、码率、编码）
    E->>S: Audio / Video 消息（持续推送，以 chunk 传输）
```

图中：编码器 `connect` 到应用（app）、创建流、`publish` 指定流名（含密钥）后开始持续发送带元数据的音视频消息。URL
形式 `rtmp://服务器/应用名/流名?参数`，其中**流名常包含推流密钥**，泄露等于被别人劫持推流。

### 封装与编码

  - 音视频以 **FLV Tag** 的格式载荷：视频 **H.264 / AVC**（也有 HEVC / AV1 扩展，即
    Enhanced RTMP），音频 **AAC**（早期还有 MP3 / Speex / Nellymoser）；
  - 视频编码需要先发送序列头（SPS / PPS，`AVCDecoderConfigurationRecord`），再逐帧发送 NALU；
  - 时间戳单位 **毫秒**，32 位（回绕与扩展时间戳）。

### 变体

| 变体                     | 说明                                                            |
| ---------------------- | ------------------------------------------------------------- |
| **RTMP**（TCP 1935）     | 标准                                                            |
| **RTMPS**              | 经 **TLS**（443 / 1936）的 RTMP，加密，现主流平台要求                        |
| **RTMPE / RTMPTE**     | Adobe 私有加密 / 隧道，已过时                                           |
| **RTMPT**              | 封装在 HTTP 中，穿透防火墙，已少用                                          |
| **HTTP-FLV**           | 服务器以 **HTTP 长连接**推送 FLV 流（基于 RTMP 的 FLV 内容），延迟低（1–3 秒）、国内直播常用 |
| **SRT / WebRTC（WHIP）** | 新的推流协议，见下                                                     |

表中两列：变体、说明。

## 优缺点

**优点**：编码器与平台支持最广泛、协议简单、握手快、基于 TCP 可靠，防火墙通常放行（可走 443 / RTMPS），延迟较低（推流链路
1–3 秒）。

**缺点**：

  - 基于 **TCP**，丢包 / 弱网下重传导致**队头阻塞和延迟积累**；
  - 不支持新编码标准（原生规范只有 H.264 / AAC，HEVC / AV1 靠扩展），缺乏标准的多音轨、字幕；
  - 浏览器**不能直接播放**（Flash 已死），需要转封装；
  - 规范停滞（Adobe 不再更新），多数是事实标准的实现差异；
  - 现代替代方案：**SRT**（UDP 之上的可靠传输，抗丢包、可加密，广播行业采用）、**WebRTC /
    WHIP**（超低延迟、浏览器原生）、**RIST**、**HLS 低延迟**、**QUIC
    推流（MoQ）**。

## 在 Linux 上推流与搭建

``` bash
# 1. 用 FFmpeg 推流：本地文件循环推 / 摄像头 / 桌面
ffmpeg -re -stream_loop -1 -i input.mp4 -c:v libx264 -preset veryfast -tune zerolatency -b:v 2500k -maxrate 2500k -bufsize 5000k \
       -g 60 -keyint_min 60 -c:a aac -b:a 128k -ar 44100 -f flv "rtmp://live.example.com/live/STREAM_KEY"
# -re 按原速读入；-g 60 = 2 秒 GOP（30 fps），直播平台通常要求 1–4 秒关键帧间隔；-tune zerolatency 降低编码延迟
ffmpeg -f v4l2 -i /dev/video0 -f alsa -i default -c:v libx264 -preset ultrafast -c:a aac -f flv rtmp://localhost/live/cam
ffprobe rtmp://localhost/live/test                                       # 探测流
ffplay -fflags nobuffer rtmp://localhost/live/test                       # 播放
# 2. 搭建接入服务器：SRS（国内常用）、Nginx-RTMP、MediaMTX
docker run -d -p 1935:1935 -p 8080:8080 -p 1985:1985 ossrs/srs:5          # SRS：RTMP 入口 1935，HTTP-FLV / HLS 在 8080
# Nginx-RTMP 配置示例（nginx.conf）：
#   rtmp { server { listen 1935; chunk_size 4096;
#       application live { live on; record off; hls on; hls_path /tmp/hls; hls_fragment 2s; hls_playlist_length 10s;
#           allow publish 10.0.0.0/8; deny publish all; on_publish http://127.0.0.1:8081/auth; } } }
# 3. OBS：设置 → 直播 → 自定义，服务器 rtmp://host/live，推流码 = STREAM_KEY
```

## 参数建议

| 项              | 建议                                                              |
| -------------- | --------------------------------------------------------------- |
| **码率**         | 1080p30 约 3–6 Mbit/s，720p30 约 1.5–3 Mbit/s；上行带宽的 **70% 以内**，留余量 |
| **关键帧间隔（GOP）** | **2 秒**（平台常要求 ≤ 4 秒），否则无法快速切入和分片 HLS                            |
| **编码**         | H.264 Main / High，**CBR 或受限 VBR**（`-maxrate`、`-bufsize` 控制突发）   |
| **B 帧**        | 低延迟时 0–2 个                                                      |
| **音频**         | AAC-LC 44.1 / 48 kHz，立体声 128 kbit/s                             |
| **网络**         | 有线网络、避免 Wi-Fi 干扰；预估网络抖动，必要时备用链路（双推流、Bonding）                    |

表中两列：项、建议。

## 排障

``` bash
ss -tn state established '( dport = :1935 or sport = :1935 )' | head      # RTMP 连接
sudo tcpdump -ni any 'tcp port 1935' -c 20                                # 握手是否完成
ffmpeg -v debug -i rtmp://host/live/key 2>&1 | head -50
nstat -az TcpRetransSegs; ss -ti dst <server>                              # 推流端 TCP 重传与 cwnd，见 [TCP 重传 快速重传 SACK]
mtr -rwzbc 100 live.example.com                                            # 到入口的路径与丢包
```

常见问题：

1.  **推流卡顿 / 掉线**：上行带宽不足或抖动，TCP 重传导致缓冲增长（OBS 显示"丢帧"）；降低码率、换更近的入口、启用
    BBR（见 [TCP
    拥塞控制](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)）；
2.  **连接被拒 / 认证失败**：推流地址、密钥错误，过期的鉴权签名（`?txSecret=...&txTime=...`），IP
    白名单；
3.  **花屏 / 无画面**：未发 SPS / PPS、GOP 太长、编码参数（profile / level）不被平台接受；
4.  **延迟高**：编码缓冲 + CDN 切片（HLS 6 秒切片 × 3 片）+ 播放器缓冲叠加，要逐段优化；
5.  **音画不同步**：时间戳不连续、编码器时钟漂移；
6.  **端口被封**：使用 RTMPS 443，或换 SRT / WebRTC 推流；
7.  **安全**：推流密钥保密，使用 RTMPS + 鉴权，限制推流源 IP，防止盗推。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [HLS 与
    DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)
  - [RTSP](https://junxnone.github.io/xwiki/#/0709_Network_RTSP)
  - [视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)

## Reference

  - [Adobe RTMP Specification](https://rtmp.veriskope.com/docs/spec/)
  - [Enhanced RTMP (veovera)](https://github.com/veovera/enhanced-rtmp)
  - [SRS - Simple Realtime Server](https://github.com/ossrs/srs)
  - [FFmpeg Streaming
    Guide](https://trac.ffmpeg.org/wiki/StreamingGuide)
  - [SRT Alliance](https://www.srtalliance.org/)
