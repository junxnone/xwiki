-----

| Title     | Network HLS DASH                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:13:50Z`                               |
| Updated @ | `2026-12-01T15:13:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/711) |

-----

# HLS 与 DASH

直播和点播面向**海量观众**时，需要能用 **CDN
缓存**、**穿透防火墙**、**适配不同网速**的分发方式。**自适应码率流媒体（Adaptive
Bitrate Streaming，ABR）**把视频切成**几秒长的小分片**，通过普通 **HTTP**
下载，播放器根据网络状况**动态切换画质**。两个主流协议：**HLS**（Apple）与
**MPEG-DASH**（ISO 标准）。推流侧见
[RTMP](https://junxnone.github.io/xwiki/#/0710_Network_RTMP)，低延迟见
[视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)。

## 基本原理

``` mermaid
flowchart LR
    SRC[源视频 / 直播流] --> ENC["转码：多个码率 / 分辨率<br/>1080p 5M · 720p 2.5M · 480p 1M · 360p 0.5M"]
    ENC --> SEG["切片：每个码率切成 2–10 秒的分片<br/>seg_001.ts / .m4s ..."]
    SEG --> MAN["清单 Manifest：<br/>HLS .m3u8 / DASH .mpd 描述有哪些码率和分片"]
    MAN --> CDN[HTTP 服务器 / CDN 边缘缓存]
    CDN --> P["播放器：下载清单 → 选码率 → 按序下载分片 → 缓冲播放；<br/>根据下载速度和缓冲量动态切换码率"]
```

图中：源视频被转码成多个码率档位，每档切成短分片；清单文件列出所有档位和分片 URL；播放器只用标准 **HTTP GET** 拉取，**CDN
可以像缓存静态文件一样缓存分片**，实现数百万并发。

## HLS（HTTP Live Streaming）

**Apple 2009 年提出**（RFC 8216），iOS / macOS / Safari 原生支持，现已是事实上最广泛兼容的协议。

### 两级清单

主清单（Master Playlist）列出各码率的子清单：

``` text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080,CODECS="avc1.640028,mp4a.40.2"
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720,CODECS="avc1.4d401f,mp4a.40.2"
720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360,CODECS="avc1.42c01e,mp4a.40.2"
360p/index.m3u8
```

媒体清单（Media Playlist）列出分片：

``` text
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:6
#EXT-X-MEDIA-SEQUENCE:1200
#EXTINF:6.000,
seg_1200.ts
#EXTINF:6.000,
seg_1201.ts
#EXTINF:6.000,
seg_1202.ts
```

  - **点播（VOD）**：清单固定，末尾有 `#EXT-X-ENDLIST`；
  - **直播**：清单是**滑动窗口**，播放器定期（约每个分片时长）重新拉取清单，`MEDIA-SEQUENCE` 递增，旧分片被移出；
  - 分片格式：早期 **MPEG-TS**（`.ts`），现在更多用 **fMP4 / CMAF**（`.m4s` + init 段），可与
    DASH 共用同一份媒体；
  - 其他特性：**加密（AES-128 / SAMPLE-AES / DRM
    FairPlay）**、字幕（WebVTT）、多音轨、广告插入标记（`EXT-X-DATERANGE`、SCTE-35）、I-Frame
    播放列表（快进缩略图）。

## MPEG-DASH

**Dynamic Adaptive Streaming over HTTP**（ISO/IEC
23009-1），**厂商中立的国际标准**，Netflix、YouTube
等大量使用，Android / Chrome / Firefox 通过 MSE 支持（Safari 的 iOS
上不原生支持）。

清单是 XML 的 **MPD**（Media Presentation Description）：

``` xml
<MPD type="dynamic" minimumUpdatePeriod="PT2S" availabilityStartTime="2026-12-01T00:00:00Z">
  <Period>
    <AdaptationSet mimeType="video/mp4" segmentAlignment="true">
      <SegmentTemplate timescale="90000" initialization="init-$RepresentationID$.mp4"
                       media="$RepresentationID$-$Number$.m4s" startNumber="1" duration="180000"/>
      <Representation id="v1080" bandwidth="5000000" width="1920" height="1080" codecs="avc1.640028"/>
      <Representation id="v720"  bandwidth="2500000" width="1280" height="720"  codecs="avc1.4d401f"/>
    </AdaptationSet>
    <AdaptationSet mimeType="audio/mp4" lang="zh"><Representation id="a1" bandwidth="128000" codecs="mp4a.40.2"/></AdaptationSet>
  </Period>
</MPD>
```

层级：**Period**（时间段，可插广告）→ **AdaptationSet**（同类内容：视频 / 音频 / 字幕、语言）→
**Representation**（一个码率档位）→ **Segment**（分片，用模板或 SegmentTimeline
描述）。支持**多种 DRM**（Widevine / PlayReady，**Common Encryption
CENC**）、多周期、**CMAF**。

## HLS 与 DASH 对比

| 维度       | HLS                                             | MPEG-DASH                                               |
| -------- | ----------------------------------------------- | ------------------------------------------------------- |
| 标准       | Apple（RFC 8216，非 ISO 但事实通用）                     | ISO / IEC 国际标准                                          |
| 清单       | 文本 `.m3u8`（简单）                                  | XML `.mpd`（表达力强，复杂）                                     |
| 分片格式     | TS / **fMP4（CMAF）**                             | **fMP4（CMAF）** / WebM                                   |
| DRM      | **FairPlay**、也可 CENC                            | **Widevine**、**PlayReady**、CENC                         |
| 播放器支持    | **Apple 全平台原生**；其他用 hls.js、ExoPlayer、Video.js 等 | 需 MSE 播放器：dash.js、Shaka Player、ExoPlayer；iOS Safari 不原生 |
| 典型延迟（标准） | 6 秒分片 × 3 片 ≈ **18–30 秒**                       | 类似                                                      |
| 低延迟版本    | **LL-HLS**（≈ 2–5 秒）                             | **LL-DASH**（≈ 2–5 秒），配合 CMAF Chunked Transfer           |
| 广泛性      | 最广（Apple 生态强制）                                  | 点播与 Android / 智能电视常用                                    |

表中三列：维度、HLS、DASH。**实践**：很多平台用 **CMAF** 一份 fMP4 媒体、两套清单（m3u8 +
mpd）同时服务两种播放器，节约存储与 CDN 缓存。

## 自适应码率（ABR）算法

播放器每下载一个分片，根据**吞吐估计**与**缓冲区水位**决定下一个分片请求哪个码率：

$$ \\text{吞吐估计} = \\frac{\\text{分片大小}}{\\text{下载耗时}} $$

其中：分片大小（比特）除以该分片的下载耗时（秒）得到近期可用带宽，再用滑动平均 / EWMA 平滑，并乘安全系数（如
0.8）选择不超过它的最高码率档。常见算法：

  - **基于吞吐**（简单，波动时易震荡）；
  - **基于缓冲**（BBA、BOLA：缓冲低就降档、满就升档，更稳）；
  - **混合**（如 dash.js 的 DYNAMIC、MPC、Pensieve 学习型）。
  - 目标：**不卡顿（rebuffer）**、**高画质**、**少切换**之间折中。

## 延迟：为什么直播延迟高

HLS / DASH 直播的端到端延迟是各环节累加：

$$ T \\approx T\_{\\text{编码}} + T\_{\\text{分片生成}} + T\_{\\text{CDN /
清单刷新}} + N\_{\\text{缓冲片}}\\times T\_{\\text{分片}} +
T\_{\\text{解码}} $$

其中：$T\_{\\text{分片}}$ 是分片时长（传统 6–10 秒）；$N\_{\\text{缓冲片}}$
是播放器至少缓冲的分片数（Apple 规范建议 3 片）。**6 秒 × 3 片 = 18
秒就已是主要延迟**。降低延迟的办法：

| 方法                          | 说明                                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **缩短分片**（2 秒甚至 1 秒）         | 延迟线性下降，但请求频率与清单开销上升，CDN 命中与编码压缩效率下降                                                                                                                                                  |
| **LL-HLS / LL-DASH（低延迟扩展）** | 把分片再切成**部分分片（Partial Segment / Chunk，约 200–500 ms）**，**在分片生成过程中就可下载**（HTTP/1.1 Chunked Transfer 或 HTTP/2 Push → 现用 **Blocking Playlist Reload**、预加载提示 `EXT-X-PRELOAD-HINT`）；目标 2–5 秒 |
| **CMAF Chunked Encoding**   | 分片按 chunk 边生成边发送                                                                                                                                                                     |
| **HTTP/2、HTTP/3**           | 更快的清单刷新与并行                                                                                                                                                                           |
| **WebRTC**                  | 亚秒，但难以 CDN 化，规模成本高，见 [WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)                                                                                                |
| **WebTransport / MoQ**      | 新兴低延迟传输（QUIC）                                                                                                                                                                        |

表中两列：方法、说明。

## 用 FFmpeg 生成 HLS / DASH

``` bash
# 单码率 HLS
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -f hls -hls_time 6 -hls_playlist_type vod -hls_segment_filename 'seg_%03d.ts' index.m3u8
# 多码率 HLS（ABR）
ffmpeg -i input.mp4 \
  -filter_complex "[0:v]split=3[v1][v2][v3];[v1]scale=-2:1080[v1o];[v2]scale=-2:720[v2o];[v3]scale=-2:360[v3o]" \
  -map "[v1o]" -c:v:0 libx264 -b:v:0 5000k -map "[v2o]" -c:v:1 libx264 -b:v:1 2500k -map "[v3o]" -c:v:2 libx264 -b:v:2 800k \
  -map 0:a -c:a aac -b:a 128k -f hls -hls_time 4 -hls_playlist_type vod -master_pl_name master.m3u8 \
  -var_stream_map "v:0,a:0 v:1,a:0 v:2,a:0" 'v%v/index.m3u8'
# DASH（fMP4）
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -f dash -seg_duration 4 -use_template 1 -use_timeline 1 manifest.mpd
# 直播：从 RTMP 输入转成 HLS（窗口 6 片，自动删除旧片）
ffmpeg -i rtmp://localhost/live/stream -c copy -f hls -hls_time 2 -hls_list_size 6 -hls_flags delete_segments+append_list /var/www/hls/index.m3u8
```

其他工具：**Shaka Packager**、**Bento4**、**GPAC（MP4Box）**、**Nginx-RTMP / SRS /
MediaMTX / Wowza / AWS MediaLive / 云直播**；播放器：**hls.js、dash.js、Shaka
Player、Video.js、ExoPlayer（Android）、AVPlayer（iOS）**。

## CDN 与 HTTP 配置要点

``` nginx
location /hls/ {
    root /var/www;
    types { application/vnd.apple.mpegurl m3u8; video/mp2t ts; video/mp4 m4s mp4; application/dash+xml mpd; }
    add_header Cache-Control "public, max-age=3600";             # 分片内容不变，可长缓存
    location ~ \.m3u8$ { add_header Cache-Control "no-cache, max-age=1"; }     # 直播清单要短缓存（1 s 或不缓存）
    add_header Access-Control-Allow-Origin *;                    # 跨域播放，见 [CORS]
}
```

  - **清单与分片的缓存策略不同**：清单（直播）短 TTL，分片可长 TTL；
  - 开启 **CORS**（`Access-Control-Allow-Origin`、`Range`）；
  - 使用 **HTTP/2 / HTTP/3**；
  - **回源保护**：热门直播时 CDN 回源合并（request collapsing），避免回源被打爆，见 [缓存与
    CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)；
  - **鉴权**：URL 签名 / Token（带过期时间），防盗链；
  - 监控：**起播时间、卡顿率、平均码率、切换次数、错误率**（QoE 指标）。

## 常见问题

1.  **播放卡顿 / 频繁缓冲**：分片过大或码率档位过高、CDN 回源慢、网络波动；调整 ABR 与缓冲；
2.  **直播延迟太高**：分片太长 / 缓冲片数多；采用低延迟模式；
3.  **播放器无法播放**：MIME 类型错误、CORS、编码格式不兼容（H.265 / AV1 在部分浏览器不支持）、`CODECS`
    声明与实际不符；
4.  **时间戳不连续 / 花屏**：分片边界不在关键帧，要保证 **每片以 IDR 开头**（`-force_key_frames
    "expr:gte(t,n_forced*4)"`、`-g`）；
5.  **清单更新不及时**：CDN 缓存了直播清单；
6.  **DRM 播放失败**：License 服务器、证书、CENC 配置；
7.  **码率档位设计**：相邻档位比例约 1.5–2 倍，且保证对齐关键帧，使切换平滑。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「12
实时与流媒体」章节。

## 相关文章

  - [RTMP](https://junxnone.github.io/xwiki/#/0710_Network_RTMP)
  - [缓存与 CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)
  - [视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)

## Reference

  - [RFC 8216 - HTTP Live
    Streaming](https://www.rfc-editor.org/rfc/rfc8216)
  - [HLS Authoring Specification for Apple
    Devices](https://developer.apple.com/documentation/http-live-streaming/hls-authoring-specification-for-apple-devices)
  - [ISO/IEC 23009-1 MPEG-DASH](https://www.iso.org/standard/79329.html)
  - [DASH-IF Guidelines](https://dashif.org/guidelines/)
  - [hls.js](https://github.com/video-dev/hls.js) / [Shaka
    Player](https://github.com/shaka-project/shaka-player)
