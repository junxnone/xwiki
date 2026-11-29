-----

| Title     | Hardware GPU iGPU Xe                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:24Z`                               |
| Updated @ | `2026-11-29T12:03:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/394) |

-----

# Xe 核与 XMX

**Xe 是 Intel 新一代 GPU 架构的统称**（取代之前的 Gen 系列命名），覆盖集成显卡、独立显卡 Arc 系列和数据中心
GPU。Xe 架构的核心计算单元叫 **Xe 核（Xe-core）**，里面除了通用的向量引擎，还有专门做矩阵乘加的 **XMX（Xe
Matrix eXtensions）** 引擎，用于加速 AI 计算。之前 Gen 系列的 Slice / SubSlice / EU
结构见《[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)》，产品系列见《[Intel
GPU 概览](/0005_Hardware_GPU_iGPU)》《[Intel GPU
列表](/0224_Hardware_GPU_iGPU_table)》。

## Xe 架构家族

| 架构     | 英文代号                       | 面向                 | 代表产品                                   |
| ------ | -------------------------- | ------------------ | -------------------------------------- |
| Xe-LP  | Low Power                  | 集成显卡、入门独显          | Tiger Lake / Alder Lake 的 iGPU、DG1     |
| Xe-HPG | High Performance Gaming    | 游戏与创作独显            | Arc A 系列（Alchemist）                    |
| Xe-HPC | High Performance Computing | 数据中心、HPC、AI        | Ponte Vecchio（Data Center GPU Max 系列）  |
| Xe-LPG | LP Graphics                | 新一代集成显卡（基于 HPG 技术） | Meteor Lake 的 Arc iGPU                 |
| Xe2    | \-                         | 新一代，面向 LP 与 HPG    | Lunar Lake 的 iGPU、Arc B 系列（Battlemage） |

表中四列：「架构」是名称，「英文代号」是含义，「面向」是定位，「代表产品」是典型产品。同一系列（Xe）下，不同产品针对不同场景裁剪，具体规格以官方资料为准。**EU
在 Xe 中被重新命名为"向量引擎（Vector Engine，XVE）"**，Xe 核由这些引擎和其他单元组成。

## Xe 核的组成

``` mermaid
flowchart TB
    subgraph XC["Xe 核（Xe-core）"]
        direction TB
        VE["向量引擎 XVE × N<br/>通用 FP32 / INT 运算"]
        XMX["矩阵引擎 XMX × N<br/>矩阵乘加，AI 加速"]
        L1["L1 缓存 / 共享本地内存 SLM"]
        TH["线程调度与指令缓存"]
    end
    VE --- L1
    XMX --- L1
    TH --- VE
    TH --- XMX
    XC --> RT["光线追踪单元 RTU（与 Xe 核配对）"]
    XC --> L2["L2 缓存（全 GPU 共享）"]
```

图中：

  - **向量引擎（XVE）**：负责通用的向量浮点和整数运算，相当于传统 GPU 的 SIMD 计算通道；以前叫 EU。
  - **XMX 引擎**：专用的矩阵乘加硬件，与向量引擎**一一配对**，用来加速 INT8、FP16、BF16 等低精度的矩阵运算。
  - **L1 缓存 / SLM**：Xe
    核内的片上存储，一部分作为缓存，一部分作为\*\*共享本地内存（SLM）\*\*由程序显式管理，见《[显存与带宽](/0391_Hardware_GPU_Memory)》。
  - **线程调度**：每个 Xe 核同时驻留多个硬件线程，用线程切换隐藏延迟，见《[SIMT
    执行模型](/0390_Hardware_GPU_SIMT)》。
  - 光线追踪单元（RTU）、L2 缓存位于 Xe 核之外，**由多个 Xe 核共享**。

## 规格示例

下表给出几代典型配置，**数值为公开资料中的大致规格，具体 SKU 会有不同**：

| 架构 / 产品                      | 每 Xe 核的向量引擎数 | 每 Xe 核的 XMX 引擎数            | 向量引擎宽度 |
| ---------------------------- | ------------ | -------------------------- | ------ |
| Xe-HPG（Alchemist，Arc A770 等） | 16           | 16                         | 256 位  |
| Xe-LPG（Meteor Lake Arc iGPU） | 16           | **无 XMX**（用 DP4a 指令做低精度点积） | 256 位  |
| Xe2（Lunar Lake、Battlemage）   | 8            | 8                          | 512 位  |

表中各列：「架构 / 产品」是代号，「向量引擎数」「XMX 引擎数」是每个 Xe 核内的数量，「向量引擎宽度」是每个引擎的 SIMD
宽度。**不是所有 Xe 产品都带 XMX**：Xe-LP 与 Meteor Lake 的 Xe-LPG 集成显卡没有，Arc
独显（Xe-HPG）和 Xe2 起的集成显卡才有；**Xe2 的 Xe 核减少了引擎数量，但每个引擎更宽**，效率更高。

GPU 总的向量引擎数：

$$ N\_{\\text{XVE}} = N\_{\\text{Xe-core}} \\times n\_{\\text{XVE/core}}
$$

其中：

  - $N\_{\\text{XVE}}$：整个 GPU 的向量引擎总数
  - $N\_{\\text{Xe-core}}$：Xe 核的数量
  - $n\_{\\text{XVE/core}}$：每个 Xe 核内的向量引擎数

