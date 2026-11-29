-----

| Title     | Hardware GPU MediaEngine                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:32Z`                               |
| Updated @ | `2026-11-29T15:32:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/440) |

-----

# GPU 媒体引擎

视频编解码（H.264、HEVC、AV1 等）是计算量极大的任务：**4K 60 fps 的软件编码可以吃满一个高端 CPU**。现代 GPU
里有**专用的固定功能硬件**——**媒体引擎（Media
Engine）**，专门做视频编码、解码、缩放、色彩转换，**速度快、功耗低，而且不占用
GPU 的计算核心**。各家厂商的叫法不同：NVIDIA 的 **NVENC / NVDEC**、Intel 的 **Quick
Sync（QSV）**、AMD 的 **VCN（Video Core Next）**、Apple 的 **Media
Engine**。视频的基础概念见 [Video
视频](https://junxnone.github.io/aiwiki/#/0036_Media_Video)、[Video
Codec](https://junxnone.github.io/aiwiki/#/0770_Media_Video_Codec)、[Video
HWCodec](https://junxnone.github.io/aiwiki/#/0772_Media_Video_HWCodec)。

## 为什么用专用硬件

| 对比        | 软件编解码（CPU）               | 通用 GPU 计算（CUDA 核心）          | **专用媒体引擎**                    |
| --------- | ------------------------ | --------------------------- | ----------------------------- |
| 速度        | 慢，吃满多核                   | 编解码算法分支多、依赖强，**不适合 GPU 并行** | **快**，实时倍速（一块卡可同时处理数十路 1080p） |
| 功耗        | 高                        | 较高                          | **极低**                        |
| 对其他任务的影响  | 占用 CPU                   | 占用算力                        | **几乎不占用 CPU 与 GPU 计算资源**      |
| 压缩质量（同码率） | **最好**（x264 / x265 慢速预设） | \-                          | 稍逊，近年差距缩小                     |
| 灵活性       | 参数丰富，新编码器可升级             | \-                          | 固定功能，**支持的编码格式与参数由硬件决定**      |

表中四列：「对比」是项目，后三列是三种实现方式。**视频编码的算法（运动估计、熵编码）有很强的串行依赖**，并不适合通用 GPU
并行，所以厂商做成专用硬件，见《[GPU 与 CPU
的区别](/0389_Hardware_GPU_VsCPU)》中"控制流规整才适合 GPU"的讨论。

## 各厂商的媒体引擎

| 厂商         | 名称                                                                        | 位置                  | 说明                                                                             |
| ---------- | ------------------------------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------ |
| **NVIDIA** | **NVENC**（编码）、**NVDEC**（解码）、OFA（光流加速器）                                    | GPU 内的独立引擎          | 每代更新，较新的显卡有多个 NVENC；数据中心卡 H100 有多个 NVDEC，**无 NVENC（A100 / H100 的部分型号）**，需看具体型号 |
| **Intel**  | **Quick Sync Video（QSV）**，Xe 架构里的 **Media Engine（VDBOX 视频盒、VEBOX 视频增强盒）** | **集成显卡与独立显卡 Arc** 内 | Arc 显卡的 AV1 硬件编码是亮点；集成显卡人人都有，**服务器 Xeon 的 iGPU 型号用于转码**                        |
| **AMD**    | **VCN（Video Core Next）**                                                  | GPU 内               | 新一代支持 AV1 编码                                                                   |
| **Apple**  | **Media Engine**（含 ProRes 加速）                                             | M 系列 SoC 内          | Pro / Max / Ultra 版本有多个引擎                                                      |
| 高通、联发科等    | 移动 SoC 视频编解码单元                                                            | SoC                 | 手机拍摄与播放                                                                        |

表中四列：「厂商」是公司，「名称」是技术名，「位置」是所在，「说明」是特点。具体型号的编码格式支持（H.264 / HEVC / VP9 /
AV1，10 位、4:4:4 等）和并发路数，**请查官方的"视频编解码支持矩阵"**。

## 格式支持的大致演进

| 编码格式         | 硬件解码                                                         | 硬件编码                                                      |
| ------------ | ------------------------------------------------------------ | --------------------------------------------------------- |
| H.264 / AVC  | 几乎所有 GPU                                                     | 几乎所有 GPU                                                  |
| H.265 / HEVC | 2015 年后的 GPU 大多支持（含 10 位）                                    | 同上                                                        |
| VP9          | 较广泛支持解码                                                      | 编码支持有限                                                    |
| **AV1**      | 较新 GPU（NVIDIA RTX 30 / Intel 11 代 Xe / AMD RDNA 2 起）支持**解码** | **较新**的 GPU（NVIDIA RTX 40、Intel Arc、AMD RDNA 3 起）支持**编码** |
| VVC（H.266）   | 极少                                                           | 极少                                                        |

表中三列：「编码格式」是名称，「硬件解码」「硬件编码」是支持情况。数据取自公开资料，以具体型号为准。

## 软件接口

``` mermaid
flowchart TB
    APP["应用：FFmpeg · GStreamer · OBS · 播放器 · 云转码服务"] --> API["硬件加速 API"]
    API --> NV["NVIDIA：NVENC / NVDEC SDK（Video Codec SDK）、CUDA"]
    API --> VAAPI["Linux：VA-API（Intel / AMD）"]
    API --> ONEVPL["Intel：oneVPL / Media SDK（QSV）"]
    API --> VT["macOS：VideoToolbox"]
    API --> MF["Windows：Media Foundation · DXVA · D3D12 Video"]
    API --> VK["跨平台：Vulkan Video"]
    NV --> HW["GPU 媒体引擎"]
    VAAPI --> HW
    ONEVPL --> HW
    VT --> HW
    MF --> HW
    VK --> HW
```

图中：

  - 应用通过各平台的**硬件加速 API** 使用媒体引擎，这些 API 直接对应厂商驱动。
  - **VA-API** 是 Linux 上 Intel 与 AMD 的主要接口；**NVENC / NVDEC** 是 NVIDIA
    专用；**VideoToolbox** 用于 macOS；**Vulkan Video** 是跨平台的新标准。
  - **FFmpeg、GStreamer** 封装了这些 API，用户一般通过它们的编码器名使用，见
    [FFmpeg](https://junxnone.github.io/aiwiki/#/0774_Media_Tools_FFmpeg)、[GStreamer](https://junxnone.github.io/aiwiki/#/0109_Media_Tools_GStreamer)。

## FFmpeg 使用示例

``` bash
# NVIDIA：硬件解码 + 硬件编码，数据全程留在 GPU（零拷贝）
ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i in.mp4 \
       -c:v h264_nvenc -preset p4 -b:v 8M out.mp4

# Intel Quick Sync（QSV）
ffmpeg -hwaccel qsv -c:v h264_qsv -i in.mp4 -c:v hevc_qsv -global_quality 25 out.mp4

# Linux VA-API（Intel / AMD）
ffmpeg -hwaccel vaapi -hwaccel_device /dev/dri/renderD128 -hwaccel_output_format vaapi \
       -i in.mp4 -vf 'scale_vaapi=w=1280:h=720' -c:v h264_vaapi -b:v 4M out.mp4

# macOS VideoToolbox
ffmpeg -i in.mp4 -c:v hevc_videotoolbox -b:v 6M out.mp4

# 查看可用的硬件加速与编码器
ffmpeg -hwaccels
ffmpeg -encoders | grep -E "nvenc|qsv|vaapi|videotoolbox|amf"
```

关键概念：

| 概念                                         | 说明                                          |
| ------------------------------------------ | ------------------------------------------- |
| **`-hwaccel`**                             | 硬件**解码**加速                                  |
| **`-c:v xxx_nvenc` / `_qsv` / `_vaapi`**   | 硬件**编码器**                                   |
| **`-hwaccel_output_format`**               | 解码后的帧**留在显存**（如 `cuda`、`vaapi`），避免回到系统内存    |
| **`scale_cuda`、`scale_vaapi`、`scale_qsv`** | 在 GPU 上缩放，**整条流水线（解码 → 缩放 → 编码）全在 GPU 内完成** |

**零拷贝流水线**是性能的关键：如果解码出来的帧先拷回 CPU 内存、缩放后再送回 GPU 编码，**PCIe
拷贝会成为瓶颈**，见《[GPU 与 CPU
的区别](/0389_Hardware_GPU_VsCPU)》《[PCIe 基础](/0342_Hardware_PCIe)》。

## GStreamer 对应

``` bash
# NVIDIA
gst-launch-1.0 filesrc location=in.mp4 ! qtdemux ! h264parse ! nvh264dec ! nvh264enc ! h264parse ! mp4mux ! filesink location=out.mp4
# VA-API
gst-launch-1.0 filesrc location=in.mp4 ! qtdemux ! h264parse ! vah264dec ! vah264enc ! h264parse ! mp4mux ! filesink location=out.mp4
```

## 质量、码率与速度

| 方面             | 说明                                                                            |
| -------------- | ----------------------------------------------------------------------------- |
| **同码率的画质**     | 硬件编码器在**相同码率下画质通常略逊于 x264 / x265 的慢速预设**；较新的引擎（如 NVENC 第 7 代、Arc 的 AV1）已经相当接近 |
| **预设（preset）** | NVENC `p1`（最快）\~ `p7`（质量最好）；QSV `veryfast` \~ `veryslow`；预设越慢质量越好、吞吐越低        |
| **速率控制**       | CBR / VBR / CQP（恒定量化）/ **CQ（恒定质量）**；直播用 CBR，离线转码用 CQ / VBR                    |
| **GOP 与 B 帧**  | 影响压缩率与延迟；低延迟直播关闭 B 帧                                                          |
| **并发路数**       | 引擎吞吐有限，**一块卡可以同时转码的路数**取决于分辨率、格式、预设                                           |
| **画质评估**       | 用 PSNR、SSIM、VMAF 对比，**不要只看码率**                                                |

表中两列：「方面」是项目，「说明」是内容。**离线归档追求画质与体积用 CPU（x265）；直播、实时、大规模转码用硬件编码**。

## 容量与监控

``` bash
# NVIDIA：编码 / 解码引擎利用率（enc / dec 列），以及会话数
nvidia-smi dmon -s u
nvidia-smi encodersessions

# Intel：各引擎使用率（Video、VideoEnhance 引擎）
sudo intel_gpu_top

# VA-API：查询支持的编码 profile / entrypoint
vainfo
```

  - 媒体引擎的利用率与 GPU 的计算利用率是**分开的**；GPU-Util
    低但编码引擎满，说明瓶颈在媒体引擎，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》。
  - NVIDIA 消费级驱动曾**限制同时编码的会话数**（不同版本不同），数据中心 / 专业卡无此限制，**做大规模转码前要核对**。
  - 服务器规模的转码，常选**集成显卡的 Xeon 或专用的转码卡**（如 Intel Data Center GPU Flex
    系列），**每路成本与功耗更低**。

## 典型应用

| 应用        | 用到的引擎       | 说明                                                                                                |
| --------- | ----------- | ------------------------------------------------------------------------------------------------- |
| 直播推流（OBS） | 硬件编码        | 低延迟、低 CPU 占用，游戏时不卡                                                                                |
| 视频会议      | 编码与解码       | 摄像头采集 + 编码上传，播放端解码                                                                                |
| 视频点播转码    | 编码（多码率）     | 一路源转成多个分辨率                                                                                        |
| 监控与安防     | 多路解码        | 数十路摄像头同时解码                                                                                        |
| AI 视频分析   | **解码 → 推理** | 解码出的帧**直接留在显存**喂给模型，见 [OpenVINO](https://junxnone.github.io/aiwiki/#/0185_Tools_OV) 的 GPU 与视频解码结合 |
| 云游戏       | 低延迟编码       | 渲染结果实时编码推流                                                                                        |
| 视频编辑      | 解码预览、编码导出   | 加速时间线与导出                                                                                          |

表中三列：「应用」是场景，「用到的引擎」是使用的硬件，「说明」是特点。

## 常见问题

| 问题                               | 可能原因                            | 处理                                                      |
| -------------------------------- | ------------------------------- | ------------------------------------------------------- |
| FFmpeg 找不到硬件编码器                  | FFmpeg 未编译对应支持；驱动 / 运行库未安装      | 用带硬件支持的构建；安装 NVENC / VA-API / oneVPL 运行时                |
| 提示格式或分辨率不支持                      | 硬件不支持该 profile（如 4:4:4、10 位、8K） | 查支持矩阵，改用软件编码                                            |
| 硬件解码后性能反而差                       | 帧在 CPU 与 GPU 间来回拷贝              | 使用 `-hwaccel_output_format` 与 GPU 滤镜，保持零拷贝              |
| 画质差、有色块                          | 码率太低、预设太快、速率控制不当                | 提高码率 / 用 CQ 模式 / 选更慢预设                                  |
| 并发路数上不去                          | 引擎吞吐饱和、PCIe 带宽、显存               | 多卡 / 换更多引擎的型号；降低分辨率与预设                                  |
| Linux 无法访问 `/dev/dri/renderD128` | 用户不在 `render` / `video` 组       | 加入用户组，见《[Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》 |

表中三列：「问题」是症状，「可能原因」是根源，「处理」是做法。

## Reference

  - [NVIDIA Video Codec
    SDK](https://developer.nvidia.com/video-codec-sdk)
  - [Video Acceleration API (VA-API)](https://github.com/intel/libva)
  - [Intel
    oneVPL](https://www.intel.com/content/www/us/en/developer/articles/tool/oneapi-standalone-components.html)
  - [FFmpeg Hardware
    Acceleration](https://trac.ffmpeg.org/wiki/HWAccelIntro)
  - [Video Core Next -
    Wikipedia](https://en.wikipedia.org/wiki/Video_Core_Next)
