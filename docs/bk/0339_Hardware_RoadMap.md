-----

| Title     | Hardware RoadMap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-28T14:28:34Z`                               |
| Updated @ | `2026-11-29T16:18:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/339) |

-----

# [硬件 RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/xwiki/0339_Hardware_RoadMap.md&base=https://junxnone.github.io/xwiki/%23)

> 本 RoadMap 按**知识结构**组织（标有「待补充」的分组是已规划、尚未成文的扩展方向）；如果你带着明确目标来（性能优化、AI
> 部署、运维排障、GPU 编程、选型），请先看 [硬件阅读路径](/0453_Hardware_Paths)。相关领域的
> RoadMap 见文末「相关 RoadMap」。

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

  - 系统与固件（待补充）
    
      - [ ] 计算机系统层次与抽象
      - [ ] 总线 中断与 DMA
      - [ ] ACPI 与设备树
      - [ ] Secure Boot 与固件签名
      - [ ] coreboot 与开源固件
      - [ ] 电源 PSU 与机箱风道
      - [ ] 时钟 复位与上电时序

  - 外设与规格阅读（待补充）
    
      - [ ] 如何读懂 CPU 与 GPU 规格表
      - [ ] 单位换算 GT/s GB/s GiB 与 Gbps
      - [ ] 扩展卡外形 M.2 U.2 EDSFF OCP NIC
      - [ ] 厂商术语与命名对照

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

  - 编码与数值（待补充）
    
      - [ ] 多维数组内存布局 行主序与 stride
      - [ ] 位运算技巧与 popcount
      - [ ] 校验与纠错 CRC 与 Hamming
      - [ ] 哈希与指纹
      - [ ] 变长整数与压缩编码
      - [ ] 十进制浮点与 BCD
      - [ ] Posit 与块浮点
      - [ ] 随机舍入与 Kahan 求和
      - [ ] 浮点异常 FTZ 与 DAZ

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

  - 微架构进阶（待补充）
    
      - [ ] 寄存器重命名与 ROB
      - [ ] uop Cache 与循环流检测
      - [ ] 分支预测器 TAGE 与 BTB
      - [ ] 推测执行与恢复
      - [ ] 访存单元 Load Store Buffer
      - [ ] 中断 异常与特权级
      - [ ] 系统调用与上下文切换开销
      - [ ] MMU 与页表遍历硬件
      - [ ] IOMMU

  - 其他指令集与厂商（待补充）
    
      - [ ] RISC-V
      - [ ] 国产 CPU 鲲鹏 龙芯 海光 飞腾
      - [ ] Intel 微架构演进 Golden Cove 到 Lion Cove
      - [ ] AMD Zen 微架构演进
      - [ ] 专用指令 AES-NI CLMUL SHA BMI

  - 可靠性与调试（待补充）
    
      - [ ] MCA 与 RAS
      - [ ] CPU 勘误 Errata
      - [ ] Intel PT 与 LBR
      - [ ] 硬件调试 JTAG 与 DCI
      - [ ] 机密计算 SGX TDX SEV

  - 系统与调度（待补充）
    
      - [ ] 内核调度器与硬件拓扑感知
      - [ ] 中断亲和与 IRQ 均衡
      - [ ] 实时性 PREEMPT\_RT 与延迟抖动
      - [ ] 核隔离 isolcpus 与 nohz\_full
      - [ ] 虚拟化下的 vCPU 与 steal time
      - [ ] CPI IPC 与 Amdahl 定律的硬件视角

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

  - DRAM 与内存系统（待补充）
    
      - [ ] DRAM 原理 Bank Row 与刷新
      - [ ] 内存控制器与调度
      - [ ] 内存训练与 SPD XMP
      - [ ] RowHammer
      - [ ] LPDDR 与 GDDR
      - [ ] 持久内存与 NVDIMM
      - [ ] 3D V-Cache 与大容量缓存
      - [ ] 缓存与带宽分配 RDT CAT MBA
      - [ ] 非临时存储与写合并

  - 存储进阶（待补充）
    
      - [ ] SPDK 与 io\_uring
      - [ ] NVMe-oF
      - [ ] ZNS 与 KV SSD
      - [ ] DAX 与直通访问
      - [ ] SMART 与 nvme-cli 健康监测
      - [ ] 分布式存储硬件选型
      - [ ] 磁带与冷存储

  - 内存管理进阶（待补充）
    
      - [ ] 内存碎片与 THP 压缩
      - [ ] swap zswap 与 zram
      - [ ] NUMA balancing 与页迁移
      - [ ] 内存错误注入与测试 memtest
      - [ ] 内存带宽与延迟的测量方法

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

  - 向量扩展进阶（待补充）
    
      - [ ] AVX-512 子集与降频
      - [ ] Gather Scatter 与掩码性能
      - [ ] SVE2 与 SME
      - [ ] RISC-V Vector
      - [ ] WebAssembly SIMD
      - [ ] 可移植 SIMD 库 Highway xsimd
      - [ ] 手写汇编 Kernel 案例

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

  - GPU 微架构进阶（待补充）
    
      - [ ] Warp 调度与寄存器文件
      - [ ] 共享内存 Bank 与 L2 缓存
      - [ ] Tensor Core 代际对比
      - [ ] 光线追踪单元
      - [ ] 统一内存与页迁移
      - [ ] NVSwitch 与多 GPU 拓扑
      - [ ] MIG 与 MPS

  - GPU 软件与优化（待补充）
    
      - [ ] CUDA Stream 与 Graph
      - [ ] FlashAttention 与硬件亲和算法
      - [ ] Triton 与 CUTLASS 入门
      - [ ] Metal 与 WebGPU
      - [ ] Nsight 与 ROCm 剖析工具
      - [ ] GPU 调试与错误排查

  - 加速器进阶（待补充）
    
      - [ ] TPU 与 XLA
      - [ ] 端侧 NPU 架构与编译
      - [ ] FPGA 入门与 HLS
      - [ ] 存算一体
      - [ ] 晶圆级与数据流芯片

  - 大模型与 GPU 硬件（待补充）
    
      - [ ] FP4 与 NVFP4 MXFP4
      - [ ] 结构化稀疏 2:4
      - [ ] Hopper 与 Blackwell 架构
      - [ ] Intel Gaudi 与 Arc 独显
      - [ ] GPU 功耗 DVFS 与降频原因
      - [ ] 参考服务器 HGX DGX 形态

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

  - 观测进阶（待补充）
    
      - [ ] pcm 与 Intel VTune 平台视图
      - [ ] eBPF 与 bpftrace 观测硬件事件
      - [ ] DCGM 与 GPU 集群监控
      - [ ] Prometheus 采集硬件指标
      - [ ] rasdaemon 与 MCE 日志
      - [ ] 整机功率计与测量方法
      - [ ] Windows 工具 perfmon WPA ETW
      - [ ] 温度 红外与热成像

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

  - 库与编译器进阶（待补充）
    
      - [ ] BLAS 实现原理 GotoBLAS
      - [ ] 稀疏计算库
      - [ ] 随机数与压缩加密库的硬件加速
      - [ ] 深度学习编译器 TVM XLA MLIR
      - [ ] 推理引擎 TensorRT ONNX Runtime OpenVINO
      - [ ] 编译选项与 -march

  - 基准进阶（待补充）
    
      - [ ] NAS Parallel Benchmarks
      - [ ] MLPerf 子项详解
      - [ ] Geekbench 与消费级跑分解读
      - [ ] 基准结果统计与可复现性

