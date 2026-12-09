-----

| Title     | Hardware Spec Reading                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:46:58Z`                               |
| Updated @ | `2026-12-09T10:55:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/720) |

-----

# 规格表单位外形与术语

看硬件资料时，80%
的困惑来自三类问题：规格表上的数字到底指什么，单位怎么换算，同一个东西各家叫法不同。本文给出读规格表的方法、常见单位换算、扩展卡外形一览与厂商术语对照。带宽与延迟的数量级见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》，PCIe
见《[PCIe 基础](/0342_Hardware_PCIe)》。

## 如何读懂 CPU 与 GPU 规格表

**CPU 规格表**常见字段：

| 字段              | 看什么                                                                       | 注意                                                                 |
| --------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| 核心数 / 线程数       | 物理核与逻辑线程，Hybrid CPU 区分 P 核与 E 核，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》 | 线程数不等于并行能力，见《[超线程](/0295_Hardware_CPU_HT)》                         |
| 基础频率 / 最大睿频     | 保证与峰值频率，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                       | 睿频是**单核或少核**峰值，全核负载更低                                              |
| TDP / PL1 / PL2 | 热设计功耗与持续、短时功耗上限                                                           | TDP 不等于实际功耗，主板可放宽限制                                                |
| 缓存              | L1 L2 L3 大小，是否共享                                                          | 每核与总量易混淆，见《[L1 L2 L3 层次](/0368_Hardware_CPU_Cache_Hierarchy)》      |
| 内存支持            | 类型、通道数、最大频率与容量                                                            | 每通道带宽乘通道数才是理论带宽，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》            |
| PCIe            | 版本与通道数（lanes）                                                             | 通道数是 CPU 直连的数量，芯片组另算                                               |
| 指令集扩展           | AVX2、AVX-512、AMX 等                                                        | 见《[SIMD 概览](/0007_Hardware_SIMD)》                                  |
| 制程与封装           | 工艺节点、插座、是否 chiplet                                                        | 节点名称是营销命名，不同厂商不可直接比较，见《[制程与封装](/0757_Hardware_Chip_Manufacturing)》 |

表中三列：「字段」是项目，「看什么」是含义，「注意」是常见误读。

**GPU 规格表**常见字段：

| 字段                        | 看什么                                                         |
| ------------------------- | ----------------------------------------------------------- |
| 流处理器 / CUDA 核 / Xe 核 / CU | 并行单元数量，不同厂商定义不同，不能直接跨厂比较                                    |
| 显存容量与类型                   | GDDR 或 HBM，见《[HBM](/0376_Hardware_Memory_HBM)》              |
| 显存位宽与带宽                   | 带宽 = 位宽/8 × 每引脚速率                                           |
| 峰值算力                      | 按数据类型分列（FP32、FP16、BF16、INT8、FP8），稀疏与否是否标注                   |
| Tensor/矩阵单元算力             | 见《[Tensor Core](/0420_Hardware_GPU_NVIDIA_TensorCore)》      |
| 互连                        | NVLink、PCIe 代数，见《[GPU 互连](/0421_Hardware_GPU_Interconnect)》 |
| 功耗                        | TDP 或 TBP（整板功耗）                                             |

表中两列：「字段」与「看什么」。**读峰值算力要看三点**：数据类型、是否含稀疏加速、是否是 Boost
频率下的理论值；实际可达性能用《[Roofline
模型](/0406_Hardware_Perf_Roofline)》估算。

## 单位换算 GT/s GB/s GiB 与 Gbps

| 单位          | 含义                       | 换算                                                    |
| ----------- | ------------------------ | ----------------------------------------------------- |
| bit / Byte  | 位与字节                     | 1 B = 8 bit                                           |
| Gbps        | 每秒吉比特，网络常用               | 10 Gbps ≈ 1.25 GB/s（忽略协议开销）                           |
| GB/s        | 每秒吉字节，内存与存储常用            | —                                                     |
| GB 与 GiB    | 十进制 $10^9$ 与二进制 $2^{30}$ | 1 GiB ≈ 1.074 GB，硬盘厂商用 GB，操作系统常用 GiB                  |
| MT/s 与 GT/s | 每秒百万或十亿次**传输**（transfer） | 链路速率，不等于字节速率                                          |
| MHz         | 时钟频率                     | DDR 为双倍数据率，DDR5-6400 的 I/O 时钟是 3200 MHz，传输率 6400 MT/s |

