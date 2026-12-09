-----

| Title     | Hardware RoadMap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:34Z`                               |
| Updated @ | `2026-12-09T11:01:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/339) |

-----

# [硬件 RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0339_Hardware_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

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

  - 系统与固件
    
      - [x] [计算机系统层次与抽象](/0717_Hardware_System_Layers)
      - [x] [总线 中断与 DMA](/0717_Hardware_System_Layers)
      - [x] [ACPI 与设备树](/0718_Hardware_Firmware_ACPI)
      - [x] [Secure Boot 与固件签名](/0718_Hardware_Firmware_ACPI)
      - [x] [coreboot 与开源固件](/0718_Hardware_Firmware_ACPI)
      - [x] [电源 PSU 与机箱风道](/0719_Hardware_Board_PowerClock)
      - [x] [时钟 复位与上电时序](/0719_Hardware_Board_PowerClock)

  - 外设与规格阅读
    
      - [x] [如何读懂 CPU 与 GPU 规格表](/0720_Hardware_Spec_Reading)
      - [x] [单位换算 GT/s GB/s GiB 与 Gbps](/0720_Hardware_Spec_Reading)
      - [x] [扩展卡外形 M.2 U.2 EDSFF OCP NIC](/0720_Hardware_Spec_Reading)
      - [x] [厂商术语与命名对照](/0720_Hardware_Spec_Reading)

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

  - 编码与数值
    
      - [x] [多维数组内存布局 行主序与 stride](/0721_Hardware_Data_Layout)
      - [x] [位运算技巧与 popcount](/0721_Hardware_Data_Layout)
      - [x] [校验与纠错 CRC 与 Hamming](/0722_Hardware_Data_Integrity)
      - [x] [哈希与指纹](/0722_Hardware_Data_Integrity)
      - [x] [变长整数与压缩编码](/0722_Hardware_Data_Integrity)
      - [x] [十进制浮点与 BCD](/0723_Hardware_Precision_Advanced)
      - [x] [Posit 与块浮点](/0723_Hardware_Precision_Advanced)
      - [x] [随机舍入与 Kahan 求和](/0723_Hardware_Precision_Advanced)
      - [x] [浮点异常 FTZ 与 DAZ](/0723_Hardware_Precision_Advanced)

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

  - 微架构进阶
    
      - [x] [寄存器重命名与 ROB](/0724_Hardware_CPU_Microarch_Core)
      - [x] [uop Cache 与循环流检测](/0724_Hardware_CPU_Microarch_Core)
      - [x] [分支预测器 TAGE 与 BTB](/0724_Hardware_CPU_Microarch_Core)
      - [x] [推测执行与恢复](/0724_Hardware_CPU_Microarch_Core)
      - [x] [访存单元 Load Store Buffer](/0724_Hardware_CPU_Microarch_Core)
      - [x] [中断 异常与特权级](/0725_Hardware_CPU_Privilege)
      - [x] [系统调用与上下文切换开销](/0725_Hardware_CPU_Privilege)
      - [x] [MMU 与页表遍历硬件](/0725_Hardware_CPU_Privilege)
      - [x] [IOMMU](/0725_Hardware_CPU_Privilege)

  - 其他指令集与厂商
    
      - [x] [RISC-V](/0726_Hardware_CPU_ISA_RISCV)
      - [x] [国产 CPU 鲲鹏 龙芯 海光 飞腾](/0726_Hardware_CPU_ISA_RISCV)
      - [x] [Intel 微架构演进](/0727_Hardware_CPU_Evolution)
      - [x] [AMD Zen 微架构演进](/0727_Hardware_CPU_Evolution)
      - [x] [专用指令 AES-NI CLMUL SHA BMI](/0727_Hardware_CPU_Evolution)

  - 可靠性与调试
    
      - [x] [MCA 与 RAS](/0728_Hardware_CPU_RAS)
      - [x] [CPU 勘误 Errata](/0728_Hardware_CPU_RAS)
      - [x] [Intel PT 与 LBR](/0728_Hardware_CPU_RAS)
      - [x] [硬件调试 JTAG 与 DCI](/0729_Hardware_CPU_Debug)
      - [x] [机密计算 SGX TDX SEV](/0729_Hardware_CPU_Debug)

  - 系统与调度
    
      - [x] [内核调度器与硬件拓扑感知](/0730_Hardware_CPU_Scheduling)
      - [x] [中断亲和与 IRQ 均衡](/0730_Hardware_CPU_Scheduling)
      - [x] [实时性 PREEMPT\_RT 与延迟抖动](/0730_Hardware_CPU_Scheduling)
      - [x] [核隔离 isolcpus 与 nohz\_full](/0730_Hardware_CPU_Scheduling)
      - [x] [虚拟化下的 vCPU 与 steal time](/0731_Hardware_CPU_Perf_Model)
      - [x] [CPI IPC 与 Amdahl 定律的硬件视角](/0731_Hardware_CPU_Perf_Model)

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

  - DRAM 与内存系统
    
      - [x] [DRAM 原理 Bank Row 与刷新](/0732_Hardware_Memory_DRAM)
      - [x] [内存控制器与调度](/0732_Hardware_Memory_DRAM)
      - [x] [内存训练与 SPD XMP](/0732_Hardware_Memory_DRAM)
      - [x] [RowHammer](/0732_Hardware_Memory_DRAM)
      - [x] [LPDDR 与 GDDR](/0733_Hardware_Memory_Types)
      - [x] [持久内存与 NVDIMM](/0733_Hardware_Memory_Types)
      - [x] [3D V-Cache 与大容量缓存](/0733_Hardware_Memory_Types)
      - [x] [缓存与带宽分配 RDT CAT MBA](/0733_Hardware_Memory_Types)
      - [x] [非临时存储与写合并](/0733_Hardware_Memory_Types)

  - 存储进阶
    
      - [x] [SPDK 与 io\_uring](/0734_Hardware_Storage_Advanced)
      - [x] [NVMe-oF](/0734_Hardware_Storage_Advanced)
      - [x] [ZNS 与 KV SSD](/0734_Hardware_Storage_Advanced)
      - [x] [DAX 与直通访问](/0734_Hardware_Storage_Advanced)
      - [x] [SMART 与 nvme-cli 健康监测](/0735_Hardware_Storage_Operations)
      - [x] [分布式存储硬件选型](/0735_Hardware_Storage_Operations)
      - [x] [磁带与冷存储](/0735_Hardware_Storage_Operations)

  - 内存管理进阶
    
      - [x] [内存碎片与 THP 压缩](/0736_Hardware_Memory_Management)
      - [x] [swap zswap 与 zram](/0736_Hardware_Memory_Management)
      - [x] [NUMA balancing 与页迁移](/0736_Hardware_Memory_Management)
      - [x] [内存错误注入与测试 memtest](/0737_Hardware_Memory_Measure)
      - [x] [内存带宽与延迟的测量方法](/0737_Hardware_Memory_Measure)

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

  - 向量扩展进阶
    
      - [x] [AVX-512 子集与降频](/0738_Hardware_SIMD_Advanced)
      - [x] [Gather Scatter 与掩码性能](/0738_Hardware_SIMD_Advanced)
      - [x] [SVE2 与 SME](/0738_Hardware_SIMD_Advanced)
      - [x] [RISC-V Vector](/0738_Hardware_SIMD_Advanced)
      - [x] [WebAssembly SIMD](/0739_Hardware_SIMD_Portable)
      - [x] [可移植 SIMD 库 Highway xsimd](/0739_Hardware_SIMD_Portable)
      - [x] [手写汇编 Kernel 案例](/0739_Hardware_SIMD_Portable)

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

  - GPU 微架构进阶
    
      - [x] [Warp 调度与寄存器文件](/0740_Hardware_GPU_Microarch)
      - [x] [共享内存 Bank 与 L2 缓存](/0740_Hardware_GPU_Microarch)
      - [x] [Tensor Core 代际对比](/0740_Hardware_GPU_Microarch)
      - [x] [光线追踪单元](/0740_Hardware_GPU_Microarch)
      - [x] [统一内存与页迁移](/0741_Hardware_GPU_MultiGPU)
      - [x] [NVSwitch 与多 GPU 拓扑](/0741_Hardware_GPU_MultiGPU)
      - [x] [MIG 与 MPS](/0741_Hardware_GPU_MultiGPU)

  - GPU 软件与优化
    
      - [x] [CUDA Stream 与 Graph](/0742_Hardware_GPU_Software)
      - [x] [FlashAttention 与硬件亲和算法](/0742_Hardware_GPU_Software)
      - [x] [Triton 与 CUTLASS 入门](/0742_Hardware_GPU_Software)
      - [x] [Metal 与 WebGPU](/0743_Hardware_GPU_DebugTools)
      - [x] [Nsight 与 ROCm 剖析工具](/0743_Hardware_GPU_DebugTools)
      - [x] [GPU 调试与错误排查](/0743_Hardware_GPU_DebugTools)

  - 加速器进阶
    
      - [x] [TPU 与 XLA](/0744_Hardware_Accelerator_Advanced)
      - [x] [端侧 NPU 架构与编译](/0744_Hardware_Accelerator_Advanced)
      - [x] [FPGA 入门与 HLS](/0744_Hardware_Accelerator_Advanced)
      - [x] [存算一体](/0744_Hardware_Accelerator_Advanced)
      - [x] [晶圆级与数据流芯片](/0744_Hardware_Accelerator_Advanced)

  - 大模型与 GPU 硬件
    
      - [x] [FP4 与 NVFP4 MXFP4](/0745_Hardware_GPU_LLM_Architecture)
      - [x] [结构化稀疏 2:4](/0745_Hardware_GPU_LLM_Architecture)
      - [x] [Hopper 与 Blackwell 架构](/0745_Hardware_GPU_LLM_Architecture)
      - [x] [Intel Gaudi 与 Arc 独显](/0746_Hardware_GPU_LLM_Platform)
      - [x] [GPU 功耗 DVFS 与降频原因](/0746_Hardware_GPU_LLM_Platform)
      - [x] [参考服务器 HGX DGX 形态](/0746_Hardware_GPU_LLM_Platform)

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

  - 观测进阶
    
      - [x] [pcm 与 Intel VTune 平台视图](/0747_Hardware_Tools_Observability)
      - [x] [eBPF 与 bpftrace 观测硬件事件](/0747_Hardware_Tools_Observability)
      - [x] [DCGM 与 GPU 集群监控](/0747_Hardware_Tools_Observability)
      - [x] [Prometheus 采集硬件指标](/0747_Hardware_Tools_Observability)
      - [x] [rasdaemon 与 MCE 日志](/0748_Hardware_Tools_Measurement)
      - [x] [整机功率计与测量方法](/0748_Hardware_Tools_Measurement)
      - [x] [Windows 工具 perfmon WPA
        ETW](/0748_Hardware_Tools_Measurement)
      - [x] [温度 红外与热成像](/0748_Hardware_Tools_Measurement)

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

  - 库与编译器进阶
    
      - [x] [BLAS 实现原理 GotoBLAS](/0749_Hardware_Lib_Math)
      - [x] [稀疏计算库](/0749_Hardware_Lib_Math)
      - [x] [随机数与压缩加密库的硬件加速](/0749_Hardware_Lib_Math)
      - [x] [深度学习编译器 TVM XLA MLIR](/0750_Hardware_Lib_Compiler)
      - [x] [推理引擎对比](/0750_Hardware_Lib_Compiler)
      - [x] [编译选项与 -march](/0750_Hardware_Lib_Compiler)

  - 基准进阶
    
      - [x] [NAS Parallel Benchmarks](/0751_Hardware_Perf_Benchmarks)
      - [x] [MLPerf 子项详解](/0751_Hardware_Perf_Benchmarks)
      - [x] [Geekbench 与消费级跑分解读](/0751_Hardware_Perf_Benchmarks)
      - [x] [基准结果统计与可复现性](/0751_Hardware_Perf_Benchmarks)