## 9 网络与互连

  - 网络
    
      - [x] [网卡 NIC](/0442_Hardware_Network_NIC)
      - [x] [RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)

  - 系统互连（参见各章）
    
      - [x] [板级互连](/0444_Hardware_Board_Interconnect)
      - [x] [GPU 互连](/0421_Hardware_GPU_Interconnect)
      - [x] [CXL](/0422_Hardware_Memory_CXL)

  - 网络进阶（待补充）
    
      - [ ] TCP 协议栈性能与拥塞控制
      - [ ] DPDK 与 XDP
      - [ ] 数据中心网络拓扑 Fat-Tree
      - [ ] InfiniBand 子网与路由
      - [ ] Ultra Ethernet
      - [ ] PTP 时钟同步
      - [ ] 光模块与线缆
      - [ ] SmartNIC 与 DPU 编程

## 10 实战与选型

  - 实战
    
      - [x] [实战总览](/0411_Hardware_Practice)
      - [x] [GEMM 优化演进](/0412_Hardware_Practice_GEMM)
      - [x] [硬件问题排查](/0423_Hardware_Practice_Troubleshooting)

  - 选型与配置
    
      - [x] [硬件选型指南](/0450_Hardware_Practice_Selection)
      - [x] [系统配置清单](/0451_Hardware_Practice_Config)
      - [x] [功耗与散热实战](/0452_Hardware_Practice_PowerThermal)

  - 运维与工程（待补充）
    
      - [ ] 容量规划与性能预算
      - [ ] 虚拟化性能调优 vCPU 绑定与大页
      - [ ] 容器 cgroup 与硬件隔离
      - [ ] 固件升级与回滚流程
      - [ ] 故障案例库
      - [ ] 嵌入式与边缘 Jetson 树莓派
      - [ ] 云上实例类型与裸金属