例如 Arc A770 有 32 个 Xe 核，每核 16 个向量引擎：$32 \\times 16 = 512$ 个向量引擎（旧术语称 512
个 EU）。

## 通用算力的计算

向量引擎的 FP32 峰值：

$$ \\text{FLOPS}*{\\text{FP32}} = N*{\\text{XVE}} \\times L \\times 2
\\times f $$

其中：

  - $L$：每个向量引擎每周期可并行处理的 FP32 元素数（256 位引擎为 8，512 位引擎为 16）
  - $2$：融合乘加算两次运算，见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》
  - $f$：GPU 运行频率

例如 512 个 256 位向量引擎、2.1 GHz：$512 \\times 8 \\times 2 \\times 2.1 \\times
10^9 \\approx 17.2$ TFLOPS，与 Arc A770 官方标称的约 19.7 TFLOPS 量级一致（官方按更高的
Boost 频率计算）。

## XMX：矩阵引擎

**XMX（Xe Matrix eXtensions）** 是 Xe 核里的**脉动阵列**矩阵引擎，用一条矩阵指令（`DPAS`，Dot
Product Accumulate Systolic）完成一个小矩阵块的乘加，类似 NVIDIA 的 Tensor Core、Intel
CPU 的 AMX：

$$ C ;{+}{=}; A \\times B $$

其中：

  - $C$：累加矩阵，保存在寄存器里，元素是 FP32 或 INT32
  - $A, B$：输入的小矩阵块，元素是 FP16、BF16、INT8 等低精度格式
  - 一条 `DPAS` 指令处理固定形状的块（具体形状随代际和数据类型而异）

| 特点       | 说明                                                                       |
| -------- | ------------------------------------------------------------------------ |
| 数据类型     | FP16、BF16、INT8，较新的代际还支持 INT4、INT2、TF32 / FP8 等（以产品规格为准）                  |
| 对 AI 的意义 | 矩阵乘是 Transformer、卷积的核心，XMX 把这类运算的峰值吞吐提高数倍到十倍以上                           |
| 与向量引擎的关系 | 向量引擎做通用运算，XMX 做矩阵运算，两者可以**同时工作**                                         |
| 软件使用     | 通过 oneDNN、OpenVINO、PyTorch XPU、IPEX 等库自动使用，也可用 SYCL 的 joint\_matrix 扩展编程 |

表中两列：「特点」是方面，「说明」是内容。XMX 的算力以 TOPS 衡量，见《[GPU
Metrics](/0280_Hardware_GPU_Metrics)》；低精度数据格式见《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》《[INT8
与量化](/0353_Hardware_Precision_INT8)》。

``` python
# OpenVINO：把模型编译到 GPU（自动使用 XMX 加速 FP16/INT8）
import openvino as ov
core = ov.Core()
print(core.available_devices)                 # 包含 'GPU'
compiled = core.compile_model("model.xml", "GPU")
```

对比 CPU 与 NPU：大模型推理可以选
GPU（XMX，吞吐高）、NPU（低功耗，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》）或
CPU（AMX，见《[AMX](/0384_Hardware_SIMD_AMX)》）。

## 在系统中查看

``` bash
sudo intel_gpu_top                       # 实时利用率，可以看到向量引擎、拷贝、视频引擎等
clinfo | grep -E "Device Name|Max compute units|Max clock"   # OpenCL 视角：计算单元数
sycl-ls                                  # 列出 SYCL / Level Zero 设备
lspci -nn | grep -i -E "VGA|Display"     # 设备 ID
```

  - `clinfo` 里的 `Max compute units` 对于 Intel GPU 通常等于**向量引擎（EU）总数**。
  - 设备 ID 可对应到《[Intel GPU 列表](/0224_Hardware_GPU_iGPU_table)》中的具体型号。
  - 工具介绍见《[GPU
    工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。

## 软件栈

| 层      | 说明                                                                                                                                             |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 驱动     | Linux 的 `i915` / `xe` 内核驱动，见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》                                                                            |
| 底层 API | **Level Zero**，见《[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)》                                                                              |
| 编程模型   | SYCL / DPC++、OpenCL、oneAPI，见 [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[DPC++](https://junxnone.github.io/opt/#/0026_PARA_DPCPP) |
| 库与框架   | oneDNN、oneMKL、OpenVINO、PyTorch（XPU 后端）、IPEX                                                                                                    |
| 图形     | Vulkan、DirectX、OpenGL；也可用 Vulkan 做通用计算，见《[Vulkan Compute](/0396_Hardware_GPU_Vulkan)》                                                          |

表中两列：「层」是软件层次，「说明」是内容。

## 相关文章

  - 内存与带宽见《[显存与带宽](/0391_Hardware_GPU_Memory)》。
  - Resizable BAR 对 Arc 的影响见《[Resizable
    BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》。
  - 常见问题见《[Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》。

## Reference

  - [Intel Xe - Wikipedia](https://en.wikipedia.org/wiki/Intel_Xe)
  - [Intel Arc A-Series Graphics -
    Intel](https://www.intel.com/content/www/us/en/products/docs/discrete-gpus/arc/desktop/a-series/overview.html)
  - [Intel oneAPI GPU Optimization
    Guide](https://www.intel.com/content/www/us/en/docs/oneapi/optimization-guide-gpu/current/overview.html)
  - [WikiChip:
    Xe](https://en.wikichip.org/wiki/intel/microarchitectures/xe)
