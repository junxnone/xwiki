-----

| Title     | Hardware GPU iGPU iGPU                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-02-26T08:52:22Z`                               |
| Updated @ | `2026-11-29T15:41:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/317) |

-----

# Intel iGPU

  - Integrated Graphics Processing Unit - 集成内置 GPU - 核显
  - 主打低功耗、低成本、高集成度，是轻薄本、办公机、迷你主机的标配，近年性能大幅提升，可覆盖办公、视频、轻度游戏与 AI 推理。
  - 无独立显存，共享系统内存；功耗低（几瓦～几十瓦）、成本低、散热简单；性能低于同代独显，但满足日常与轻创作。
  - **优势**：
      - 整机更轻薄、续航更长（笔记本）
      - 无独显故障风险，可作为备用显示输出
      - 视频编解码（Quick Sync）、AI 推理效率高
      - 无需额外购买显卡，降低装机成本

## 核显与独显的关键差异

| 维度        | 核显（iGPU）                 | 独显（dGPU）       |
| --------- | ------------------------ | -------------- |
| **显存**    | **与 CPU 共享系统内存**（统一内存）   | 独立显存（GDDR/HBM） |
| **带宽**    | 受限于系统内存带宽（如双通道 DDR5）     | 显存带宽高一个量级      |
| **数据传输**  | CPU 与 GPU **零拷贝共享**同一块内存 | 需要经 PCIe 传输    |
| **功耗与散热** | 与 CPU 共享功耗预算与散热          | 独立供电与散热        |
| **性能上限**  | 受带宽、功耗限制                 | 高              |

表中三列：「维度」，核显与独显各自的特点。**核显性能高度依赖内存配置**：同一颗芯片，**双通道比单通道**、**高频内存比低频内存**的
GPU 与 AI
推理性能都可能有明显差距，见《[DDR](/0372_Hardware_Memory_DDR)》《[内存带宽](/0373_Hardware_Memory_Bandwidth)》。

核显的 AI 推理上限也可按带宽估算（Decode 类负载），见《[LLM
推理基准](/0449_Hardware_Perf_LLMBench)》。

## 主流架构与型号（按代）

| CPU 代次  | 核显架构     | 代表型号          | EU / 核心数 | 频率 (GHz) | 关键技术              | 性能定位            |
| ------- | -------- | ------------- | -------- | -------- | ----------------- | --------------- |
| 2–3 代   | Gen6/7   | HD 3000/4000  | 12/16    | 1.0–1.1  | Quick Sync、DX11   | 基础办公 / 4K 30Hz  |
| 4 代     | Gen7.5   | Iris Pro 5200 | 40+eDRAM | 1.2      | Iris 高端线、eDRAM    | 接近入门独显          |
| 6–7 代   | Gen9     | UHD 630       | 24       | 1.1–1.2  | HEVC 硬解、HDMI 2.0  | 办公 / 4K / 轻度网游  |
| 8–10 代  | Gen9.5   | UHD 630       | 24       | 1.2      | 稳定 4K@60、VP9      | 纯办公 / 家用        |
| 11 代    | Xe-LP    | Iris Xe 96EU  | 96       | 1.35     | AV1、XMX、DX12U     | 轻薄本主力、接近 MX350  |
| 12–14 代 | Gen12 LP | UHD 770       | 32       | 1.5      | 多屏、AV1、AI         | 桌面主流、办公 / 轻度娱乐  |
| Ultra 2 | Xe2      | Arc 140V      | 8 Xe2    | 2.0      | 光追、XeSS 2         | 接近 GTX 1650     |
| Ultra 3 | Xe3P     | Arc B390      | 12 Xe3   | 2.2–2.4  | 光追、MFG、120TOPS AI | 接近 RTX 4050 移动版 |

表中各列：「CPU 代次」是对应的处理器世代；「核显架构」是 GPU 微架构代号；「EU/核心数」是执行单元或 Xe
核心数，**数量越多并行度越高**；「性能定位」是粗略对标。**该表为概览，具体型号的核心数、频率与特性（如
XMX、AV1）请以 Intel 官方规格为准**，架构细节见《[Intel
Xe](/0394_Hardware_GPU_iGPU_Xe)》《[iGPU
架构](/0225_Hardware_GPU_iGPU_Arch)》。

## 核显能做什么

| 用途          | 使用方式                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------ |
| **显示输出**    | 笔记本显示，桌面机在无独显时输出                                                                           |
| **视频编解码**   | Quick Sync 硬件编解码（H.264/HEVC/AV1 等），省 CPU 且低功耗，见《[媒体引擎](/0440_Hardware_GPU_MediaEngine)》    |
| **AI 推理**   | 通过 OpenVINO、oneAPI/Level Zero 在 GPU 上运行，见《[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)》 |
| **轻度图形与游戏** | DirectX/Vulkan，见《[Vulkan](/0396_Hardware_GPU_Vulkan)》                                      |
| **计算加速**    | OpenCL / SYCL                                                                              |
| **与独显配合**   | 笔记本混合显卡（核显出图、独显渲染），也可保留核显做编解码                                                              |

表中两列：「用途」，「使用方式」。

## 查看与监测

``` bash
lspci | grep -i -E "vga|display"        # 识别核显
sudo intel_gpu_top                      # 引擎利用率，见 intel-gpu-tools
xpu-smi discovery                       # 设备信息（若已安装）
```

驱动与软件栈见《[iGPU
Drivers](/0244_Hardware_GPU_iGPU_Drivers)》，监测工具见《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。BIOS
里的 Resizable BAR 等设置见《[Resizable
BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》，数据中心 GPU 见《[Data Center
GPUs](/0223_Hardware_GPU_iGPU_dGPU)》。
