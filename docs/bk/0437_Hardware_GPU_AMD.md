-----

| Title     | Hardware GPU AMD                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:47:45Z`                               |
| Updated @ | `2026-11-29T13:47:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/437) |

-----

# AMD GPU

AMD 同时提供**游戏显卡（Radeon）** 和**数据中心加速器（Instinct）**，是 NVIDIA 在 AI 与 HPC
领域最主要的竞争者。AMD GPU 的架构、软件栈（**ROCm / HIP**）与 NVIDIA 既相似又有差异。CUDA
的思想可以直接迁移到 AMD，但**生态成熟度、库的完整性、硬件支持范围**仍有差距，选型和迁移时需要了解。NVIDIA
对应内容见《[NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)》《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》，GPU 通用原理见《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 架构家族

AMD 现在把消费级与数据中心架构**分开设计**：

| 架构                          | 面向                            | 年代         | 特点                                                                                            |
| --------------------------- | ----------------------------- | ---------- | --------------------------------------------------------------------------------------------- |
| **GCN（Graphics Core Next）** | 通用（早期统一架构）                    | 2012\~2019 | wavefront 64，Vega 起用 HBM                                                                      |
| **RDNA 1 / 2 / 3 / 4**      | **游戏与图形**（Radeon RX）          | 2019 起     | wavefront 32（可选 64），**Infinity Cache**（大容量片上 L3），RDNA 3 起有 **AI 加速指令（WMMA）**，RDNA 2 起有光线追踪加速器 |
| **CDNA 1 / 2 / 3 / 4**      | **数据中心 / AI / HPC**（Instinct） | 2020 起     | 去掉图形固定功能，**强化 FP64 与矩阵计算**，加入 **Matrix Core（MFMA）**，使用 **HBM**，Infinity Fabric 互联             |
| **UDNA（规划）**                | 未来统一                          | \-         | AMD 宣布将重新统一消费级与数据中心架构，细节以官方为准                                                                 |

表中四列：「架构」是名称，「面向」是定位，「年代」是起始时间，「特点」是关键特性。

### 数据中心产品（Instinct）

| 产品                            | 架构              | 内存（公开资料）                   | 备注                                                                          |
| ----------------------------- | --------------- | -------------------------- | --------------------------------------------------------------------------- |
| MI100（2020）                   | CDNA 1          | 32 GB HBM2                 | **首次引入 Matrix Core**                                                        |
| MI200 系列（2021）                | CDNA 2          | 最多 128 GB HBM2e            | **双裸片封装（MCM）**，FP64 矩阵强                                                     |
| **MI300X**（2023）              | CDNA 3          | **192 GB HBM3，约 5.3 TB/s** | 纯 GPU，**显存容量与带宽领先**，见《[HBM](/0376_Hardware_Memory_HBM)》                     |
| **MI300A**（2023）              | CDNA 3 + Zen 4  | 128 GB 统一 HBM3             | **APU**：CPU 与 GPU 共享同一块 HBM，**无需拷贝**，用于 HPC（El Capitan 超算）                  |
| MI325X / MI350 系列（2024\~2025） | CDNA 3 / CDNA 4 | 256 GB HBM3E 等             | 更大内存；MI350 支持 **FP6 / FP4**，见《[MX 微缩放格式与 FP4](/0428_Hardware_Precision_MX)》 |

表中四列：「产品」是型号，「架构」是微架构，「内存」是公开规格，「备注」是特点。以官方规格为准。

## 计算单元结构

