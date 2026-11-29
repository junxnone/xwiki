-----

| Title     | Hardware                                           |
| --------- | -------------------------------------------------- |
| Created @ | `2021-11-10T15:27:17Z`                             |
| Updated @ | `2026-11-29T15:43:32Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/1) |

-----

# 硬件

本系列整理与软件性能、AI 推理相关的计算机硬件知识：**CPU 怎么执行指令、数据怎么在内存和缓存里流动、SIMD 和 GPU
怎么并行加速、如何用工具观测这些行为**。学习顺序和完成进度见《[硬件
RoadMap](/0339_Hardware_RoadMap)》；如果带着明确目标（性能优化、AI 部署、运维排障、GPU
编程、选型），请看《[硬件阅读路径](/0453_Hardware_Paths)》。

## 计算机系统组成

``` mermaid
flowchart TB
    subgraph SoC["CPU 封装 / SoC"]
        CORE[CPU 核心<br/>流水线 · SIMD]
        CACHE[Cache L1/L2/L3]
        IGPU[iGPU]
        MC[内存控制器]
        PCIE[PCIe 控制器]
    end
    CORE --- CACHE
    CACHE --- MC
    MC <--> DRAM[(内存 DRAM)]
    PCIE <--> GPU[独立 GPU]
    PCIE <--> SSD[NVMe SSD]
    SoC <-->|DMI| PCH[PCH 芯片组]
    PCH <--> IO[SATA / USB / 网卡]
    FW[固件 BIOS / UEFI] -.->|初始化| SoC
