-----

| Title     | Hardware RoadMap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:34Z`                               |
| Updated @ | `2026-11-29T15:43:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/339) |

-----

# 硬件 RoadMap

> 本 RoadMap 按**知识结构**组织；如果你带着明确目标来（性能优化、AI 部署、运维排障、GPU 编程、选型），请先看
> [硬件阅读路径](/0453_Hardware_Paths)。相关领域的 RoadMap 见文末「相关
> RoadMap」。

## 1 入门

  - 总览
      - [x] [硬件概览](/0001_Hardware)
      - [x] [硬件阅读路径（按目标选读）](/0453_Hardware_Paths)
      - [x] [板卡层级](/0323_Hardware_Board)
      - [x] [冯诺依曼结构](/0340_Hardware_VonNeumann)
      - [x] [主板 芯片组与总线](/0341_Hardware_Board_Chipset)
      - [x] [PCIe 基础](/0342_Hardware_PCIe)
  - 固件
      - [x] [BIOS](/0316_X_BIOS)
      - [x] [VMD](/0319_X_BIOS_VMD)
      - [x] [查看 BIOS 版本](/0235_Windows_BIOSInfo)
      - [x] [UEFI](/0343_X_BIOS_UEFI)
      - [x] [BIOS 常用设置](/0344_X_BIOS_Settings)
      - [x] [启动流程](/0424_Hardware_Boot)
  - 板级与平台
      - [x] [板级互连 PCIe I2C SPI](/0444_Hardware_Board_Interconnect)
      - [x] [板级供电](/0425_Hardware_Board_Power)
      - [x] [板级散热](/0426_Hardware_Board_Thermal)
      - [x] [BMC 与带外管理](/0445_Hardware_Management_BMC)

## 2 数据表示

  - 总览
    
      - [x] [数据表示](/0345_Hardware_Data)

  - 数制与编码
    
      - [x] [二进制与十六进制](/0346_Hardware_Data_Binary)
      - [x] [整数与补码](/0347_Hardware_Data_Integer)
      - [x] [字节序](/0348_Hardware_Data_Endian)
      - [x] [字符编码](/0349_Hardware_Data_Charset)
      - [x] [Base64](/0208_X_Base64)
      - [x] [数据对齐与填充](/0429_Hardware_Data_Alignment)

  - 浮点与精度
    
      - [x] [数值精度](/0281_Hardware_Precision)
      - [x] [IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)
      - [x] [FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)
      - [x] [FP8](/0352_Hardware_Precision_FP8)
      - [x] [INT8 与量化](/0353_Hardware_Precision_INT8)
      - [x] [MX 与低比特格式](/0428_Hardware_Precision_MX)
      - [x] [舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)
      - [x] [定点数](/0430_Hardware_Data_FixedPoint)

## 3 CPU

  - 基础
      - [x] [CPU 概览](/0002_Hardware_CPU)
      - [x] [CPU 历史](/0289_Hardware_CPU_History)
      - [x] [指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)
      - [x] [寄存器](/0356_Hardware_CPU_Registers)
      - [x] [汇编入门](/0357_Hardware_CPU_Assembly)
      - [x] [主频 睿频与功耗](/0358_Hardware_CPU_Frequency)
      - [x] [定时器与时间戳 TSC](/0427_Hardware_CPU_Timer)
  - 微架构
      - [x] [流水线](/0359_Hardware_CPU_Pipeline)
      - [x] [超标量与乱序执行](/0360_Hardware_CPU_Superscalar)
      - [x] [分支预测](/0219_Hardware_CPU_BP)
      - [x] [前端与后端](/0361_Hardware_CPU_FrontBack)
      - [x] [执行端口](/0362_Hardware_CPU_Ports)
      - [x] [微码](/0434_Hardware_CPU_Microcode)
  - 多核与线程
      - [x] [超线程](/0295_Hardware_CPU_HT)
      - [x] [Hybrid 架构](/0302_Hardware_CPU_Hybrid)
      - [x] [多核与多路](/0363_Hardware_CPU_MultiCore)
      - [x] [Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)
      - [x] [内存模型与内存屏障](/0408_Hardware_CPU_MemoryModel)
      - [x] [原子操作](/0409_Hardware_CPU_Atomics)
  - 功耗 安全 虚拟化
      - [x] [功耗管理 P-state C-state](/0415_Hardware_CPU_PowerMgmt)
      - [x] [CPU 安全 侧信道与机密计算](/0418_Hardware_CPU_Security)
      - [x] [CPU 虚拟化](/0417_Hardware_CPU_Virtualization)
  - Intel CPU
      - [x] [Intel CPU](/0003_Hardware_CPU_Intel)
      - [x] [P-Core 与 E-Core](/0215_Hardware_CPU_Intel_PECore)
      - [x] [Intel CPU 代号与产品线](/0365_Hardware_CPU_Intel_Codename)
      - [x] [Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)
      - [x] [NPU](/0367_Hardware_CPU_Intel_NPU)
  - 其他架构
      - [x] [AMD CPU Zen 与 Infinity Fabric](/0431_Hardware_CPU_AMD)
      - [x] [ARM CPU](/0432_Hardware_CPU_ARM)