## 11 芯片与制造（待补充）

  - 芯片设计
      - [ ] 数字电路基础 门 触发器 时序
      - [ ] RTL 与 EDA 流程
      - [ ] 流片 良率与 Binning
      - [ ] SoC 与总线 AXI
  - 制造与封装
      - [ ] 制程节点与晶体管 FinFET GAA
      - [ ] Chiplet 与先进封装
      - [ ] 摩尔定律与 Dennard 缩放
      - [ ] 供电 背面供电
  - 前沿
      - [ ] 光互连与硅光
      - [ ] 量子计算基础
      - [ ] 神经形态计算

## 12 数据中心与可靠性（待补充）

  - 数据中心
      - [ ] 机架与供电 PDU
      - [ ] PUE 与制冷 风冷与液冷
      - [ ] 服务器形态 1U 2U OAM
      - [ ] 机队管理与固件合规
  - 可靠性
      - [ ] MTBF 与故障率
      - [ ] 静默数据错误
      - [ ] 预测性维护
      - [ ] 能效与碳排放
  - 成本
      - [ ] TCO 计算案例
      - [ ] 采购与生命周期

## 13 AI 系统与硬件（待补充）

  - 训练
      - [ ] 训练显存构成 参数 梯度 优化器 激活
      - [ ] 混合精度训练与硬件支持
      - [ ] 数据并行 张量并行 流水并行 与互连需求
      - [ ] 集合通信 AllReduce 与带宽模型
      - [ ] 激活重计算与显存换算力
      - [ ] 训练稳定性 掉卡 慢节点与检查点
  - 推理
      - [ ] Prefill 与 Decode 的硬件特征
      - [ ] KV Cache 管理 PagedAttention
      - [ ] Continuous Batching 与调度
      - [ ] 投机解码的硬件视角
      - [ ] 量化的硬件支持矩阵
      - [ ] 端侧与边缘推理的内存与功耗约束
      - [ ] 每 token 能耗与成本模型
  - 参考
      - [ ] 典型模型的算力与带宽需求估算表
      - [ ] 推理硬件选型案例

## 14 安全与可信（待补充）

  - CPU 侧信道
      - [ ] Spectre 与 Meltdown 原理
      - [ ] 缓解措施与性能代价
      - [ ] 缓存侧信道 Prime+Probe
  - 可信与固件
      - [ ] TPM 与可信启动
      - [ ] 硬件信任根
      - [ ] 固件安全与 BMC 加固
      - [ ] 内存加密与完整性
      - [ ] 供应链安全与硬件木马
  - 数据安全
      - [ ] 磁盘加密与硬件加速
      - [ ] 安全擦除与数据残留