## 9 网络与互连

  - 网络
    
      - [x] [网卡 NIC](/0442_Hardware_Network_NIC)
      - [x] [RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)

  - 系统互连（参见各章）
    
      - [x] [板级互连](/0444_Hardware_Board_Interconnect)
      - [x] [GPU 互连](/0421_Hardware_GPU_Interconnect)
      - [x] [CXL](/0422_Hardware_Memory_CXL)

  - 网络进阶
    
      - [x] [TCP 协议栈性能与拥塞控制](/0752_Hardware_Network_Stack)
      - [x] [DPDK 与 XDP](/0752_Hardware_Network_Stack)
      - [x] [数据中心网络拓扑 Fat-Tree](/0752_Hardware_Network_Stack)
      - [x] [InfiniBand 子网与路由](/0752_Hardware_Network_Stack)
      - [x] [Ultra Ethernet](/0753_Hardware_Network_Advanced)
      - [x] [PTP 时钟同步](/0753_Hardware_Network_Advanced)
      - [x] [光模块与线缆](/0753_Hardware_Network_Advanced)
      - [x] [SmartNIC 与 DPU 编程](/0753_Hardware_Network_Advanced)

## 10 实战与选型

  - 实战
    
      - [x] [实战总览](/0411_Hardware_Practice)
      - [x] [GEMM 优化演进](/0412_Hardware_Practice_GEMM)
      - [x] [硬件问题排查](/0423_Hardware_Practice_Troubleshooting)

  - 选型与配置
    
      - [x] [硬件选型指南](/0450_Hardware_Practice_Selection)
      - [x] [系统配置清单](/0451_Hardware_Practice_Config)
      - [x] [功耗与散热实战](/0452_Hardware_Practice_PowerThermal)

  - 运维与工程
    
      - [x] [容量规划与性能预算](/0754_Hardware_Practice_Operations)
      - [x] [虚拟化性能调优 vCPU 绑定与大页](/0754_Hardware_Practice_Operations)
      - [x] [容器 cgroup 与硬件隔离](/0754_Hardware_Practice_Operations)
      - [x] [固件升级与回滚流程](/0754_Hardware_Practice_Operations)
      - [x] [故障案例库](/0755_Hardware_Practice_Deployment)
      - [x] [嵌入式与边缘 Jetson 树莓派](/0755_Hardware_Practice_Deployment)
      - [x] [云上实例类型与裸金属](/0755_Hardware_Practice_Deployment)

