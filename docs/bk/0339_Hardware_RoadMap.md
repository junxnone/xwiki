-----

| Title     | Hardware RoadMap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:34Z`                               |
| Updated @ | `2026-11-29T12:16:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/339) |

-----

# 硬件 RoadMap

## 1 入门

  - 总览
      - [x] [硬件概览](/0001_Hardware)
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

## 2 数据表示

  - 总览
    
      - [x] [数据表示](/0345_Hardware_Data)

  - 数制与编码
    
      - [x] [二进制与十六进制](/0346_Hardware_Data_Binary)
      - [x] [整数与补码](/0347_Hardware_Data_Integer)
      - [x] [字节序](/0348_Hardware_Data_Endian)
      - [x] [字符编码](/0349_Hardware_Data_Charset)
      - [x] [Base64](/0208_X_Base64)

  - 浮点与精度
    
      - [x] [数值精度](/0281_Hardware_Precision)
      - [x] [IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)
      - [x] [FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)
      - [x] [FP8](/0352_Hardware_Precision_FP8)
      - [x] [INT8 与量化](/0353_Hardware_Precision_INT8)
      - [x] [舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)

## 3 CPU

  - 基础
      - [x] [CPU 概览](/0002_Hardware_CPU)
      - [x] [CPU 历史](/0289_Hardware_CPU_History)
      - [x] [指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)
      - [x] [寄存器](/0356_Hardware_CPU_Registers)
      - [x] [汇编入门](/0357_Hardware_CPU_Assembly)
      - [x] [主频 睿频与功耗](/0358_Hardware_CPU_Frequency)
  - 微架构
      - [x] [流水线](/0359_Hardware_CPU_Pipeline)
      - [x] [超标量与乱序执行](/0360_Hardware_CPU_Superscalar)
      - [x] [分支预测](/0219_Hardware_CPU_BP)
      - [x] [前端与后端](/0361_Hardware_CPU_FrontBack)
      - [x] [执行端口](/0362_Hardware_CPU_Ports)
  - 多核与线程
      - [x] [超线程](/0295_Hardware_CPU_HT)
      - [x] [Hybrid 架构](/0302_Hardware_CPU_Hybrid)
      - [x] [多核与多路](/0363_Hardware_CPU_MultiCore)
      - [x] [Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)
  - Intel CPU
      - [x] [Intel CPU](/0003_Hardware_CPU_Intel)
      - [x] [P-Core 与 E-Core](/0215_Hardware_CPU_Intel_PECore)
      - [x] [Intel CPU 代号与产品线](/0365_Hardware_CPU_Intel_Codename)
      - [x] [Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)
      - [x] [NPU](/0367_Hardware_CPU_Intel_NPU)

## 4 内存与存储

  - 缓存
      - [x] [Cache](/0016_Hardware_CPU_Cache)
      - [x] [L1 L2 L3 层次](/0368_Hardware_CPU_Cache_Hierarchy)
      - [x] [Cache Line](/0369_Hardware_CPU_Cache_Line)
      - [x] [缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)
      - [x] [缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)
  - 内存
      - [x] [Memory](/0004_Hardware_Memory)
      - [x] [NUMA](/0158_Hardware_NUMA)
      - [x] [DDR 与通道](/0372_Hardware_Memory_DDR)
      - [x] [内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)
      - [x] [虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)
      - [x] [大页](/0375_Hardware_Memory_HugePage)
      - [x] [HBM](/0376_Hardware_Memory_HBM)
  - 存储
      - [x] [存储](/0312_Hardware_Storage)
      - [x] [HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)
      - [x] [NVMe](/0378_Hardware_Storage_NVMe)
      - [x] [RAID](/0379_Hardware_Storage_RAID)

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
  - 编程
      - [x] [intrinsics](/0386_Hardware_SIMD_Intrinsics)
      - [x] [自动向量化](/0387_Hardware_SIMD_AutoVec)
      - [x] [CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)
      - [x] [OpenMP
        SIMD](https://junxnone.github.io/opt/#/0025_PARA_OpenMP_SIMD)

## 6 GPU

  - 基础
      - [x] [GPU 概览](/0218_Hardware_GPU)
      - [x] [GPU 指标](/0280_Hardware_GPU_Metrics)
      - [x] [GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)
      - [x] [SIMT 执行模型](/0390_Hardware_GPU_SIMT)
      - [x] [显存与带宽](/0391_Hardware_GPU_Memory)
  - NVIDIA
      - [x] [NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)
      - [x] [CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)
      - [x] [nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)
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

## 8 计算库与负载

  - 数学库
      - [x] [BLAS](/0179_X_BLAS)
      - [x] [LAPACK](/0180_X_LAPACK)
      - [x] [oneMKL](/0403_X_BLAS_oneMKL)
      - [x] [oneDNN](/0404_Programing_Library_oneDNN)
  - 示例负载
      - [x] [iso3dfd](/0209_X_iso3dfd)
      - [x] [性能分析与基准](/0405_Hardware_Perf)
      - [x] [Roofline 模型](/0406_Hardware_Perf_Roofline)
      - [x] [STREAM 带宽测试](/0407_Hardware_Perf_STREAM)
