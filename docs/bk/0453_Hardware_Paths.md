-----

| Title     | Hardware Paths                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:37:08Z`                               |
| Updated @ | `2026-11-29T15:37:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/453) |

-----

# 硬件阅读路径

《[硬件 RoadMap](/0339_Hardware_RoadMap)》按**知识结构**（数据表示 → CPU → 内存 → SIMD →
GPU → 监测 → 库 → 实战）组织全部文章。但读者通常是**带着目标**来的：想优化程序性能、想部署 AI
模型、想维护服务器。本文按**目标**重新编排阅读顺序，每条路径给出"先读什么、再读什么、读完能做什么"，并指向其他
RoadMap（性能优化、Linux、数学、AI）的对应内容。

## 如何选择路径

| 我想…                            | 路径            |
| ------------------------------ | ------------- |
| 从零系统了解计算机硬件                    | 路径 A：硬件入门     |
| 让程序在 CPU 上跑得更快                 | 路径 B：CPU 性能优化 |
| 在 CPU/GPU/NPU 上部署 AI 模型、估算推理速度 | 路径 C：AI 推理与部署 |
| 维护、排查服务器/工作站                   | 路径 D：运维与排障    |
| 做 GPU 编程/调优                    | 路径 E：GPU 计算   |
| 选购硬件                           | 路径 F：选型       |

表中两列：「我想…」是目标，「路径」是下面对应的章节。

## 路径 A：硬件入门

``` mermaid
flowchart LR
    A1["冯诺依曼结构"] --> A2["数据表示<br/>二进制·整数·浮点"] --> A3["CPU 基础<br/>ISA·流水线"] --> A4["缓存与内存"] --> A5["存储 / GPU 概览"] --> A6["硬件信息命令"]
```

图中：从左到右是由浅入深的阅读顺序；先理解**计算机怎样工作、数据怎样表示**，再进入**CPU → 存储层次 →
加速器**，最后学会**查看自己机器的硬件**。

1.  [冯·诺依曼结构](/0340_Hardware_VonNeumann) → [数据表示](/0345_Hardware_Data) →
    [二进制](/0346_Hardware_Data_Binary) →
    [整数](/0347_Hardware_Data_Integer) →
    [字节序](/0348_Hardware_Data_Endian) → [IEEE
    754](/0350_Hardware_Precision_IEEE754)；
2.  [指令集](/0355_Hardware_CPU_ISA) → [寄存器](/0356_Hardware_CPU_Registers)
    → [汇编](/0357_Hardware_CPU_Assembly) →
    [流水线](/0359_Hardware_CPU_Pipeline) →
    [超标量](/0360_Hardware_CPU_Superscalar)；
3.  [缓存层次](/0368_Hardware_CPU_Cache_Hierarchy) →
    [缓存行](/0369_Hardware_CPU_Cache_Line) →
    [DDR](/0372_Hardware_Memory_DDR) →
    [虚拟内存](/0374_Hardware_Memory_VirtualMemory)；
4.  [HDD 与 SSD](/0377_Hardware_Storage_HDDSSD) →
    [NVMe](/0378_Hardware_Storage_NVMe)；[GPU 与 CPU
    的区别](/0389_Hardware_GPU_VsCPU)；
5.  [Linux 硬件信息命令](/0400_Hardware_Info) →
    [lscpu](/0401_Hardware_Info_Lscpu)。

读完能：说清**一条指令从取到执行经历什么、数据怎样在各级存储间流动**，并能查看自己机器的配置。配套：Linux 基础命令见 [Linux
RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)；数制与浮点的数学部分见
[数学 RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)。

## 路径 B：CPU 性能优化

``` mermaid
flowchart LR
    B1["剖析方法<br/>性能总览·Roofline"] --> B2["微架构<br/>流水线·乱序·端口"] --> B3["内存系统<br/>缓存·预取·NUMA"] --> B4["向量化<br/>SIMD"] --> B5["并发<br/>内存模型·原子操作"] --> B6["实战<br/>GEMM 优化"]
```

图中：优化的顺序是**先测量找到瓶颈，再沿着"微架构 → 内存 → 向量化 → 并发"逐层优化**，最后用 GEMM 综合练习。

1.  **方法**：[性能分析总览](/0405_Hardware_Perf) →
    [Roofline](/0406_Hardware_Perf_Roofline) → [PMU 与
    perf](/0410_Hardware_PMUs_Perf) →
    [STREAM](/0407_Hardware_Perf_STREAM)；
2.  **微架构**：[流水线](/0359_Hardware_CPU_Pipeline) →
    [前端与后端](/0361_Hardware_CPU_FrontBack) →
    [执行端口](/0362_Hardware_CPU_Ports) →
    [频率](/0358_Hardware_CPU_Frequency)；
