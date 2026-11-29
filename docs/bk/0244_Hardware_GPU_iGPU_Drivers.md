-----

| Title     | Hardware GPU iGPU Drivers                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-05-25T13:11:35Z`                               |
| Updated @ | `2026-11-29T15:41:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/244) |

-----

# iGPU Drivers

Intel GPU 在 Linux 下的软件栈由**内核驱动 + 用户态驱动/运行时 + 编译器 +
工具库**组成。应用（OpenGL/Vulkan/OpenCL/oneAPI/视频编解码）通过不同的用户态组件，最终经内核驱动与
GPU 交互。理解各组件的职责，有助于**安装、排查"GPU 不可用"或"硬件编解码不工作"** 等问题。架构见《[Intel
Xe](/0394_Hardware_GPU_iGPU_Xe)》，计算接口见《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。

## 软件栈分层

``` mermaid
flowchart TB
    APP["应用<br/>浏览器 · FFmpeg · PyTorch · OpenVINO"] --> API["API 与用户态驱动"]
    API --> GFX["图形：Mesa (OpenGL/Vulkan)"]
    API --> CMP["计算：Compute Runtime (OpenCL / Level Zero)"]
    API --> MED["媒体：Media Driver (VA-API) / oneVPL"]
    CMP --> IGC["Intel Graphics Compiler (IGC)<br/>把 SPIR-V/OpenCL C 编译成 GPU 指令"]
    GFX --> KMD["内核驱动：i915 / xe<br/>(DRM 子系统)"]
    CMP --> KMD
    MED --> KMD
    KMD --> HW["Intel GPU 硬件 + GuC/HuC 固件"]
```

图中：

  - 应用通过三条主要路径使用 GPU：**图形（Mesa）、计算（Compute Runtime）、媒体（Media Driver）**；
  - 计算路径依赖 **IGC 编译器**把内核代码编译成 GPU 机器码；
  - 三条路径最终都进入**内核驱动（i915 或较新的 xe）**，由内核管理内存、调度和电源，并加载 **GuC/HuC 固件**；
  - 因此排查时要分层：内核驱动是否加载 → 用户态库是否安装 → 应用是否选对了设备。

## 组件列表

  - [Compute Runtime](https://github.com/intel/compute-runtime) — OpenCL
    与 Level Zero 的运行时（计算）
  - [Media Driver](https://github.com/intel/media-driver) — VA-API
    媒体驱动（视频编解码，iHD）
  - [Media SDK](https://github.com/Intel-Media-SDK/MediaSDK) (no longer
    under development) — 旧版媒体 SDK，已被 oneVPL 取代
  - [Intel Graphics
    Compiler](https://github.com/intel/intel-graphics-compiler) — GPU
    编译器（IGC）
  - [Mesa](https://github.com/intel-gpu/Mesa) — OpenGL/Vulkan 开源驱动
  - [opencl\_clang](https://github.com/intel/opencl-clang) — OpenCL C 前端
  - [vc-intrinsics](https://github.com/intel/vc-intrinsics) — Vector
    Compute 内建函数
  - [intel-onevpl](https://github.com/oneapi-src/oneVPL-intel-gpu) —
    oneVPL 的 Intel GPU 实现
  - [vpl\_dispatcher](https://github.com/oneapi-src/oneVPL) — oneVPL 调度器
  - [cm\_clang](https://github.com/intel/cm-compiler) — C for
    Metal（CM）编译器
  - [gmmlib](https://github.com/intel/gmmlib/) — 图形内存管理库
  - [Level Zero](https://github.com/oneapi-src/level-zero/) — 底层计算接口
  - [libva](https://github.com/intel/libva/) — VA-API 接口库
  - [ME TEE Library](https://github.com/intel/metee/) — 与 Intel ME 通信的库
  - [Metrics Discovery](https://github.com/intel/metrics-discovery/) —
    性能指标发现与采集库

## 各组件职责

| 类别     | 组件                                        | 作用                                                                                                                                |
| ------ | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **内核** | i915 / xe（DRM 驱动，随内核发布）                   | 设备初始化、显存管理、命令提交、调度、电源管理、固件加载                                                                                                      |
| **图形** | Mesa（iris/anv）                            | OpenGL / Vulkan                                                                                                                   |
| **计算** | Compute Runtime + IGC + Level Zero Loader | OpenCL、Level Zero、oneAPI/SYCL 的后端                                                                                                 |
| **媒体** | Media Driver（iHD）、libva、oneVPL            | 视频硬件编解码与处理，见《[媒体引擎](/0440_Hardware_GPU_MediaEngine)》                                                                              |
| **内存** | gmmlib                                    | 用户态的 GPU 内存布局管理                                                                                                                   |
| **工具** | Metrics Discovery、intel-gpu-tools、xpu-smi | 指标采集与监控，见《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》《[XPUManager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》 |

表中三列：「类别」，「组件」，「作用」。

## 常用检查命令

``` bash
lspci -k | grep -A3 -i "vga\|display"      # 设备及使用的内核驱动
ls /dev/dri/                               # DRM 设备节点 card* / renderD*
dmesg | grep -i -E "i915|xe |drm|guc|huc"  # 驱动与固件加载信息
vainfo                                     # VA-API 支持的编解码档次
clinfo -l                                  # OpenCL 平台与设备
sycl-ls                                    # oneAPI/SYCL 可见设备（需安装 oneAPI）
```

常见问题：

  - **没有 `/dev/dri/renderD*`**：内核驱动没加载，或内核版本太旧不支持该 GPU；
  - **`vainfo` 报错**：未安装 Media Driver（`intel-media-va-driver`）或用户不在
    `render`/`video` 组；
  - **`clinfo` 看不到 GPU**：未安装 Compute Runtime（`intel-opencl-icd`）或 Level
    Zero 组件；
  - **新一代硬件早期**：需要较新的内核和 Mesa/Compute Runtime
    版本，旧发行版仓库可能不足，应使用官方安装文档中的软件源。

## Arch

下面两张图是驱动与软件栈的架构示意。

![image](media/e08ce0e5cfbed24cdeb7381d4fa9f6cc6b48dafa.png)
![image](media/5c18eb1c81ccd796a920ed33d38f9707d2c2bd93.png)

## Reference

  - [Intel GPU driver
    installation](https://dgpu-docs.intel.com/driver/installation.html)