## 4 内存与存储

  - 缓存
      - [x] [Cache](/0016_Hardware_CPU_Cache)
      - [x] [L1 L2 L3 层次](/0368_Hardware_CPU_Cache_Hierarchy)
      - [x] [Cache Line](/0369_Hardware_CPU_Cache_Line)
      - [x] [缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)
      - [x] [缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)
      - [x] [预取 Prefetch](/0433_Hardware_CPU_Cache_Prefetch)
  - 内存
      - [x] [Memory](/0004_Hardware_Memory)
      - [x] [NUMA](/0158_Hardware_NUMA)
      - [x] [DDR 与通道](/0372_Hardware_Memory_DDR)
      - [x] [内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)
      - [x] [虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)
      - [x] [大页](/0375_Hardware_Memory_HugePage)
      - [x] [HBM](/0376_Hardware_Memory_HBM)
      - [x] [内存 ECC 与 RAS](/0414_Hardware_Memory_ECC)
      - [x] [CXL](/0422_Hardware_Memory_CXL)
  - 存储
      - [x] [存储](/0312_Hardware_Storage)
      - [x] [HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)
      - [x] [NVMe](/0378_Hardware_Storage_NVMe)
      - [x] [RAID](/0379_Hardware_Storage_RAID)
      - [x] [存储 I/O 栈](/0419_Hardware_Storage_IOStack)
      - [x] [文件系统](/0435_Hardware_Storage_Filesystem)
      - [x] [SSD FTL 与磨损均衡](/0436_Hardware_Storage_FTL)