## 15 外设与移动平台（待补充）

  - 外设接口
      - [ ] USB 与 Thunderbolt
      - [ ] SATA 与 SAS
      - [ ] 显示接口 HDMI 与 DisplayPort
      - [ ] 无线 WiFi 与蓝牙
  - 移动与笔记本
      - [ ] 笔记本 EC 与电池管理
      - [ ] ACPI 睡眠状态 S0ix 与 Modern Standby
      - [ ] 手机 SoC 与大小核
      - [ ] 嵌入式 SoC 启动与 BSP
  - 操作系统视角
      - [ ] 设备驱动模型
      - [ ] Windows 设备管理器 与 WHEA
      - [ ] Windows 电源计划与调度

## 16 动手实验与方法（待补充）

  - 微基准实验
      - [ ] 测量缓存大小与延迟 指针追逐
      - [ ] 测量 TLB 容量
      - [ ] 测量分支预测代价
      - [ ] 测量 SIMD 与 FMA 吞吐
      - [ ] 测量内存带宽随线程数的曲线
      - [ ] 观察 False Sharing
      - [ ] 观察 NUMA 远端访问代价
      - [ ] 观察降频与 Turbo 曲线
  - 方法
      - [ ] 排队论 Little 定律与尾延迟
      - [ ] 微基准的常见陷阱
      - [ ] 实验报告与可复现性模板

## 17 附录（待补充）

  - 速查
      - [ ] 术语表
      - [ ] 常用延迟数量级表
      - [ ] 常用命令速查
      - [ ] 常见误区
  - 资料
      - [ ] 推荐书籍与课程
      - [ ] 关键论文清单
      - [ ] 厂商文档导航 Intel AMD NVIDIA ARM

## 18 按目标阅读

| 目标       | 路径入口                                                                 |
| -------- | -------------------------------------------------------------------- |
| 系统入门     | [硬件阅读路径 A](/0453_Hardware_Paths)                                     |
| CPU 性能优化 | [路径 B](/0453_Hardware_Paths)：Roofline → perf → 缓存 → SIMD → 并发 → GEMM |
| AI 推理与部署 | [路径 C](/0453_Hardware_Paths)：精度 → 矩阵单元 → 带宽 → LLM 基准 → 选型            |
| 运维与排障    | [路径 D](/0453_Hardware_Paths)：硬件信息 → 监测 → BMC → 排查                    |
| GPU 计算   | [路径 E](/0453_Hardware_Paths)                                         |
| 选型       | [路径 F](/0453_Hardware_Paths)                                         |

## 19 相关 RoadMap

硬件知识与以下 RoadMap 互相补充（这些 RoadMap 中也已回链到本系列的对应文章）：

| RoadMap                                                                | 相关内容                                                    |
| ---------------------------------------------------------------------- | ------------------------------------------------------- |
| [性能优化 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)          | 剖析工具（perf/VTune/TMA）、缓存与内存优化、向量化、多核并行、GPU 优化；本系列提供其硬件原理 |
| [Linux RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) | 硬件信息命令（lscpu/lspci/dmidecode）、内存管理、NUMA、perf、UEFI 与启动   |
| [数学 RoadMap](https://junxnone.github.io/math/#/0161_RoadMap)           | 浮点与误差、IEEE 754、舍入、定点与量化、算术强度与 Roofline                  |
| [AI Wiki RoadMap](https://junxnone.github.io/aiwiki/#/0855_RoadMap)    | 模型压缩（量化）、部署与推理优化，依赖本系列的精度、矩阵单元与带宽知识                     |
| [C++ RoadMap](/0335_Programing_CPP_RoadMap)                            | 内存模型、原子操作、SIMD、对齐与缓存友好的数据结构                             |
| [Python RoadMap](/0333_Programing_Python_RoadMap)                      | NumPy 向量化、GIL 与多核、性能分析                                  |