## 11 芯片与制造

  - 芯片设计
      - [x] [数字电路基础 门 触发器 时序](/0756_Hardware_Chip_Design)
      - [x] [RTL 与 EDA 流程](/0756_Hardware_Chip_Design)
      - [x] [流片 良率与 Binning](/0756_Hardware_Chip_Design)
      - [x] [SoC 与总线 AXI](/0756_Hardware_Chip_Design)
  - 制造与封装
      - [x] [制程节点与晶体管 FinFET GAA](/0757_Hardware_Chip_Manufacturing)
      - [x] [Chiplet 与先进封装](/0757_Hardware_Chip_Manufacturing)
      - [x] [摩尔定律与 Dennard 缩放](/0757_Hardware_Chip_Manufacturing)
      - [x] [供电 背面供电](/0757_Hardware_Chip_Manufacturing)
  - 前沿
      - [x] [光互连与硅光](/0758_Hardware_Chip_Frontier)
      - [x] [量子计算基础](/0758_Hardware_Chip_Frontier)
      - [x] [神经形态计算](/0758_Hardware_Chip_Frontier)

## 12 数据中心与可靠性

  - 数据中心
      - [x] [机架与供电 PDU](/0759_Hardware_Datacenter_Infra)
      - [x] [PUE 与制冷 风冷与液冷](/0759_Hardware_Datacenter_Infra)
      - [x] [服务器形态 1U 2U OAM](/0759_Hardware_Datacenter_Infra)
      - [x] [机队管理与固件合规](/0759_Hardware_Datacenter_Infra)
  - 可靠性
      - [x] [MTBF 与故障率](/0760_Hardware_Datacenter_Reliability)
      - [x] [静默数据错误](/0760_Hardware_Datacenter_Reliability)
      - [x] [预测性维护](/0760_Hardware_Datacenter_Reliability)
      - [x] [能效与碳排放](/0760_Hardware_Datacenter_Reliability)
  - 成本
      - [x] [TCO 计算案例](/0761_Hardware_Datacenter_Cost)
      - [x] [采购与生命周期](/0761_Hardware_Datacenter_Cost)

