-----

| Title     | Hardware Lib Compiler                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:47Z`                               |
| Updated @ | `2026-12-09T10:58:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/750) |

-----

# 编译器与推理引擎：深度学习编译器 引擎对比与 -march

模型怎样最终跑在硬件上，取决于一条链路：**框架 → 图优化与代码生成（编译器）→ 运行时（推理引擎）→
库内核**。本文讲三件事：深度学习编译器（TVM、XLA、MLIR）、推理引擎对比、C/C++
编译选项（`-march`
等）。内核库见《[计算库进阶](/0749_Hardware_Lib_Math)》，硬件加速器见《[加速器进阶](/0744_Hardware_Accelerator_Advanced)》。

## 深度学习编译器 TVM XLA MLIR

深度学习编译器把计算图\*\*降低（lowering）\*\*到目标硬件的代码，核心任务：**图级优化**（算子融合、常量折叠、布局变换、代数化简）、**算子级优化**（循环分块、向量化、并行化、内存层次映射）、**代码生成**。

| 项目                            | 特点                                                                                                                                                                 |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **TVM（Apache）**               | 端到端编译栈：Relay/Relax 图 IR + **TIR（张量 IR）**；**调度（schedule）与计算分离**（Halide 思想）；**自动调优**（AutoTVM、**Ansor/MetaSchedule**）搜索最优的循环变换，为每个硬件目标生成内核；覆盖 CPU、GPU、移动与嵌入式、FPGA、NPU |
| **XLA / OpenXLA**             | Google 的编译器，输入 **HLO**，TPU 最佳，GPU 与 CPU 后端；**StableHLO** 作为可移植 IR；JAX 的默认路径，见《[TPU 与 XLA](/0744_Hardware_Accelerator_Advanced)》                                    |
| **MLIR**                      | **编译器基础设施**而非单个编译器：**多层 IR（方言，dialect）**——`tosa`、`linalg`、`affine`、`vector`、`gpu`、`llvm` 等，通过逐步 lowering 连接；IREE、torch-mlir、Triton（部分）、Mojo 基于它                    |
| **IREE**                      | 基于 MLIR 的端到端编译与运行时，支持 CPU、Vulkan、CUDA、Metal，面向移动与嵌入式                                                                                                               |
| **PyTorch 2 / TorchInductor** | `torch.compile`：TorchDynamo 抓图、AOTAutograd、**Inductor** 生成 **Triton**（GPU）或 C++/OpenMP（CPU）代码，见《[Triton 与 CUTLASS 入门](/0742_Hardware_GPU_Software)》                |
| **TensorRT**                  | NVIDIA 推理优化器：层融合、精度校准（FP16/INT8/FP8）、内核自动选择；见下文                                                                                                                    |
| **Halide**                    | 图像处理的调度语言，影响深远                                                                                                                                                     |
| **Glow、nGraph、MLC-LLM**       | 其他项目；MLC-LLM 基于 TVM 部署 LLM 到多平台                                                                                                                                    |

表中两列：「项目」「特点」。**两种路线的取舍**：

| 路线        | 做法                      | 优势                   | 劣势              |
| --------- | ----------------------- | -------------------- | --------------- |
| **库调用**   | 每个算子调用 cuDNN/oneDNN/MKL | 稳定、成熟、厂商调优           | 融合受限、新算子无支持     |
| **编译器生成** | 为融合后的子图生成定制内核           | 跨算子融合、新硬件移植快、可针对形状特化 | 调优耗时、质量依赖搜索、调试难 |

表中三列：「路线」「做法」「优势 与
劣势」（后两项）。**关键问题**：**动态形状**（编译器擅长静态形状，动态需要分桶或符号形状）、**编译时间**（JIT
首次运行慢，缓存重要）、**自定义算子的接入**、**数值一致性**（融合改变舍入顺序，见《[数值精度](/0281_Hardware_Precision)》）。

## 推理引擎对比

