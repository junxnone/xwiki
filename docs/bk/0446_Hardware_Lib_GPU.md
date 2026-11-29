-----

| Title     | Hardware Lib GPU                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:51Z`                               |
| Updated @ | `2026-11-29T15:32:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/446) |

-----

# GPU 计算库与编程模型

GPU 的算力通常**不是直接写内核（kernel）来使用，而是通过厂商提供的计算库和编程模型**：矩阵乘用
cuBLAS/rocBLAS/oneMKL，卷积和注意力用 cuDNN/MIOpen/oneDNN，自定义算子用 CUDA/HIP/SYCL 或
Triton。本文梳理三大厂商（NVIDIA、AMD、Intel）的软件栈、库分层和选择思路。CPU
端的对应库见《[oneMKL](/0403_X_BLAS_oneMKL)》和《[oneDNN](/0404_Programing_Library_oneDNN)》，硬件架构见《[NVIDIA
Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》《[AMD
GPU](/0437_Hardware_GPU_AMD)》。

## 软件栈分层

``` mermaid
flowchart TB
    APP["应用 / 框架<br/>PyTorch · TensorFlow · vLLM · ONNX Runtime · OpenVINO"] --> LIB["加速库<br/>BLAS · DNN · FFT · 稀疏 · 集合通信"]
    LIB --> LANG["编程模型 / 编译器<br/>CUDA · HIP · SYCL · OpenCL · Triton"]
    LANG --> RT["运行时与驱动<br/>CUDA Runtime · ROCm · Level Zero"]
    RT --> HW["GPU 硬件"]
```

图中：

  - 越靠上越**易用**、越靠下越**灵活**；绝大多数场景停在「框架 + 加速库」这一层即可；
  - 加速库（BLAS、DNN、FFT 等）是**厂商针对自家硬件调到极致的实现**，通常比自己写的内核快；
  - 需要自定义算子（融合、特殊布局）时才下到编程模型层。

## 三大厂商对照

| 层次     | NVIDIA                   | AMD                      | Intel                    |
| ------ | ------------------------ | ------------------------ | ------------------------ |
| 平台     | **CUDA**                 | **ROCm**                 | **oneAPI**               |
| 编程语言   | CUDA C++                 | **HIP**（语法与 CUDA 近似，可移植） | **SYCL / DPC++**         |
| 底层运行时  | CUDA Driver/Runtime      | ROCr / HSA               | **Level Zero**、OpenCL    |
| BLAS   | **cuBLAS**、cuBLASLt      | **rocBLAS**、hipBLASLt    | **oneMKL**               |
| 深度学习原语 | **cuDNN**                | **MIOpen**               | **oneDNN**               |
| FFT    | **cuFFT**                | **rocFFT**               | oneMKL DFT               |
| 稀疏     | cuSPARSE                 | rocSPARSE                | oneMKL Sparse            |
| 集合通信   | **NCCL**                 | **RCCL**                 | oneCCL                   |
| 模板库    | **CUTLASS**、CuTe         | Composable Kernel（CK）    | oneDNN / SYCL-TLA        |
| 性能分析   | Nsight Systems / Compute | rocprof、Omniperf         | VTune、Level Zero tracing |

表中四列：「层次」是软件栈中的位置，其余三列是三家厂商的对应产品。可以看到三家**分层高度一致**，**学会一套，迁移到另一套主要是名字与细节不同**。

## 核心库简介

### BLAS：矩阵乘

GEMM（通用矩阵乘）是深度学习的核心运算，计算 $C \\leftarrow \\alpha AB + \\beta C$：

  - **cuBLAS / rocBLAS / oneMKL** 提供标准 BLAS 接口；
  - **cuBLASLt / hipBLASLt**
    提供更灵活的接口：混合精度（FP16/BF16/FP8/INT8）、融合偏置与激活（epilogue）、选择算法与布局；
  - 性能高度依赖**矩阵形状、数据类型和对齐**，见《[数据对齐](/0429_Hardware_Data_Alignment)》《[GEMM
    分块优化实战](/0412_Hardware_Practice_GEMM)》。

### DNN：卷积、注意力、归一化

  - **cuDNN / MIOpen / oneDNN** 提供卷积、池化、归一化、RNN 与（在较新版本中）**融合的注意力**内核；
  - 框架（如 PyTorch）会在初次运行时**自动选择最快的算法**（如
    `torch.backends.cudnn.benchmark=True` 的启发式搜索）；
  - 融合算子（Conv+BN+ReLU、注意力）通过减少显存读写提高性能，见《[Roofline](/0406_Hardware_Perf_Roofline)》。

### 集合通信：NCCL / RCCL / oneCCL

用于多卡/多机的 AllReduce、AllGather、ReduceScatter
等，自动选择拓扑（NVLink、PCIe、网络），见《[GPU
互连](/0421_Hardware_GPU_Interconnect)》《[RDMA](/0443_Hardware_Network_RDMA)》。

### 模板与 DSL：CUTLASS 与 Triton

| 工具                       | 层次             | 用途                                                       |
| ------------------------ | -------------- | -------------------------------------------------------- |
| **CUTLASS / CuTe**       | C++ 模板库        | 在 Tensor Core 上写高性能 GEMM/卷积，**可组合、可定制 epilogue**         |
| **Triton**               | Python DSL 编译器 | 以**块（tile）为单位**写内核，编译器处理线程映射与共享内存，**生产力高**，大量 LLM 内核用它编写 |
| **CUDA / HIP / SYCL 内核** | 底层语言           | 完全控制线程、共享内存、同步，工作量最大                                     |

表中三列：「工具」，「层次」，「用途」。

## GPU 编程的基本模型

``` mermaid
flowchart LR
    G["Grid（所有线程）"] --> B["Block / Work-group<br/>(共享内存 + 同步)"]
    B --> W["Warp / Wavefront / Sub-group<br/>(锁步执行的线程束)"]
    W --> T["Thread / Work-item"]
```

图中：

  - **Grid → Block → Warp → Thread** 是 CUDA 的层次，HIP 基本相同，SYCL 对应
    **ND-range → Work-group → Sub-group → Work-item**；
  - 同一 Block 内线程可通过**共享内存**协作并同步，Block 之间一般不能同步；
  - **Warp（NVIDIA 通常 32 线程；AMD Wavefront 为 32 或 64，取决于架构）**
    是硬件调度单位，线程束内**分支发散会降低效率**，访存**合并（coalescing）**
    影响带宽，见《[GPU SIMT](/0390_Hardware_GPU_SIMT)》。

### 占用率与访存

内核性能的常见限制因素：

| 因素                 | 说明                                                           |
| ------------------ | ------------------------------------------------------------ |
| **占用率（Occupancy）** | 每个 SM/CU 上同时驻留的线程束数量；受寄存器、共享内存、Block 大小限制；占用率足够高才能**隐藏访存延迟** |
| **访存合并**           | 同一线程束的线程访问连续地址时，硬件可合并为少数几个事务                                 |
| **共享内存 Bank 冲突**   | 多个线程访问同一 Bank 的不同地址会串行化                                      |
| **寄存器溢出**          | 寄存器不足时溢出到本地内存（显存），性能骤降                                       |
| **主机-设备传输**        | PCIe 传输慢，应**重叠传输与计算**（流/Stream）并使用固定内存（Pinned Memory）        |

表中两列：「因素」，「说明」。

## 如何选择

1.  **能用框架就用框架**（PyTorch/ONNX Runtime/OpenVINO 等），它们已经调用了对应的厂商库；
2.  性能不够先**分析**（Nsight / rocprof /
    VTune），判断是**算力受限还是访存受限**，见《[Roofline](/0406_Hardware_Perf_Roofline)》；
3.  内存受限的小算子优先**融合**；矩阵乘优先用 **cuBLASLt 类接口 + 合适的数据类型**；
4.  需要自定义内核时：**先 Triton**，再 CUTLASS/CUDA；
5.  跨厂商可移植性：HIP（NVIDIA/AMD 之间）、SYCL（跨厂商）、OpenCL、Vulkan
    Compute、或在框架层依赖其多后端；
6.  选型整体考虑见《[选型指南](/0450_Hardware_Practice_Selection)》。

## 小结

  - 三家软件栈**分层一致**：框架 → 加速库 → 编程模型 → 运行时；
  - **优先用厂商库**（BLAS/DNN/FFT/NCCL），自定义内核从 **Triton** 起步；
  - 性能分析要区分**算力瓶颈**与**带宽瓶颈**，关注占用率、访存合并与数据传输；
  - FFT 的专门介绍见《[FFT 库](/0447_Hardware_Lib_FFT)》。

## Reference

  - [NVIDIA CUDA 文档](https://docs.nvidia.com/cuda/)
  - [AMD ROCm 文档](https://rocm.docs.amd.com/)
  - [Intel oneAPI
    文档](https://www.intel.com/content/www/us/en/developer/tools/oneapi/overview.html)
  - [NVIDIA/cutlass](https://github.com/NVIDIA/cutlass)
  - [Triton](https://github.com/triton-lang/triton)