3.  **内存**：[缓存层次](/0368_Hardware_CPU_Cache_Hierarchy) →
    [缓存行](/0369_Hardware_CPU_Cache_Line) →
    [缓存一致性](/0370_Hardware_CPU_Cache_Coherence) →
    [预取](/0433_Hardware_CPU_Cache_Prefetch) →
    [内存带宽](/0373_Hardware_Memory_Bandwidth) →
    [大页](/0375_Hardware_Memory_HugePage) →
    [NUMA](/0158_Hardware_NUMA)；
4.  **向量化**：[SSE](/0380_Hardware_SIMD_SSE) →
    [AVX2/FMA](/0381_Hardware_SIMD_AVX_AVX2FMA) →
    [AVX-512](/0382_Hardware_SIMD_AVX_AVX512) →
    [Intrinsics](/0386_Hardware_SIMD_Intrinsics) →
    [自动向量化](/0387_Hardware_SIMD_AutoVec) →
    [数据对齐](/0429_Hardware_Data_Alignment)；
5.  **并发**：[多核](/0363_Hardware_CPU_MultiCore) →
    [内存模型](/0408_Hardware_CPU_MemoryModel) →
    [原子操作](/0409_Hardware_CPU_Atomics)；
6.  **实战**：[GEMM 优化演进](/0412_Hardware_Practice_GEMM)，库对比见
    [oneMKL](/0403_X_BLAS_oneMKL)。

读完能：用 perf 找到瓶颈，判断是**算力还是带宽受限**，并有针对性地做缓存分块、向量化与并行。配套：算法与代码层面的优化见 [性能优化
RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)（其中有多项以本系列文章为硬件基础）。

## 路径 C：AI 推理与部署

``` mermaid
flowchart LR
    C1["精度与量化<br/>FP16·INT8·FP8"] --> C2["矩阵加速<br/>VNNI·AMX·Tensor Core"] --> C3["内存与带宽<br/>HBM·带宽上限"] --> C4["推理基准<br/>TTFT·TPOT"] --> C5["选型与配置"]
```

图中：AI 推理的关键是**精度（减少字节）→ 矩阵硬件（提高算力）→ 带宽（常是瓶颈）→ 用基准验证 → 选型与配置落地**。

1.  **精度**：[IEEE 754](/0350_Hardware_Precision_IEEE754) →
    [FP16/BF16](/0351_Hardware_Precision_FP16BF16) →
    [FP8](/0352_Hardware_Precision_FP8) →
    [INT8](/0353_Hardware_Precision_INT8) → [MX
    格式](/0428_Hardware_Precision_MX)；
2.  **CPU 矩阵单元**：[VNNI](/0385_Hardware_SIMD_VNNI) →
    [AMX](/0384_Hardware_SIMD_AMX) → [Intel
    NPU](/0367_Hardware_CPU_Intel_NPU)；
3.  **GPU**：[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU) →
    [SIMT](/0390_Hardware_GPU_SIMT) → [GPU
    显存](/0391_Hardware_GPU_Memory) → [Tensor
    Core](/0420_Hardware_GPU_NVIDIA_TensorCore) → [Intel
    Xe](/0394_Hardware_GPU_iGPU_Xe) → [GPU
    互连](/0421_Hardware_GPU_Interconnect)；
4.  **带宽与容量**：[内存带宽](/0373_Hardware_Memory_Bandwidth) →
    [HBM](/0376_Hardware_Memory_HBM) → [CXL](/0422_Hardware_Memory_CXL)；
5.  **库与加速器**：[oneDNN](/0404_Programing_Library_oneDNN) → [GPU
    计算库](/0446_Hardware_Lib_GPU) →
    [专用加速器](/0441_Hardware_Accelerator)；
6.  **落地**：[LLM 推理基准](/0449_Hardware_Perf_LLMBench) →
    [硬件选型指南](/0450_Hardware_Practice_Selection) →
    [系统配置清单](/0451_Hardware_Practice_Config)。

