-----

| Title     | Hardware GPU NVIDIA TensorCore                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:31Z`                               |
| Updated @ | `2026-11-29T13:32:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/420) |

-----

# Tensor Core 与矩阵单元

深度学习的核心运算是**矩阵乘加**。普通 GPU 核心（CUDA Core）一次只做一个标量乘加，而 **Tensor Core
是专门的矩阵乘加硬件，一条指令完成一个小矩阵块的 $D = A \\times B + C$**，吞吐比 CUDA
Core 高数倍到十余倍，是 NVIDIA GPU 在 AI 上领先的关键。Intel 的 **XMX**、AMD 的 **Matrix
Core**、Intel CPU 的 **AMX**、Arm 的 **SME**、Google 的 **TPU MXU**
都是同类设计。NVIDIA 的整体架构见《[NVIDIA
GPU](/0006_Hardware_GPU_NVIDIA)》，数据格式见《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》。

## 基本思想

$$ D = A \\times B + C $$

其中：

  - $A$：$M \\times K$ 的输入小矩阵（FP16 / BF16 / TF32 / INT8 / FP8 等低精度）
  - $B$：$K \\times N$ 的输入小矩阵
  - $C$、$D$：$M \\times N$ 的累加输入与输出，**通常为 FP32 或 INT32**，保持累加精度
  - 一条矩阵指令处理一个固定大小的**块（tile）**，例如 $16 \\times 8 \\times 16$

<!-- end list -->

``` mermaid
flowchart LR
    subgraph CC["CUDA Core：标量"]
        direction TB
        s1["一次 1 个乘加<br/>d = a×b + c"]
    end
    subgraph TC["Tensor Core：矩阵块"]
        direction TB
        t1["一条指令<br/>D(16×8) += A(16×16) × B(16×8)<br/>= 2048 个乘加"]
    end
```

图中：

  - **CUDA Core**每次完成**一个**标量乘加；
  - **Tensor Core**一条指令完成一个**矩阵块**的乘加，上图示例是 $16 \\times 8 \\times 16$ 共
    $16 \\times 8 \\times 16 = 2048$ 个乘加；
  - 矩阵乘里同一个数据会被多次使用，**Tensor Core 在硬件内部复用这些数据**，减少寄存器与存储读取，所以效率远高于用 CUDA
    Core 一个个算。

## 各代 Tensor Core

| 架构                   | 引入时间 | 新增能力                                                                                      | 代表产品               |
| -------------------- | ---- | ----------------------------------------------------------------------------------------- | ------------------ |
| **Volta**（第 1 代）     | 2017 | **首次引入**，FP16 输入、FP32 累加，4×4×4 块                                                          | V100               |
| **Turing**（第 2 代）    | 2018 | 增加 INT8 / INT4 / INT1                                                                     | RTX 20、T4          |
| **Ampere**（第 3 代）    | 2020 | 增加 **BF16、TF32**、FP64 Tensor Core、**2:4 结构化稀疏**，更大的块                                      | A100、RTX 30        |
| **Hopper**（第 4 代）    | 2022 | 增加 **FP8**（E4M3 / E5M2）；**Transformer Engine** 自动混合 FP8/FP16；异步矩阵指令（`wgmma`）、张量内存加速器（TMA） | H100               |
| **Blackwell**（第 5 代） | 2024 | 更低精度（**FP4**、微缩放 MX 格式）；更高吞吐                                                              | B100 / B200、RTX 50 |

表中四列：「架构」是代号，「引入时间」是首次发布年份，「新增能力」是新增的精度与特性，「代表产品」是典型型号。**每代都在增加更低精度的格式并提高吞吐**，因为
AI 推理与训练对精度要求不高，见《[INT8 与量化](/0353_Hardware_Precision_INT8)》。

## 峰值性能

以数据中心 GPU 的**稠密**峰值（官方公布的量级，不含稀疏）：

| 精度                       | A100          | H100 SXM      | 相对 CUDA Core FP32 |
| ------------------------ | ------------- | ------------- | ----------------- |
| FP32（CUDA Core）          | 约 19.5 TFLOPS | 约 67 TFLOPS   | 1 倍               |
| TF32（Tensor Core）        | 约 156 TFLOPS  | 约 495 TFLOPS  | 约 8 倍             |
| FP16 / BF16（Tensor Core） | 约 312 TFLOPS  | 约 990 TFLOPS  | 约 15 倍            |
| FP8（Tensor Core）         | \-            | 约 1980 TFLOPS | 约 30 倍            |
| INT8（Tensor Core）        | 约 624 TOPS    | 约 1980 TOPS   | \-                |

表中四列：「精度」是数据类型，后两列是两款 GPU 的稠密峰值（TFLOPS 或 TOPS），「相对 CUDA Core FP32」是以
H100 为例的大致倍数。**厂商宣传的数字常常是"带稀疏"的（再翻倍）**，对比时要看清，见《[GPU
Metrics](/0280_Hardware_GPU_Metrics)》。