## 13 AI 系统与硬件

  - 训练
      - [x] [训练显存构成 参数 梯度 优化器 激活](/0762_Hardware_AI_Training_Memory)
      - [x] [混合精度训练与硬件支持](/0762_Hardware_AI_Training_Memory)
      - [x] [数据并行 张量并行 流水并行 与互连需求](/0763_Hardware_AI_Training_Parallel)
      - [x] [集合通信 AllReduce 与带宽模型](/0763_Hardware_AI_Training_Parallel)
      - [x] [激活重计算与显存换算力](/0762_Hardware_AI_Training_Memory)
      - [x] [训练稳定性 掉卡 慢节点与检查点](/0763_Hardware_AI_Training_Parallel)
  - 推理
      - [x] [Prefill 与 Decode
        的硬件特征](/0764_Hardware_AI_Inference_Serving)
      - [x] [KV Cache 管理
        PagedAttention](/0764_Hardware_AI_Inference_Serving)
      - [x] [Continuous Batching
        与调度](/0764_Hardware_AI_Inference_Serving)
      - [x] [投机解码的硬件视角](/0765_Hardware_AI_Inference_Efficiency)
      - [x] [量化的硬件支持矩阵](/0765_Hardware_AI_Inference_Efficiency)
      - [x] [端侧与边缘推理的内存与功耗约束](/0765_Hardware_AI_Inference_Efficiency)
      - [x] [每 token 能耗与成本模型](/0765_Hardware_AI_Inference_Efficiency)
  - 参考
      - [x] [典型模型的算力与带宽需求估算表](/0766_Hardware_AI_Reference)
      - [x] [推理硬件选型案例](/0766_Hardware_AI_Reference)