| 概念      | AMD 术语                                                                  | NVIDIA 对应                                                                |
| ------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| 最小执行线程组 | **Wavefront**（GCN / CDNA：64 个线程；RDNA：32 或 64）                           | Warp（32）                                                                 |
| 流处理器簇   | **CU（Compute Unit，计算单元）**；RDNA 把 2 个 CU 组成 **WGP**（Workgroup Processor） | SM                                                                       |
| 向量运算单元  | **SIMD**（每个 CU 有多个），**VALU**                                            | CUDA Core                                                                |
| 矩阵单元    | **Matrix Core**（`MFMA` 指令；RDNA 3 为 `WMMA`）                              | Tensor Core，见《[Tensor Core 与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》 |
| 共享内存    | **LDS（Local Data Share）**                                               | Shared Memory                                                            |
| 缓存      | L0 / L1 / L2 + **Infinity Cache（MALL）**                                 | L1 / L2                                                                  |
| 通用寄存器   | **VGPR**（向量）+ **SGPR**（标量，同一 wavefront 共享）                              | 寄存器                                                                      |

表中三列：「概念」是通用名称，后两列是 AMD 与 NVIDIA 的对应术语。**AMD GPU
有显式的标量单元（SALU）和标量寄存器**，把"整个
wavefront 都一样"的运算（循环计数、地址基址）放到标量侧，节省向量资源，这是和 NVIDIA 的一个架构差异。

**wavefront 大小影响分歧代价**：

$$ \\text{分歧开销} \\propto \\text{wavefront 大小} $$

wavefront 越大，同一组里线程走不同分支的概率越高、一旦分歧损失越多；**RDNA 把默认大小缩小到 32**
正是为了提高分歧场景下的利用率，机制见《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》。

## 软件栈：ROCm

**ROCm（Radeon Open Compute）** 是 AMD 的开源 GPU 计算平台，对应 NVIDIA 的 CUDA 生态：

``` mermaid
flowchart TB
    APP["框架：PyTorch / TensorFlow / JAX / vLLM / llama.cpp"] --> LIB["库：rocBLAS · hipBLASLt · MIOpen · rocFFT · RCCL · rocSPARSE · Composable Kernel"]
    LIB --> HIP["HIP：C++ 运行时与编程模型（类似 CUDA）<br/>hipcc 编译器（基于 LLVM / Clang）"]
    HIP --> RT["ROCr / HSA 运行时、内核驱动 amdgpu"]
    RT --> HW["AMD GPU（CDNA / RDNA）"]
```

图中：

  - 最上层是 AI 框架；**PyTorch 有官方的 ROCm 构建**。
  - **库层**对应 NVIDIA 的 cuBLAS / cuDNN / NCCL：`rocBLAS` /
    `hipBLASLt`（矩阵乘）、`MIOpen`（深度学习算子）、`RCCL`（集合通信，API 兼容
    NCCL）等，见《[GPU 计算库](/0446_Hardware_Lib_GPU)》《[多 GPU
    互联与通信](/0421_Hardware_GPU_Interconnect)》。
  - **HIP** 是和 CUDA 几乎一一对应的编程接口：`hipMalloc`、`hipMemcpy`、`<<<>>>` 内核启动语法。
  - 底层是开源的 `amdgpu` 内核驱动和 ROCr 运行时。

### HIP：从 CUDA 迁移

HIP 的 API 与 CUDA 的名字只差前缀：

| CUDA                                     | HIP                                          |
| ---------------------------------------- | -------------------------------------------- |
| `cudaMalloc` / `cudaMemcpy` / `cudaFree` | `hipMalloc` / `hipMemcpy` / `hipFree`        |
| `__global__`、`<<<grid, block>>>`         | 同样                                           |
| `cudaStream_t` / `cudaEvent_t`           | `hipStream_t` / `hipEvent_t`                 |
| `__shfl_down_sync`                       | `__shfl_down`（wavefront 为 64 时注意宽度）          |
| `cublasSgemm`                            | `hipblasSgemm` / `rocblas_sgemm`             |
| `nvcc`                                   | `hipcc`（在 NVIDIA 平台上调用 nvcc，在 AMD 上调用 clang） |

表中两列：CUDA 与 HIP 的对应。**用 `hipify-perl` / `hipify-clang` 工具可以自动把 CUDA 源码转成
HIP**，多数代码改动很小。

``` cpp
// HIP 向量加法：与 CUDA 版本几乎相同
#include <hip/hip_runtime.h>

__global__ void vecAdd(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i < n) c[i] = a[i] + b[i];
}

int main() {
    float *d_a, *d_b, *d_c;
    hipMalloc(&d_a, n * sizeof(float));  hipMalloc(&d_b, n * sizeof(float));  hipMalloc(&d_c, n * sizeof(float));
    // ... hipMemcpy 拷入数据 ...
    hipLaunchKernelGGL(vecAdd, dim3((n + 255) / 256), dim3(256), 0, 0, d_a, d_b, d_c, n);   // 或 vecAdd<<<...>>>
    // ... hipMemcpy 取回结果 ...
}
```

``` bash
hipcc vec_add.cpp -o vec_add          # AMD 平台编译
hipify-perl cuda_code.cu > hip_code.cpp     # 自动转换 CUDA 源码
```

### 迁移时要注意的差异

| 方面               | 说明                                                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------------------------------------ |
| **wavefront 大小** | CDNA / GCN 是 **64**，写死 `32` 的 warp 级代码（`__shfl`、`ballot`、归约）要改，用 `warpSize` 变量                                     |
| **库覆盖**          | 常用库有对应，但**长尾库、内核（如 FlashAttention、CUTLASS 类库）的优化成熟度**可能不及 CUDA；AMD 提供 Composable Kernel、`flash-attention` 的 ROCm 版 |
| **PTX 内联汇编**     | 不可移植，要用 AMD 的 GCN / CDNA 汇编或编译器内建函数                                                                                |
| **性能调优**         | 最佳分块大小、占用率、内存访问模式需要针对 AMD 重新调，见《[GPU 优化实战](/0413_Hardware_GPU_Optimize)》                                           |
| **硬件支持范围**       | **ROCm 对消费级 Radeon 的官方支持有限且随版本变化**，数据中心 Instinct 支持最完整，**购买前核对官方支持矩阵**                                             |
| **操作系统**         | **Linux 为主**；Windows 的 ROCm / HIP SDK 支持较新且功能有限                                                                    |

表中两列：「方面」是项目，「说明」是内容。

## 工具与命令

``` bash
rocminfo                              # 列出 GPU 代理（agent）、架构（gfx 编号）、wavefront 大小、内存
rocm-smi                              # 类似 nvidia-smi：利用率、显存、温度、功耗，见《nvidia-smi》
amd-smi                               # 较新的管理工具，替代 rocm-smi
rocprof / rocprofv3                   # 内核级性能剖析
omniperf / omnitrace                  # 性能分析套件（Roofline、时间线）
hipcc --version
```

| AMD 工具                            | NVIDIA 对应                                                   |
| --------------------------------- | ----------------------------------------------------------- |
| `rocm-smi` / `amd-smi`            | `nvidia-smi`，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| `rocprof`、Omniperf                | Nsight Compute                                              |
| Omnitrace、`rocprofv3 --sys-trace` | Nsight Systems                                              |
| `rocgdb`                          | `cuda-gdb`                                                  |
| RCCL tests                        | `nccl-tests`                                                |

表中两列：AMD 与 NVIDIA 的对应工具。

## 与 NVIDIA 的对比

| 对比项    | AMD Instinct（CDNA）                                       | NVIDIA（数据中心）                                                                |
| ------ | -------------------------------------------------------- | --------------------------------------------------------------------------- |
| 显存容量   | **MI300X 192 GB**，MI325X 256 GB：**单卡大模型友好**              | H100 80 GB、H200 141 GB、B200 约 180\~192 GB                                   |
| 显存带宽   | MI300X 约 5.3 TB/s                                        | H100 约 3.35 TB/s，H200 约 4.8 TB/s                                            |
| 矩阵单元精度 | FP8 / BF16 / FP16 / INT8，较新有 FP6 / FP4                   | 同，FP4 / MXFP4 / NVFP4 见《[MX 微缩放格式与 FP4](/0428_Hardware_Precision_MX)》       |
| 互联     | **Infinity Fabric（xGMI）**，机内 8 卡全互联；机间 RoCE / InfiniBand | **NVLink + NVSwitch**，更成熟，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》 |
| 软件生态   | ROCm，近年快速成熟，**主流框架可用但长尾需验证**                             | **CUDA 生态最完整**、工具与库最丰富                                                      |
| 价格与供货  | 有性价比与供货优势（视市场）                                           | 通常溢价，供货紧张                                                                   |
| 适合     | 显存需求大的推理与训练、对 CUDA 依赖不深、成本敏感的场景                          | 追求最稳妥的生态与最新特性                                                               |

表中三列：「对比项」是维度，后两列是 AMD 与 NVIDIA 的特点。数值取自公开资料，**随产品更新**。

## 消费级 Radeon 与集成显卡

  - **Radeon RX** 用于游戏和创作，通过 Vulkan / DirectX / OpenGL 渲染，也可用 **Vulkan
    Compute** 或 ROCm（支持有限）做通用计算，见《[Vulkan
    Compute](/0396_Hardware_GPU_Vulkan)》。
  - **APU（Ryzen 内置 Radeon 显卡）** 与 CPU
    共享系统内存，**统一内存**，适合轻量计算和本地推理（受内存带宽限制，见《[显存与带宽](/0391_Hardware_GPU_Memory)》）。
  - 大模型本地推理（llama.cpp 等）可以通过 **Vulkan 或 ROCm / HIP 后端**使用 AMD 显卡，是不依赖
    CUDA 的选择。

## 在项目中如何选择

1.  **确认硬件与 ROCm 支持矩阵**：型号、gfx 编号、操作系统、ROCm 版本。
2.  **先评估关键库**：你的框架 / 模型用到的算子（FlashAttention、量化内核、自定义 CUDA 算子）在 ROCm
    上是否可用。
3.  **用 HIPIFY 试迁移**，在小规模上对比正确性与性能。
4.  **关注 wavefront 差异**与 AMD 的调优参数。
5.  **性能与成本对比**：以 tokens/s / 美元、每瓦性能衡量，见《[CPU GPU NPU
    选型指南](/0450_Hardware_Practice_Selection)》。

## Reference

  - [ROCm Documentation](https://rocm.docs.amd.com/)
  - [HIP Programming
    Guide](https://rocm.docs.amd.com/projects/HIP/en/latest/)
  - [AMD Instinct MI300
    Series](https://www.amd.com/en/products/accelerators/instinct/mi300.html)
  - [AMD CDNA 3 Architecture
    Whitepaper](https://www.amd.com/en/technologies/cdna.html)
  - [HIPIFY - GitHub](https://github.com/ROCm/HIPIFY)