读完能：**估算模型能否装下、Decode 速度的上限**，选择合适的数据类型与硬件，并正确测试。配套：模型压缩与部署见 [AI Wiki
RoadMap](https://junxnone.github.io/aiwiki/#/0855_RoadMap)
的"模型压缩"与"部署与推理优化"章节。

## 路径 D：运维与排障

``` mermaid
flowchart LR
    D1["查看硬件<br/>lscpu·lspci·dmidecode"] --> D2["监测<br/>sensors·turbostat"] --> D3["启动与固件<br/>BIOS·UEFI"] --> D4["带外管理<br/>BMC"] --> D5["问题排查<br/>功耗散热·ECC"]
```

图中：从**看清有什么**，到**持续监测状态**，再到**固件与带外管理**，最终具备**定位故障**的能力。

1.  [Linux 硬件信息命令](/0400_Hardware_Info) →
    [lscpu](/0401_Hardware_Info_Lscpu) → [PCIe](/0342_Hardware_PCIe) →
    [板级互连](/0444_Hardware_Board_Interconnect)；
2.  [Turbostat](/0399_Hardware_PMUs_Turbostat) →
    [RAPL](/0398_Hardware_PMUs_RAPL) → [PTAT](/0328_Hardware_PTAT) →
    [nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)；
3.  [BIOS/UEFI](/0343_X_BIOS_UEFI) → [BIOS 设置](/0344_X_BIOS_Settings) →
    [启动流程](/0424_Hardware_Boot) → [CPU
    微码](/0434_Hardware_CPU_Microcode)；
4.  [BMC 与带外管理](/0445_Hardware_Management_BMC)；
5.  **专项**：[内存 ECC](/0414_Hardware_Memory_ECC)、[存储 I/O
    栈](/0419_Hardware_Storage_IOStack)、[RAID](/0379_Hardware_Storage_RAID)、[网卡](/0442_Hardware_Network_NIC)、[板级供电](/0425_Hardware_Board_Power)、[板级散热](/0426_Hardware_Board_Thermal)；
6.  **综合**：[功耗与散热实战](/0452_Hardware_Practice_PowerThermal) →
    [硬件问题排查](/0423_Hardware_Practice_Troubleshooting) →
    [系统配置清单](/0451_Hardware_Practice_Config)。

读完能：**判断问题出在软件、配置还是硬件**，会读传感器与日志。配套：命令行与系统管理见 [Linux
RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)。

## 路径 E：GPU 计算

1.  **概念**：[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU) →
    [SIMT](/0390_Hardware_GPU_SIMT) → [GPU
    显存](/0391_Hardware_GPU_Memory)；
2.  **编程**：[CUDA](/0392_Hardware_GPU_NVIDIA_CUDA) → [Level
    Zero](/0395_Hardware_GPU_iGPU_LevelZero) →
    [Vulkan](/0396_Hardware_GPU_Vulkan) → [GPU
    计算库](/0446_Hardware_Lib_GPU) → [FFT
    库](/0447_Hardware_Lib_FFT)；
3.  **厂商架构**：[NVIDIA Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)
    / [AMD GPU](/0437_Hardware_GPU_AMD) / [Apple
    GPU](/0438_Hardware_GPU_Apple) / [Intel
    Xe](/0394_Hardware_GPU_iGPU_Xe)；
4.  **优化**：[GPU 优化](/0413_Hardware_GPU_Optimize) →
    [Roofline](/0406_Hardware_Perf_Roofline)；
5.  **多卡与系统**：[GPU 互连](/0421_Hardware_GPU_Interconnect) →
    [RDMA](/0443_Hardware_Network_RDMA) → [GPU
    虚拟化](/0439_Hardware_GPU_Virtualization)；
6.  **其他**：[媒体引擎](/0440_Hardware_GPU_MediaEngine)。

## 路径 F：选型

[性能分析总览](/0405_Hardware_Perf) → [标准基准套件](/0448_Hardware_Perf_Suites) →
[LLM 推理基准](/0449_Hardware_Perf_LLMBench) →
[专用加速器](/0441_Hardware_Accelerator) →
[硬件选型指南](/0450_Hardware_Practice_Selection) →
[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)。

## 通用学习建议

  - **每学一个硬件知识点，用一个命令或小实验验证**（如用 `lscpu` 看缓存大小，用 perf 数缓存缺失）；
  - **养成"瓶颈 → 指标 → 证据"的习惯**：先用 Roofline、PMU 判断瓶颈，再动手；
  - **算数**：估算峰值算力、带宽、KV Cache、PCIe 带宽等，让硬件知识变成可计算的量；
  - 阅读时对照自己的机器，查资料时以**官方手册与实测**为准。

## 相关 RoadMap

| RoadMap                                                                | 与硬件的关系                  |
| ---------------------------------------------------------------------- | ----------------------- |
| [硬件 RoadMap](/0339_Hardware_RoadMap)                                   | 本系列的完整知识结构              |
| [性能优化 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)          | 算法/代码层的优化方法，硬件系列提供其底层原理 |
| [Linux RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) | 系统命令、内存管理、NUMA、性能工具     |
| [数学 RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)           | 数值表示、浮点误差、算术强度          |
| [AI Wiki RoadMap](https://junxnone.github.io/aiwiki/#/0855_RoadMap)    | 模型压缩、推理优化与部署            |