## 14 安全与可信

  - CPU 侧信道
      - [x] [Spectre 与 Meltdown 原理](/0767_Hardware_Security_SideChannel)
      - [x] [缓解措施与性能代价](/0767_Hardware_Security_SideChannel)
      - [x] [缓存侧信道 Prime+Probe](/0767_Hardware_Security_SideChannel)
  - 可信与固件
      - [x] [TPM 与可信启动](/0768_Hardware_Security_Trust)
      - [x] [硬件信任根](/0768_Hardware_Security_Trust)
      - [x] [固件安全与 BMC 加固](/0768_Hardware_Security_Trust)
      - [x] [内存加密与完整性](/0768_Hardware_Security_Trust)
      - [x] [供应链安全与硬件木马](/0768_Hardware_Security_Trust)
  - 数据安全
      - [x] [磁盘加密与硬件加速](/0769_Hardware_Security_Data)
      - [x] [安全擦除与数据残留](/0769_Hardware_Security_Data)

## 15 外设与移动平台

  - 外设接口
      - [x] [USB 与 Thunderbolt](/0770_Hardware_Peripheral_Interface)
      - [x] [SATA 与 SAS](/0770_Hardware_Peripheral_Interface)
      - [x] [显示接口 HDMI 与
        DisplayPort](/0770_Hardware_Peripheral_Interface)
      - [x] [无线 WiFi 与蓝牙](/0770_Hardware_Peripheral_Interface)
  - 移动与笔记本
      - [x] [笔记本 EC 与电池管理](/0771_Hardware_Mobile_Platform)
      - [x] [ACPI 睡眠状态 S0ix 与 Modern
        Standby](/0771_Hardware_Mobile_Platform)
      - [x] [手机 SoC 与大小核](/0771_Hardware_Mobile_Platform)
      - [x] [嵌入式 SoC 启动与 BSP](/0771_Hardware_Mobile_Platform)
  - 操作系统视角
      - [x] [设备驱动模型](/0772_Hardware_OS_Driver)
      - [x] [Windows 设备管理器 与 WHEA](/0772_Hardware_OS_Driver)
      - [x] [Windows 电源计划与调度](/0772_Hardware_OS_Driver)