```

图中：

  - **CPU 封装 / SoC**：现代处理器把计算核心、缓存、内存控制器、PCIe 控制器甚至集成显卡（iGPU）都集成在同一颗芯片里。
  - **内存路径**：核心 → 缓存 → 内存控制器 → DRAM，是影响性能最关键的数据通路。
  - **PCIe**：显卡、NVMe SSD 等高速设备直接连接 CPU 的 PCIe 控制器。
  - **PCH**：通过 DMI 连接 CPU，提供 SATA、USB、网卡等低速外设接口。
  - **固件**（虚线）：上电后首先运行，负责初始化整个平台，再把控制权交给操作系统。

## 知识地图

| 主题     | 内容                                       | 入口                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| ------ | ---------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 入门     | 计算机基本模型、主板与总线、PCIe、固件                    | [冯诺依曼结构](/0340_Hardware_VonNeumann)、[板卡层级](/0323_Hardware_Board)、[主板 芯片组与总线](/0341_Hardware_Board_Chipset)、[PCIe 基础](/0342_Hardware_PCIe)、[BIOS](/0316_X_BIOS)、[UEFI](/0343_X_BIOS_UEFI)、[BIOS 常用设置](/0344_X_BIOS_Settings)、[启动流程](/0424_Hardware_Boot)、[板级互连](/0444_Hardware_Board_Interconnect)、[板级供电](/0425_Hardware_Board_Power)、[板级散热](/0426_Hardware_Board_Thermal)、[BMC 与带外管理](/0445_Hardware_Management_BMC)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 数据表示   | 整数、字节序、字符编码、浮点格式与低精度                     | [数据表示](/0345_Hardware_Data)、[二进制与十六进制](/0346_Hardware_Data_Binary)、[整数与补码](/0347_Hardware_Data_Integer)、[字节序](/0348_Hardware_Data_Endian)、[字符编码](/0349_Hardware_Data_Charset)、[数值精度](/0281_Hardware_Precision)、[IEEE 754](/0350_Hardware_Precision_IEEE754)、[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)、[FP8](/0352_Hardware_Precision_FP8)、[INT8 与量化](/0353_Hardware_Precision_INT8)、[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)、[Base64](/0208_X_Base64)、[数据对齐](/0429_Hardware_Data_Alignment)、[定点数](/0430_Hardware_Data_FixedPoint)、[MX 格式](/0428_Hardware_Precision_MX)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| CPU    | 指令集、寄存器、微架构、多核、Intel CPU                 | [CPU 概览](/0002_Hardware_CPU)、[CPU 历史](/0289_Hardware_CPU_History)、[指令集](/0355_Hardware_CPU_ISA)、[寄存器](/0356_Hardware_CPU_Registers)、[汇编入门](/0357_Hardware_CPU_Assembly)、[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)、[流水线](/0359_Hardware_CPU_Pipeline)、[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)、[前端与后端](/0361_Hardware_CPU_FrontBack)、[执行端口](/0362_Hardware_CPU_Ports)、[分支预测](/0219_Hardware_CPU_BP)、[超线程](/0295_Hardware_CPU_HT)、[多核与多路](/0363_Hardware_CPU_MultiCore)、[Hybrid 架构](/0302_Hardware_CPU_Hybrid)、[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)、[Intel CPU](/0003_Hardware_CPU_Intel)、[代号与产品线](/0365_Hardware_CPU_Intel_Codename)、[Xeon 与 Core](/0366_Hardware_CPU_Intel_XeonCore)、[NPU](/0367_Hardware_CPU_Intel_NPU)、[内存模型](/0408_Hardware_CPU_MemoryModel)、[原子操作](/0409_Hardware_CPU_Atomics)、[定时器](/0427_Hardware_CPU_Timer)、[功耗管理](/0415_Hardware_CPU_PowerMgmt)、[安全](/0418_Hardware_CPU_Security)、[虚拟化](/0417_Hardware_CPU_Virtualization)、[微码](/0434_Hardware_CPU_Microcode)、[AMD CPU](/0431_Hardware_CPU_AMD)、[ARM CPU](/0432_Hardware_CPU_ARM) |
| 内存与存储  | 缓存、内存、虚拟内存、存储                            | [Cache](/0016_Hardware_CPU_Cache)、[缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)、[Cache Line](/0369_Hardware_CPU_Cache_Line)、[缓存一致性](/0370_Hardware_CPU_Cache_Coherence)、[缓存替换](/0371_Hardware_CPU_Cache_Replacement)、[Memory](/0004_Hardware_Memory)、[DDR 与通道](/0372_Hardware_Memory_DDR)、[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)、[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)、[大页](/0375_Hardware_Memory_HugePage)、[HBM](/0376_Hardware_Memory_HBM)、[NUMA](/0158_Hardware_NUMA)、[存储](/0312_Hardware_Storage)、[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)、[NVMe](/0378_Hardware_Storage_NVMe)、[RAID](/0379_Hardware_Storage_RAID)、[预取](/0433_Hardware_CPU_Cache_Prefetch)、[内存 ECC](/0414_Hardware_Memory_ECC)、[CXL](/0422_Hardware_Memory_CXL)、[存储 I/O 栈](/0419_Hardware_Storage_IOStack)、[文件系统](/0435_Hardware_Storage_Filesystem)、[SSD FTL](/0436_Hardware_Storage_FTL)                                                                                                                                                                                                      |
| SIMD   | 向量化指令、各扩展、编程与检测                          | [SIMD 概览](/0007_Hardware_SIMD)、[SIMD 原理](/0008_Hardware_SIMD_原理)、[SSE](/0380_Hardware_SIMD_SSE)、[AVX](/0009_Hardware_SIMD_AVX)、[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)、[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)、[AVX10](/0383_Hardware_SIMD_AVX_AVX10)、[AMX](/0384_Hardware_SIMD_AMX)、[VNNI](/0385_Hardware_SIMD_VNNI)、[intrinsics](/0386_Hardware_SIMD_Intrinsics)、[自动向量化](/0387_Hardware_SIMD_AutoVec)、[cpuid](/0388_Hardware_SIMD_CPUID)、[AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)、[ARM NEON 与 SVE](/0416_Hardware_SIMD_ARM)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| GPU    | GPU 架构、执行模型、显存、NVIDIA 与 Intel GPU、GPU 编程 | [GPU 概览](/0218_Hardware_GPU)、[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)、[SIMT 执行模型](/0390_Hardware_GPU_SIMT)、[显存与带宽](/0391_Hardware_GPU_Memory)、[GPU Metrics](/0280_Hardware_GPU_Metrics)、[NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)、[CUDA](/0392_Hardware_GPU_NVIDIA_CUDA)、[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)、[Intel GPU 概览](/0005_Hardware_GPU_iGPU)、[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)、[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)、[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)、[Vulkan Compute](/0396_Hardware_GPU_Vulkan)、[GPU 优化](/0413_Hardware_GPU_Optimize)、[Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)、[GPU 互连](/0421_Hardware_GPU_Interconnect)、[AMD GPU](/0437_Hardware_GPU_AMD)、[Apple GPU](/0438_Hardware_GPU_Apple)、[GPU 虚拟化](/0439_Hardware_GPU_Virtualization)、[媒体引擎](/0440_Hardware_GPU_MediaEngine)、[专用加速器](/0441_Hardware_Accelerator)                                                                                                                                                                                                  |
| 监测与工具  | 性能计数器、功耗、GPU 工具、硬件信息                     | [PMU](/0243_Hardware_PMUs)、[RAPL 功耗](/0398_Hardware_PMUs_RAPL)、[turbostat](/0399_Hardware_PMUs_Turbostat)、[PTAT](/0328_Hardware_PTAT)、[GPU 工具概览](/0153_Hardware_GPU_iGPU_Tools)、[XPU Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)、[硬件信息](/0400_Hardware_Info)、[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)、[CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)、[perf 实战](/0410_Hardware_PMUs_Perf)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 计算库与负载 | 数学库、深度学习库、性能分析与基准                        | [BLAS](/0179_X_BLAS)、[LAPACK](/0180_X_LAPACK)、[oneMKL](/0403_X_BLAS_oneMKL)、[oneDNN](/0404_Programing_Library_oneDNN)、[iso3dfd](/0209_X_iso3dfd)、[性能分析与基准](/0405_Hardware_Perf)、[Roofline 模型](/0406_Hardware_Perf_Roofline)、[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)、[GPU 计算库](/0446_Hardware_Lib_GPU)、[FFT 库](/0447_Hardware_Lib_FFT)、[标准基准套件](/0448_Hardware_Perf_Suites)、[LLM 推理基准](/0449_Hardware_Perf_LLMBench)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| 网络与互连  | 网卡、RDMA、板级与系统互连                          | [网卡 NIC](/0442_Hardware_Network_NIC)、[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)、[板级互连](/0444_Hardware_Board_Interconnect)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| 实战与选型  | 优化实战、排障、选型、配置、功耗散热                       | [实战总览](/0411_Hardware_Practice)、[GEMM 优化演进](/0412_Hardware_Practice_GEMM)、[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)、[硬件选型指南](/0450_Hardware_Practice_Selection)、[系统配置清单](/0451_Hardware_Practice_Config)、[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

表中三列：「主题」对应路线图的章节，「内容」说明该主题关心的问题，「入口」列出已有的文章，可以从这里按顺序阅读。

## 从软件视角看硬件

写出高性能程序，关键是看清**瓶颈在哪里**。常见的瓶颈和对应的知识：

| 瓶颈      | 表现            | 相关知识            |
| ------- | ------------- | --------------- |
| 计算受限    | 核心满载、IPC 高    | 流水线、SIMD、多核并行   |
| 访存受限    | 核心在等数据、缓存未命中多 | Cache、内存带宽、NUMA |
| 分支受限    | 分支预测失败多       | 分支预测            |
| I/O 受限  | CPU 空闲但等磁盘/网络 | 存储、PCIe、DMA     |
| 功耗/温度受限 | 频率下降          | 功耗、睿频、散热        |

表中三列：「瓶颈」是类型，「表现」是现象，「相关知识」指向本系列相应主题。定位瓶颈需要借助 [PMU](/0243_Hardware_PMUs)
等性能计数器和
[VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)、[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)
等工具。

## Reference

  - Hennessy & Patterson, *Computer Architecture: A Quantitative
    Approach*
  - Patterson & Hennessy, *Computer Organization and Design*
  - [What Every Programmer Should Know About
    Memory](https://www.akkadia.org/drepper/cpumemory.pdf)