峰值的计算方式：

$$ \\text{Peak} = N\_{\\text{SM}} \\times N\_{\\text{TC/SM}} \\times
\\text{ops/cycle/TC} \\times f $$

其中：

  - $N\_{\\text{SM}}$：SM（流多处理器）数量
  - $N\_{\\text{TC/SM}}$：每个 SM 的 Tensor Core 数量（Ampere / Hopper 为 4 个）
  - $\\text{ops/cycle/TC}$：每个 Tensor Core 每周期完成的运算数（随精度而变，每代翻倍）
  - $f$：Tensor Core 的工作频率

## 2:4 结构化稀疏

Ampere 起支持 **2:4 结构化稀疏**：**每连续 4 个权重中必须有 2 个为 0**，硬件只存储 2
个非零值及其位置，**跳过零的乘法，理论上吞吐翻倍**，存储也减半：

| 项目   | 说明                            |
| ---- | ----------------------------- |
| 剪枝要求 | 训练后做 2:4 结构化剪枝并**微调**，使精度基本不变 |
| 收益   | 矩阵乘吞吐最多 2 倍；权重存储减半            |
| 限制   | 只对权重的矩阵乘；要用 cuSPARSELt 或框架支持  |

表中两列：「项目」是方面，「说明」是内容。剪枝的算法见
[模型压缩](https://junxnone.github.io/aiwiki/#/0471_MO)。

## 编程方式

由低层到高层：

| 层次        | 方式                             | 说明                                                         |
| --------- | ------------------------------ | ---------------------------------------------------------- |
| 汇编级       | **PTX 的 `mma.sync` / `wgmma`** | 最底层，手工管理寄存器布局，用于写高性能库                                      |
| CUDA C++  | **WMMA API**（`nvcuda::wmma`）   | 以 warp 为单位操作 `fragment`，简单易用，灵活性有限                         |
| C++ 模板库   | **CUTLASS**                    | 开源的 GEMM 模板库，覆盖各种精度与分块，是学习和定制的最佳起点                         |
| 编译器 / DSL | **Triton**、TVM、`torch.compile` | 用 Python 描述分块，编译器自动使用 Tensor Core                          |
| 库         | **cuBLAS、cuDNN、cuBLASLt**      | 直接使用，**绝大多数用户只需要这一层**，见《[GPU 计算库](/0446_Hardware_Lib_GPU)》 |
| 框架        | PyTorch、TensorFlow             | `torch.autocast(dtype=torch.float16)` 自动选择 Tensor Core     |

表中三列：「层次」是抽象级别，「方式」是工具，「说明」是特点。

### WMMA 示例

``` cuda
#include <mma.h>
using namespace nvcuda;

// 一个 warp 计算一个 16x16x16 的块：D = A*B + C
__global__ void wmma_gemm(const half* A, const half* B, float* C, int ldA, int ldB, int ldC) {
    wmma::fragment<wmma::matrix_a, 16, 16, 16, half, wmma::row_major> a;
    wmma::fragment<wmma::matrix_b, 16, 16, 16, half, wmma::row_major> b;
    wmma::fragment<wmma::accumulator, 16, 16, 16, float> acc;

    wmma::fill_fragment(acc, 0.0f);                 // 累加器清零（FP32）
    wmma::load_matrix_sync(a, A, ldA);              // warp 协作加载
    wmma::load_matrix_sync(b, B, ldB);
    wmma::mma_sync(acc, a, b, acc);                 // 一次 Tensor Core 矩阵乘加
    wmma::store_matrix_sync(C, acc, ldC, wmma::mem_row_major);
}
```

要点：

  - 这个函数必须由**整个 warp（32 个线程）一起执行**，`fragment` 的元素分布在 warp 的寄存器里，见《[SIMT
    执行模型](/0390_Hardware_GPU_SIMT)》。
  - 输入 FP16、累加 FP32，**既利用低精度的高吞吐，又保持累加精度**，与混合精度训练一致，见《[FP16 与
    BF16](/0351_Hardware_Precision_FP16BF16)》。
  - 真正的高性能 GEMM 还要做多级分块、共享内存、软件流水线，见《[GPU
    优化实战](/0413_Hardware_GPU_Optimize)》。

## 使用 Tensor Core 的条件

| 条件   | 说明                                                                            |
| ---- | ----------------------------------------------------------------------------- |
| 数据类型 | FP16 / BF16 / TF32 / FP8 / INT8 等；**纯 FP32 默认走 CUDA Core**（可开启 TF32 模式换速度，见下） |
| 维度对齐 | $M, N, K$ 通常要是 8 或 16 的倍数（旧代为 8，新代视精度而定），否则可能回落到普通核心或需要填充                     |
| 内存布局 | 行主序 / 列主序、ld（主维度）对齐到 16 字节                                                    |
| 库与版本 | 需要新版的 cuBLAS / cuDNN，并选择合适的算法                                                 |
| 累加精度 | 通常 FP32 累加，可选择 FP16 累加（更快，精度更低）                                               |

表中两列：「条件」是要求，「说明」是细节。

### TF32：FP32 的"免费加速"

**TF32** 是 Ampere 引入的 19 位格式：**与 FP32 相同的 8 位指数（范围相同），但尾数只有 10 位（精度同
FP16）**。FP32 的矩阵乘可以**自动使用 TF32 Tensor Core**，**无需修改代码，速度提升数倍，精度略有下降**：

``` python
import torch
torch.backends.cuda.matmul.allow_tf32 = True      # 矩阵乘使用 TF32（PyTorch 默认关闭，较新版本策略不同）
torch.backends.cudnn.allow_tf32 = True            # 卷积使用 TF32
```

## 如何确认用上了

``` bash
# Nsight Compute：看 Tensor Pipe 利用率
ncu --metrics sm__pipe_tensor_op_hmma_cycles_active.avg.pct_of_peak_sustained_active ./app

# Nsight Systems：内核名里常含 "tensorop"、"s16816gemm"、"wmma"、"hmma" 等
nsys profile -o report python train.py
```

  - 内核名中出现 `tensorop`、`s16816gemm`、`ampere_` / `hopper_` 前缀，往往说明使用了
    Tensor Core；
  - 如果性能远低于预期，检查是否因**维度未对齐 / 数据类型不对**回落到 CUDA Core。

## 不同厂商的矩阵单元

| 厂商 / 产品                  | 名称                                     | 位置              | 备注                                                             |
| ------------------------ | -------------------------------------- | --------------- | -------------------------------------------------------------- |
| NVIDIA GPU               | **Tensor Core**                        | 每个 SM 内         | 支持 FP4 \~ FP64 的多种精度                                           |
| Intel GPU（Arc、数据中心）      | **XMX**                                | 每个 Xe 核内与向量引擎配对 | 脉动阵列，`DPAS` 指令，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》      |
| AMD GPU（Instinct、Radeon） | **Matrix Core**（MFMA 指令）；RDNA3 起有 WMMA | 每个计算单元内         | ROCm 的 rocWMMA、hipBLASLt，见《[AMD GPU](/0437_Hardware_GPU_AMD)》  |
| Intel CPU                | **AMX**                                | 每个核心            | tile 寄存器，见《[AMX](/0384_Hardware_SIMD_AMX)》                     |
| Arm CPU                  | **SME**                                | 每个核心 / 集群       | 外积，见《[Arm NEON SVE 与 RISC-V 向量](/0416_Hardware_SIMD_ARM)》      |
| Google TPU               | **MXU（脉动阵列）**                          | 每个 TensorCore   | 见《[专用加速器概览](/0441_Hardware_Accelerator)》                       |
| Apple GPU / NPU          | 矩阵单元                                   | M 系列            | 通过 Metal / Core ML 使用，见《[Apple GPU](/0438_Hardware_GPU_Apple)》 |

表中四列：「厂商 /
产品」是平台，「名称」是矩阵单元，「位置」是所在位置，「备注」是补充。**思想相同：用专用的二维脉动阵列或外积单元做小矩阵块的乘加，复用数据，降低能耗。**

## 为什么矩阵单元有效：数据复用

矩阵乘 $M \\times N \\times K$ 的计算量是 $2MNK$，而输入数据只有 $MK +
KN$，**每个输入元素被使用多次**。矩阵单元把一小块 $A$、$B$ 载入后，一次完成
$M\_t N\_t K\_t$ 的全部乘加，**输入数据在单元内部流动、复用**，而 CUDA Core
每个乘加都要独立取操作数。因此**矩阵单元不仅快，而且每次运算的能耗低得多**，这是
AI 加速器的共同设计原则。

## 相关文章

  - 优化时如何配合 Tensor Core 见《[GPU 优化实战](/0413_Hardware_GPU_Optimize)》。
  - 精度与量化见《[INT8 与量化](/0353_Hardware_Precision_INT8)》《[MX 微缩放格式与
    FP4](/0428_Hardware_Precision_MX)》。

## Reference

  - [Tensor Core -
    NVIDIA](https://www.nvidia.com/en-us/data-center/tensor-cores/)
  - [CUDA C++ Programming Guide: Warp Matrix
    Functions](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#wmma)
  - [CUTLASS - GitHub](https://github.com/NVIDIA/cutlass)
  - [NVIDIA A100 / H100
    Whitepaper](https://www.nvidia.com/en-us/data-center/h100/)
  - [Programming Tensor Cores in CUDA 9 - NVIDIA Developer
    Blog](https://developer.nvidia.com/blog/programming-tensor-cores-cuda-9/)