## 16 动手实验与方法

  - 微基准实验
      - [x] [测量缓存大小与延迟 指针追逐](/0773_Hardware_Lab_Cache)
      - [x] [测量 TLB 容量](/0773_Hardware_Lab_Cache)
      - [x] [测量分支预测代价](/0773_Hardware_Lab_Cache)
      - [x] [测量 SIMD 与 FMA 吞吐](/0773_Hardware_Lab_Cache)
      - [x] [测量内存带宽随线程数的曲线](/0774_Hardware_Lab_System)
      - [x] [观察 False Sharing](/0774_Hardware_Lab_System)
      - [x] [观察 NUMA 远端访问代价](/0774_Hardware_Lab_System)
      - [x] [观察降频与 Turbo 曲线](/0774_Hardware_Lab_System)
  - 方法
      - [x] [排队论 Little 定律与尾延迟](/0775_Hardware_Lab_Method)
      - [x] [微基准的常见陷阱](/0775_Hardware_Lab_Method)
      - [x] [实验报告与可复现性模板](/0775_Hardware_Lab_Method)

## 17 附录

  - 速查
      - [x] [术语表](/0776_Hardware_Appendix_Cheatsheet)
      - [x] [常用延迟数量级表](/0776_Hardware_Appendix_Cheatsheet)
      - [x] [常用命令速查](/0776_Hardware_Appendix_Cheatsheet)
      - [x] [常见误区](/0776_Hardware_Appendix_Cheatsheet)
  - 资料
      - [x] [推荐书籍与课程](/0777_Hardware_Appendix_Resources)
      - [x] [关键论文清单](/0777_Hardware_Appendix_Resources)
      - [x] [厂商文档导航 Intel AMD NVIDIA
        ARM](/0777_Hardware_Appendix_Resources)

## 18 按目标阅读

  - 阅读路径
      - [x] [路径 A：系统入门](/0453_Hardware_Paths)
      - [x] [路径 B：CPU 优化](/0453_Hardware_Paths)
      - [x] [路径 C：AI 部署](/0453_Hardware_Paths)
      - [x] [路径 D：运维排障](/0453_Hardware_Paths)
      - [x] [路径 E：GPU 计算](/0453_Hardware_Paths)
      - [x] [路径 F：选型](/0453_Hardware_Paths)

## 19 相关 RoadMap

硬件知识与以下 RoadMap 互相补充（这些 RoadMap 中也已回链到本系列的对应文章）：

  - 相关路线
      - [x] [性能优化
        RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)
      - [x] [Linux
        RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)
      - [x] [数学 RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)
      - [x] [AI Wiki
        RoadMap](https://junxnone.github.io/aiwiki/#/0855_RoadMap)
      - [x] [C++ RoadMap](/0335_Programing_CPP_RoadMap)
      - [x] [Python RoadMap](/0333_Programing_Python_RoadMap)