表中三列：「单位」是符号，「含义」是定义，「换算」是关系。**带宽计算**：传输率乘位宽除 8。例如 DDR5-6400 每通道 64
位数据宽度：$6400\\ \\text{MT/s} \\times 64\\ \\text{bit} / 8 =
51.2\\ \\text{GB/s}$。PCIe 要再考虑**编码开销**：PCIe 3.0 用 128b/130b，每通道 8 GT/s 约
0.985 GB/s 单向；PCIe 4.0 为 16 GT/s，约 1.97 GB/s，$x16$ 约 31.5 GB/s。10GbE
等网络链路的有效吞吐还要扣除帧头与协议开销，见《[网络性能指标](/0601_Network_Performance_Metrics)》。

## 扩展卡外形 M.2 U.2 EDSFF OCP NIC

| 外形                    | 用途                | 特点                                                                   |
| --------------------- | ----------------- | -------------------------------------------------------------------- |
| M.2                   | SSD、WiFi 卡        | 长度由型号后缀决定（如 2280 表示 22 mm 宽 80 mm 长），键位 B、M 决定接口，NVMe 走 PCIe，也可 SATA |
| U.2（SFF-8639）         | 企业 SSD            | 2.5 英寸、热插拔，PCIe x4                                                   |
| U.3                   | 兼容 U.2 的三模接口      | 同一背板接 SAS、SATA、NVMe                                                  |
| EDSFF（E1.S、E1.L、E3.S） | 数据中心新一代 SSD 外形    | 更好的散热与密度，面向 PCIe 5.0 及以上                                             |
| PCIe 插卡（HHHL、FHFL）    | 网卡、加速卡            | 半高半长、全高全长                                                            |
| OCP NIC 3.0           | 开放计算项目的网卡规格       | 小外形、免工具维护，SFF 与 TSFF                                                 |
| OAM                   | 加速器模块（如 AI 加速器）   | 面向 OCP 的加速模块外形                                                       |
| SXM                   | NVIDIA 服务器 GPU 模块 | 板载焊接式，通过 NVLink 互连，见《[GPU 互连](/0421_Hardware_GPU_Interconnect)》      |

表中三列：「外形」是名称，「用途」是对应产品，「特点」是区别。选型时同时核对**物理外形、接口协议与背板支持**。

## 厂商术语与命名对照

| 概念        | Intel             | AMD                   | NVIDIA      | Arm / 其他          |
| --------- | ----------------- | --------------------- | ----------- | ----------------- |
| 通用核心      | P-Core / E-Core   | Zen / Zen c           | —           | Cortex-A、Neoverse |
| 超线程       | Hyper-Threading   | SMT                   | —           | SMT（部分）           |
| 向量扩展      | AVX、AMX           | AVX、（AVX-512 自 Zen 4） | —           | NEON、SVE          |
| GPU 计算单元  | Xe 核（EU/XMX）      | CU（计算单元）              | SM          | Mali 核心           |
| 矩阵加速      | XMX、AMX           | Matrix Core           | Tensor Core | SME               |
| 互连        | UPI、Ring/Mesh     | Infinity Fabric       | NVLink      | CCIX、CHI          |
| 软件栈       | oneAPI、Level Zero | ROCm、HIP              | CUDA        | —                 |
| 内存加密/机密计算 | SGX、TDX           | SEV                   | —           | CCA               |

表中五列：第一列是概念，其余四列是各厂商对应的名称。厂商命名随代际变化很快，**以官方文档为准**；产品线命名见《[Intel CPU
代号与产品线](/0365_Hardware_CPU_Intel_Codename)》。

## 相关文章

  - 术语速查见《[术语表与速查](/0776_Hardware_Appendix_Cheatsheet)》；阅读资料导航见《[资料与文档导航](/0777_Hardware_Appendix_Resources)》。

## Reference

  - [Intel ARK](https://ark.intel.com/)
  - [AMD Product
    Specifications](https://www.amd.com/en/products/specifications)
  - [NVIDIA Data Center GPUs](https://www.nvidia.com/en-us/data-center/)
  - [PCI Express - Wikipedia](https://en.wikipedia.org/wiki/PCI_Express)
