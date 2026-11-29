-----

| Title     | Hardware GPU NVIDIA                                |
| --------- | -------------------------------------------------- |
| Created @ | `2021-11-18T03:16:23Z`                             |
| Updated @ | `2026-11-29T12:03:36Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/6) |

-----

# NVIDIA GPU

NVIDIA 是独立 GPU 与 AI 加速器的主要厂商。下面这些术语是理解 NVIDIA GPU 架构图和规格表的基础：

  - GPC - `Graphics Processing Clusters` - 图形处理簇
  - TPC - `Texture Processing Clusters` - 纹理处理簇
  - SM - `Stream Multiprocessors` - 流多处理器
  - HBM2 - `High Bandwidth Memory Gen 2` - 高带宽存储器二代
  - SIMT - `Single-Instruction Multiple-Thread`
  - CUDA Core
  - Tensor Core

## 层次结构

``` mermaid
flowchart TB
    GPU["整块 GPU"] --> GPC0["GPC 0"]
    GPU --> GPC1["GPC 1 ..."]
    GPC0 --> TPC0["TPC 0"]
    GPC0 --> TPC1["TPC 1 ..."]
    TPC0 --> SM0["SM 0"]
    TPC0 --> SM1["SM 1"]
    SM0 --> CC["CUDA Core<br/>FP32 / INT32"]
    SM0 --> TC["Tensor Core<br/>矩阵乘加"]
    SM0 --> RT["RT Core<br/>光线追踪"]
    SM0 --> MEM["寄存器堆 · 共享内存 / L1 · Warp 调度器"]
    GPU --> L2["L2 缓存（全芯片共享）"]
    GPU --> MC["显存控制器 → GDDR / HBM"]
```

图中：

  - **GPC**：图形处理簇，包含光栅化引擎和若干个 TPC，是 GPU 中相对独立的"小 GPU"。
  - **TPC / SM**：SM（流多处理器）是**真正执行线程的核心单元**，每个 SM 里有 CUDA Core、Tensor
    Core、RT Core，以及寄存器堆、共享内存/L1 缓存和 Warp 调度器。
  - 所有 SM 共享**L2 缓存**和**显存控制器**，显存控制器连接 GDDR 或
    HBM，见《[显存与带宽](/0391_Hardware_GPU_Memory)》《[HBM](/0376_Hardware_Memory_HBM)》。

## 计算核心类型

| 核心          | 全称 / 作用                                     | 用途          |
| ----------- | ------------------------------------------- | ----------- |
| CUDA Core   | 标量 FP32 / INT32 运算单元                        | 通用并行计算、图形着色 |
| Tensor Core | 矩阵乘加单元，支持 FP16 / BF16 / TF32 / INT8 / FP8 等 | 深度学习训练与推理   |
| RT Core     | 光线-三角形、包围盒相交的硬件加速                           | 光线追踪渲染      |
| 特殊函数单元（SFU） | 超越函数（sin、exp、rsqrt）等                        | 数学函数        |
| 加载/存储单元     | 访存                                          | 与缓存、显存交互    |

表中三列：「核心」是名称，「全称 / 作用」是功能，「用途」是主要用在哪里。Tensor Core 与 Intel 的 XMX、CPU 的
AMX 定位相同，见《[Xe 核与
XMX](/0394_Hardware_GPU_iGPU_Xe)》《[AMX](/0384_Hardware_SIMD_AMX)》。

## 架构代际

| 架构           | 年份   | 代表产品               | 主要特点                                              |
| ------------ | ---- | ------------------ | ------------------------------------------------- |
| Pascal       | 2016 | GTX 10 系、P100      | 引入 HBM2 数据中心卡，NVLink 1                            |
| Volta        | 2017 | V100               | **首次引入 Tensor Core**（FP16）、独立线程调度                 |
| Turing       | 2018 | RTX 20 系           | 引入 RT Core，Tensor Core 支持 INT8/INT4               |
| Ampere       | 2020 | A100、RTX 30 系      | 第 3 代 Tensor Core，支持 BF16、TF32，稀疏加速，MIG           |
| Hopper       | 2022 | H100               | 第 4 代 Tensor Core，**FP8**，Transformer Engine，HBM3 |
| Ada Lovelace | 2022 | RTX 40 系           | 第 4 代 Tensor Core、第 3 代 RT Core，面向消费级             |
| Blackwell    | 2024 | B100/B200、RTX 50 系 | 更低精度（FP4）、第 5 代 Tensor Core、更高带宽互联                |

表中五列：「架构」是代号，「年份」是首次发布时间，「代表产品」是典型型号，「主要特点」是关键新增。FP8
与低精度的含义见《[FP8](/0352_Hardware_Precision_FP8)》《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》。

## 计算能力版本（Compute Capability）

每种架构对应一个**计算能力版本号**，如 `sm_80`（Ampere
A100）、`sm_89`（Ada）、`sm_90`（Hopper）。编译 CUDA 程序时用
`-arch=sm_XX` 指定目标，决定可使用的指令和特性，见《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》。

``` bash
nvidia-smi --query-gpu=name,compute_cap --format=csv       # 查看计算能力
```

## 多卡互联

| 技术                | 说明                                                    |
| ----------------- | ----------------------------------------------------- |
| PCIe              | 通用接口，带宽较低，所有 GPU 都有，见《[PCIe 基础](/0342_Hardware_PCIe)》 |
| NVLink            | NVIDIA 专有的 GPU 间高速互联，带宽比 PCIe 高数倍，多卡训练的关键             |
| NVSwitch          | 把多块 GPU 通过 NVLink 全互联，形成 8 卡甚至更大的节点                   |
| InfiniBand / RoCE | 跨服务器的高速网络，配合 GPUDirect RDMA 直接访问 GPU 显存               |

表中两列：「技术」是名称，「说明」是作用。拓扑可以用 `nvidia-smi topo -m`
查看，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》。

## GPGPU

  - GPGPU - `General Purpose GPU`

![image](media/f9526be3e86f86f2cb8e140bd73f5c4ec63d8d1e.png)

## 软件生态

| 层    | 内容                                                                |
| ---- | ----------------------------------------------------------------- |
| 驱动   | NVIDIA 显卡驱动，管理硬件，提供 `nvidia-smi`                                  |
| 编程模型 | CUDA（C++ / Python），见《[CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》 |
| 加速库  | cuBLAS（线性代数）、cuDNN（深度学习）、cuFFT、NCCL（多卡通信）、TensorRT（推理优化）          |
| 框架   | PyTorch、TensorFlow、JAX 等，底层调用上述库                                  |
| 工具   | Nsight Systems / Compute、`nvidia-smi`、DCGM                        |

表中两列：「层」是软件层次，「内容」是组成。**CUDA 生态的成熟度是 NVIDIA 的核心优势**，其他厂商的对应物见《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》《[Vulkan
Compute](/0396_Hardware_GPU_Vulkan)》。

## Reference

  - [NVIDIA GPU 架构梳理](https://zhuanlan.zhihu.com/p/394352476)
  - [CUDA GPUs - Compute Capability -
    NVIDIA](https://developer.nvidia.com/cuda-gpus)
  - [NVIDIA Hopper Architecture
    In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)
  - [List of Nvidia graphics processing units -
    Wikipedia](https://en.wikipedia.org/wiki/List_of_Nvidia_graphics_processing_units)