| 引擎                          | 主要目标              | 特点                                                                                                        |
| --------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------- |
| **ONNX Runtime**            | 通用跨平台             | 以 \*\*执行提供者（EP）\*\*插件支持 CPU、CUDA、TensorRT、OpenVINO、DirectML、CoreML、QNN 等；图优化与量化工具                         |
| **TensorRT / TensorRT-LLM** | NVIDIA GPU        | 极致的 GPU 推理性能，层融合、低精度、插件；LLM 版含 in-flight batching、PagedAttention                                          |
| **OpenVINO**                | Intel CPU/GPU/NPU | 模型优化器与运行时，量化（NNCF），异构执行，见《[OpenVINO 优化](https://junxnone.github.io/aiwiki/#/0509_Tools_OV_Optimizations)》 |
| **TFLite / LiteRT**         | 移动与嵌入式            | 小体积，委托（delegate）接入 GPU、NNAPI、NPU                                                                          |
| **NCNN、MNN、TNN、MACE**       | 移动端（国内常用）         | 无依赖、手工优化的 ARM 内核，Vulkan 后端                                                                                |
| **vLLM、SGLang、TGI**         | **LLM 在线服务**      | PagedAttention、连续批处理、前缀缓存，见《[LLM 推理服务](/0764_Hardware_AI_Inference_Serving)》                              |
| **llama.cpp / GGML**        | 端侧 LLM            | 纯 C/C++，GGUF 量化格式（Q4、Q5、Q8 等），CPU 的 AVX2/AVX-512/NEON、Metal、CUDA、Vulkan 后端                                |
| **OpenCV DNN**              | 轻量集成              | 见 OpenCV RoadMap 的 DNN 章节                                                                                 |
| **Core ML、Apple MLX**       | Apple 平台          | 统一内存，ANE 与 GPU                                                                                            |
| **TVM Runtime、IREE**        | 编译器配套             | 与编译产物配合                                                                                                   |

表中三列：「引擎」「主要目标」「特点」。**选型清单**：目标硬件、模型类型（CNN、Transformer、LLM）、延迟或吞吐的目标、**量化格式支持**（见《[量化的硬件支持矩阵](/0765_Hardware_AI_Inference_Efficiency)》）、**算子覆盖**（新模型是否支持）、部署环境（容器、移动、浏览器）、许可证、社区活跃度。**评估方式**：同一模型、同一输入，在目标硬件上分别测**首次延迟、稳态延迟（P50/P99）、吞吐、显存占用、精度**；转换链路（PyTorch
→ ONNX → 引擎）要核对精度，见《[LLM
推理基准](/0449_Hardware_Perf_LLMBench)》《[基准进阶](/0751_Hardware_Perf_Benchmarks)》。

## 编译选项与 -march

编译器（GCC、Clang、MSVC、ICX）的目标选项决定**生成什么指令**，对性能影响很大，也决定**二进制能在哪些 CPU 上运行**。

| 选项                                              | 作用                                                                                                                                                                                             |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`-O2` / `-O3` / `-Os` / `-Ofast`**            | 优化等级；`-O3` 多做循环优化与向量化；`-Ofast` 隐含 `-ffast-math`（放宽 IEEE 语义）                                                                                                                                    |
| **`-march=<arch>`**                             | 目标指令集（也隐含 `-mtune`）：`-march=x86-64-v2/v3/v4`（微架构级别：v2 约 SSE4.2；v3 约 AVX2+BMI2+FMA；v4 约 AVX-512 子集）、`-march=skylake`、`-march=znver4`、`-march=native`（**本机 CPU 的全部特性**，**生成的二进制可能在别的机器上非法指令崩溃**） |
| **`-mtune=<cpu>`**                              | 只调整指令调度，**不使用该 CPU 才有的指令**，可移植                                                                                                                                                                 |
| **`-mavx2 -mfma -mbmi2 -mavx512f`** 等           | 单独启用某扩展                                                                                                                                                                                        |
| **`-mprefer-vector-width=256`**                 | 在 AVX-512 平台优先 256 位向量，避免降频，见《[向量扩展进阶](/0738_Hardware_SIMD_Advanced)》                                                                                                                          |
| **`-ffast-math`**                               | 允许重排浮点运算、假设无 NaN/Inf、启用 FTZ/DAZ（链接时设置 MXCSR），见《[进阶数值](/0723_Hardware_Precision_Advanced)》                                                                                                      |
| **`-fopenmp` / `-fopenmp-simd`**                | 并行与 SIMD 指令，见 [OpenMP SIMD](https://junxnone.github.io/opt/#/0025_PARA_OpenMP_SIMD)                                                                                                            |
| **`-flto`、PGO（`-fprofile-generate/-use`）、BOLT** | 链接时优化、基于采样的剖析引导优化、二进制布局优化（改善前端与 iTLB）                                                                                                                                                          |
| **`-fno-omit-frame-pointer`**                   | 保留帧指针，利于 `perf` 调用栈                                                                                                                                                                            |
| **`-fcf-protection`、`-fstack-protector`** 等     | 安全加固，有少量开销                                                                                                                                                                                     |
| 目标函数多版本                                         | `__attribute__((target_clones("avx2","default")))` 或 `target("avx2")`：**同一函数多版本，运行时分派**，库常用                                                                                                    |

表中两列：「选项」「作用」。**发布二进制的原则**：

1.  **基线保守**（如 `x86-64-v2`），热点函数用**运行时分派**（`cpuid`
    检测、`target_clones`、ifunc）提供 AVX2/AVX-512 版本，见《[CPU 特性检测
    cpuid](/0388_Hardware_SIMD_CPUID)》；
2.  **不要把 `-march=native` 用于要分发的二进制**；容器镜像在异构集群上尤其要注意；
3.  同一份源码在不同 `-march` 下**浮点结果可能不同**（FMA
    融合、向量化顺序），测试要允许合理容差，见《[数值精度](/0281_Hardware_Precision)》；
4.  用
    `-fopt-info-vec`（GCC）、`-Rpass=loop-vectorize`（Clang）查看哪些循环被向量化，Compiler
    Explorer（godbolt）看汇编；
5.  检查实际使用的指令：`objdump -d | grep -E 'ymm|zmm'`；
6.  对比构建选项对性能的影响，要在**同一硬件、固定频率**下用多次取中位数，见《[基准结果统计与可复现性](/0751_Hardware_Perf_Benchmarks)》。

**与 OpenCV 的关系**：OpenCV 的 CMake 用 `CPU_BASELINE` 与 `CPU_DISPATCH`
实现同样的「保守基线加运行时分派」策略，见 OpenCV RoadMap 的 SIMD 章节。

## 相关文章

  - SIMD
    编程见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》《[自动向量化](/0387_Hardware_SIMD_AutoVec)》。

## Reference

  - Chen et al., *TVM: An Automated End-to-End Optimizing Compiler for
    Deep Learning*, OSDI 2018
  - [MLIR](https://mlir.llvm.org/)；[OpenXLA](https://openxla.org/)
  - [GCC x86
    Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)
  - [x86-64 microarchitecture
    levels](https://en.wikipedia.org/wiki/X86-64#Microarchitecture_levels)