## 5 SIMD

  - 基础
      - [x] [SIMD 概览](/0007_Hardware_SIMD)
      - [x] [SIMD 原理](/0008_Hardware_SIMD_原理)
      - [x] [SSE](/0380_Hardware_SIMD_SSE)
  - AVX
      - [x] [AVX](/0009_Hardware_SIMD_AVX)
      - [x] [AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)
      - [x] [AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)
      - [x] [AVX-512](/0382_Hardware_SIMD_AVX_AVX512)
      - [x] [AVX10](/0383_Hardware_SIMD_AVX_AVX10)
      - [x] [AMX](/0384_Hardware_SIMD_AMX)
      - [x] [VNNI](/0385_Hardware_SIMD_VNNI)
  - ARM
      - [x] [ARM NEON 与 SVE](/0416_Hardware_SIMD_ARM)
  - 编程
      - [x] [intrinsics](/0386_Hardware_SIMD_Intrinsics)
      - [x] [自动向量化](/0387_Hardware_SIMD_AutoVec)
      - [x] [CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)
      - [x] [OpenMP
        SIMD](https://junxnone.github.io/opt/#/0025_PARA_OpenMP_SIMD)

## 6 GPU 与加速器

  - 基础
      - [x] [GPU 概览](/0218_Hardware_GPU)
      - [x] [GPU 指标](/0280_Hardware_GPU_Metrics)
      - [x] [GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)
      - [x] [SIMT 执行模型](/0390_Hardware_GPU_SIMT)
      - [x] [显存与带宽](/0391_Hardware_GPU_Memory)
      - [x] [GPU 优化要点](/0413_Hardware_GPU_Optimize)
      - [x] [GPU 互连 NVLink 与 PCIe](/0421_Hardware_GPU_Interconnect)
      - [x] [GPU 虚拟化与分区](/0439_Hardware_GPU_Virtualization)
      - [x] [媒体引擎与视频编解码](/0440_Hardware_GPU_MediaEngine)
  - NVIDIA
      - [x] [NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)
      - [x] [CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)
      - [x] [Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)
      - [x] [nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)
  - AMD 与 Apple
      - [x] [AMD GPU CDNA 与 ROCm](/0437_Hardware_GPU_AMD)
      - [x] [Apple GPU 与统一内存](/0438_Hardware_GPU_Apple)
  - Intel GPU
      - [x] [Intel GPU 概览](/0005_Hardware_GPU_iGPU)
      - [x] [Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)
      - [x] [Intel iGPU](/0317_Hardware_GPU_iGPU_iGPU)
      - [x] [数据中心 GPU](/0223_Hardware_GPU_iGPU_dGPU)
      - [x] [Intel GPU 列表](/0224_Hardware_GPU_iGPU_table)
      - [x] [驱动](/0244_Hardware_GPU_iGPU_Drivers)
      - [x] [Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)
      - [x] [Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)
      - [x] [Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)
      - [x] [Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)
  - GPU 编程
      - [x] [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)
      - [x] [OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)
      - [x] [Vulkan Compute](/0396_Hardware_GPU_Vulkan)
  - 专用加速器
      - [x] [专用加速器概览 TPU NPU FPGA](/0441_Hardware_Accelerator)

## 7 平台工具与监测

  - GPU 工具
      - [x] [GPU 工具概览](/0153_Hardware_GPU_iGPU_Tools)
      - [x]
        [intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)
      - [x]
        [intel-telemetry-tool](/0171_Hardware_GPU_iGPU_Tools_telemetry)
      - [x] [XPU Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)
  - 性能计数与功耗
      - [x] [PMU](/0243_Hardware_PMUs)
      - [x] [perf 实战](/0410_Hardware_PMUs_Perf)
      - [x] [PTAT](/0328_Hardware_PTAT)
      - [x] [RAPL 功耗](/0398_Hardware_PMUs_RAPL)
      - [x] [turbostat](/0399_Hardware_PMUs_Turbostat)
  - 硬件信息
      - [x]
        [硬件信息](https://junxnone.github.io/linux/#/0068_Tools_OS_HardwareInfo)
      - [x] [硬件信息 总览](/0400_Hardware_Info)
      - [x] [lscpu 与 lspci](/0401_Hardware_Info_Lscpu)
      - [x] [CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)
  - 性能分析
      - [x] [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)
      - [x] [TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)

## 8 计算库与基准

  - 数学库
      - [x] [BLAS](/0179_X_BLAS)
      - [x] [LAPACK](/0180_X_LAPACK)
      - [x] [oneMKL](/0403_X_BLAS_oneMKL)
      - [x] [oneDNN](/0404_Programing_Library_oneDNN)
      - [x] [GPU 计算库 cuBLAS ROCm oneAPI](/0446_Hardware_Lib_GPU)
      - [x] [FFT 库](/0447_Hardware_Lib_FFT)
  - 性能模型与基准
      - [x] [性能分析与基准](/0405_Hardware_Perf)
      - [x] [Roofline 模型](/0406_Hardware_Perf_Roofline)
      - [x] [STREAM 带宽测试](/0407_Hardware_Perf_STREAM)
      - [x] [标准基准套件 HPL SPEC MLPerf](/0448_Hardware_Perf_Suites)
      - [x] [LLM 推理基准](/0449_Hardware_Perf_LLMBench)
  - 示例负载
      - [x] [iso3dfd](/0209_X_iso3dfd)

## 9 网络与互连

  - 网络
      - [x] [网卡 NIC](/0442_Hardware_Network_NIC)
      - [x] [RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)
  - 系统互连（参见各章）
      - [x] [板级互连](/0444_Hardware_Board_Interconnect)
      - [x] [GPU 互连](/0421_Hardware_GPU_Interconnect)
      - [x] [CXL](/0422_Hardware_Memory_CXL)

## 10 实战与选型

  - 实战
      - [x] [实战总览](/0411_Hardware_Practice)
      - [x] [GEMM 优化演进](/0412_Hardware_Practice_GEMM)
      - [x] [硬件问题排查](/0423_Hardware_Practice_Troubleshooting)
  - 选型与配置
      - [x] [硬件选型指南](/0450_Hardware_Practice_Selection)
      - [x] [系统配置清单](/0451_Hardware_Practice_Config)
      - [x] [功耗与散热实战](/0452_Hardware_Practice_PowerThermal)

## 11 按目标阅读

| 目标       | 路径入口                                                                 |
| -------- | -------------------------------------------------------------------- |
| 系统入门     | [硬件阅读路径 A](/0453_Hardware_Paths)                                     |
| CPU 性能优化 | [路径 B](/0453_Hardware_Paths)：Roofline → perf → 缓存 → SIMD → 并发 → GEMM |
| AI 推理与部署 | [路径 C](/0453_Hardware_Paths)：精度 → 矩阵单元 → 带宽 → LLM 基准 → 选型            |
| 运维与排障    | [路径 D](/0453_Hardware_Paths)：硬件信息 → 监测 → BMC → 排查                    |
| GPU 计算   | [路径 E](/0453_Hardware_Paths)                                         |
| 选型       | [路径 F](/0453_Hardware_Paths)                                         |

## 12 相关 RoadMap

硬件知识与以下 RoadMap 互相补充（这些 RoadMap 中也已回链到本系列的对应文章）：

| RoadMap                                                                | 相关内容                                                    |
| ---------------------------------------------------------------------- | ------------------------------------------------------- |
| [性能优化 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)          | 剖析工具（perf/VTune/TMA）、缓存与内存优化、向量化、多核并行、GPU 优化；本系列提供其硬件原理 |
| [Linux RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) | 硬件信息命令（lscpu/lspci/dmidecode）、内存管理、NUMA、perf、UEFI 与启动   |
| [数学 RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)           | 浮点与误差、IEEE 754、舍入、定点与量化、算术强度与 Roofline                  |
| [AI Wiki RoadMap](https://junxnone.github.io/aiwiki/#/0855_RoadMap)    | 模型压缩（量化）、部署与推理优化，依赖本系列的精度、矩阵单元与带宽知识                     |
| [C++ RoadMap](/0335_Programing_CPP_RoadMap)                            | 内存模型、原子操作、SIMD、对齐与缓存友好的数据结构                             |
| [Python RoadMap](/0333_Programing_Python_RoadMap)                      | NumPy 向量化、GIL 与多核、性能分析                                  |
| [Shell RoadMap](/0334_Programing_Shell_RoadMap)                        | 系统命令与脚本化采集                                              |
| [开发工具 RoadMap](/0337_Programing_DevTools_RoadMap)                      | 调试器、性能与反汇编工具                                            |
