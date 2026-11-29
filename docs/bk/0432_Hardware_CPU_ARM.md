-----

| Title     | Hardware CPU ARM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:47:28Z`                               |
| Updated @ | `2026-11-29T13:47:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/432) |

-----

# Arm 服务器与 Apple Silicon

Arm 曾经只出现在手机和嵌入式设备里，如今已经进入**云服务器（AWS Graviton、Ampere、NVIDIA
Grace）、笔记本和桌面（Apple M 系列、Windows on Arm）**。Arm 与 x86
在商业模式、微架构取向和软件生态上都不同，了解这些差异，有助于做**云上选型、跨平台移植和性能调优**。指令集层面的对比见《[指令集
x86 与 ARM](/0355_Hardware_CPU_ISA)》，向量扩展见《[Arm NEON SVE 与 RISC-V
向量](/0416_Hardware_SIMD_ARM)》。

## 商业模式：授权而非制造

| 模式              | 说明                                         | 代表                                                                                       |
| --------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------- |
| **指令集授权（架构授权）** | 厂商获得 Arm 指令集授权，**自己从零设计核心**                | **Apple**（M / A 系列）、高通 Oryon、NVIDIA 早期 Denver                                            |
| **核心授权（IP 授权）** | 直接使用 Arm 设计好的核心（Cortex、Neoverse），自行集成到 SoC | **AWS Graviton**（基于 Neoverse）、Ampere Altra（Neoverse N1）、NVIDIA Grace（Neoverse V2）、手机 SoC |
| **芯片销售**        | Arm 自己很少卖芯片                                | \-                                                                                       |

表中三列：「模式」是类型，「说明」是做法，「代表」是典型厂商。所以\*\*"Arm
处理器"是一个生态\*\*：同一个指令集下，不同厂商的核心性能、缓存、拓扑差异很大。

## Arm 核心产品线

| 系列                      | 定位                                                                      | 例                                                              |
| ----------------------- | ----------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Cortex-A**            | 手机、平板、嵌入式应用处理器；"大 / 中 / 小核"组合（A7xx / X 系列 / A5xx）                       | Cortex-A78、X3、A720                                             |
| **Cortex-X**            | 面向高性能的"超大核"                                                             | X1 \~ X4                                                       |
| **Neoverse（N / V / E）** | **服务器与基础设施**：**N 系列**重能效与核心数（N1、N2）；**V 系列**重单核性能与向量（V1、V2）；E 系列面向边缘与网络 | Neoverse N1（Graviton2、Altra）、V1（Graviton3）、V2（Graviton4、Grace） |
| **Cortex-R / M**        | 实时 / 微控制器                                                               | Cortex-M4、R52                                                  |

表中三列：「系列」是产品线，「定位」是面向，「例」是代表核心或产品。

## 云上与服务器 Arm

| 平台                           | 核心                                         | 特点                                                                                                                                           |
| ---------------------------- | ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **AWS Graviton2**            | Neoverse N1，64 核                           | 云厂商自研，性价比高                                                                                                                                   |
| **AWS Graviton3 / 3E**       | Neoverse V1，64 核，**SVE 256 位**，DDR5        | 性能与向量能力大幅提升；3E 面向 HPC / 网络                                                                                                                   |
| **AWS Graviton4**            | Neoverse V2，96 核，SVE2 128 位，12 通道 DDR5     | 更大核心数和内存带宽                                                                                                                                   |
| **Ampere Altra / AmpereOne** | Neoverse N1（80 核）/ 自研核（AmpereOne，最多 192 核） | **每核一线程（无 SMT）**，性能稳定，常用于云原生                                                                                                                 |
| **NVIDIA Grace**             | 72 个 Neoverse V2                           | **与 GPU 通过 NVLink-C2C 高速互联**（Grace Hopper / Grace Blackwell），用于 AI 超级芯片，CPU 内存与 GPU 内存一致共享，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》 |
| 华为鲲鹏                         | 自研 TaiShan 核心                              | 国内服务器生态                                                                                                                                      |

表中三列：「平台」是产品，「核心」是核心规格，「特点」是亮点。数据取自公开资料，**以官方规格为准**。

### 为什么云上喜欢 Arm

  - **每核性能不低、核心数多、功耗低**，**每瓦性能和成本**有优势；
  - **无 SMT**：一个 vCPU 对应一个物理核心，**性能更可预测，噪声邻居影响小**；
  - 云厂商可以定制芯片，**垂直整合**降低成本。

## Apple Silicon

**Apple M 系列**（M1 \~ M4 及 Pro / Max / Ultra 版本）是 Arm 架构在 PC 上的代表，**Apple
自研核心**，设计特点鲜明：

| 特点              | 说明                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| **宽而深的核心**      | 性能核心的解码宽度很宽（M1 的 Firestorm 为 8 路解码），**乱序窗口很大**，**IPC 非常高**，频率不高（3\~4.5 GHz）；定长指令使宽解码容易，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》 |
| **大小核（P + E）**  | 性能核心 + 能效核心，类似 Intel Hybrid，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》                                                           |
| **统一内存架构（UMA）** | **CPU、GPU、NPU 共享同一块物理内存**，没有独立显存，**无拷贝**，内存带宽很高                                                                                 |
| **大缓存**         | 大容量 L2、系统级缓存（SLC）                                                                                                               |
| **SoC 高度集成**    | CPU、GPU、神经网络引擎（ANE）、媒体编解码、内存控制器都在一颗芯片里，**内存封装在 SoC 旁**，延迟低、功耗低                                                                  |
| **UltraFusion** | 把两颗 Max 芯片通过高速互联拼成 Ultra，对软件透明，见《[芯片与处理器互联](/0444_Hardware_Board_Interconnect)》                                                 |
| **无 SMT**       | 每个核心一个线程                                                                                                                        |

表中两列：「特点」是名称，「说明」是内容。

### 统一内存与带宽

| 芯片（公开资料量级）        | 内存带宽                        | 最大容量       |
| ----------------- | --------------------------- | ---------- |
| M1 / M2 / M3 / M4 | 约 68 / 100 / 100 / 120 GB/s | 16\~32 GB  |
| M3 Pro / M4 Pro   | 约 150 / 273 GB/s            | 36\~48 GB  |
| M3 Max / M4 Max   | 约 300~~400 / 410~~546 GB/s  | 64\~128 GB |
| M2 Ultra          | 约 800 GB/s                  | 192 GB     |

表中三列：「芯片」是型号，「内存带宽」「最大容量」是数量级（随具体规格变化，仅供参考）。**统一内存让笔记本能跑几十 GB 的大模型**（GPU
能直接使用全部内存），而独立 GPU
受显存限制，见《[显存与带宽](/0391_Hardware_GPU_Memory)》。大模型解码阶段受带宽限制，带宽高就更快，见《[HBM](/0376_Hardware_Memory_HBM)》。Apple
的 GPU 见《[Apple GPU](/0438_Hardware_GPU_Apple)》。

## 与 x86 的主要差异

| 对比项      | Arm（Neoverse / Apple）                                      | x86（Intel / AMD）                                                                                                    |
| -------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| 指令编码     | **定长 4 字节**，译码简单，可以做很宽的前端                                  | 变长 1\~15 字节，译码复杂，靠 uop 缓存缓解                                                                                         |
| **内存模型** | **弱序**，需要显式屏障；无锁代码移植时容易暴露 bug                              | 较强（TSO），见《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》                                                               |
| 原子操作     | LL/SC，ARMv8.1 起有 **LSE 原子指令**，争用下性能好                       | `lock` 前缀指令，见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》                                                                 |
| SMT      | **大多数 Arm 服务器核心无 SMT**                                     | 普遍有 SMT                                                                                                             |
| 向量       | NEON 128 位；SVE / SVE2；SME 矩阵                               | SSE / AVX / AVX-512；AMX                                                                                             |
| 页大小      | **4 KB / 16 KB / 64 KB 可选**（Apple 用 16 KB；部分发行版内核使用 64 KB） | 4 KB（大页 2 MB / 1 GB）                                                                                                |
| 缓存行      | 64 字节（部分设计 128 字节，如 Apple M 系列）                            | 64 字节                                                                                                               |
| 虚拟化 / 安全 | EL2 虚拟化，CCA 机密计算，PAC / BTI 控制流保护                           | VT-x / EPT，TDX / SEV，CET，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 |
| 生态       | 近年大幅成熟                                                     | 最成熟，二进制软件最全                                                                                                         |

表中三列：「对比项」是维度，后两列是 Arm 与 x86 的特点。

## 软件生态与移植

| 方面                   | 说明                                                                                                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **操作系统**             | Linux（发行版全面支持 aarch64）、macOS（Apple Silicon）、Windows on Arm、Android                                                                                                          |
| **源码移植**             | 大多数 C / C++ / Rust / Go / Java / Python 代码**重新编译即可**；注意：**汇编、内联汇编、x86 intrinsics 不可移植**，需用 NEON / SVE 重写或使用 SIMDe / Highway，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》 |
| **容器**               | 使用**多架构镜像**（`docker buildx` 同时构建 amd64 与 arm64）；容器内的二进制要与宿主架构一致                                                                                                             |
| **x86 兼容**           | **Rosetta 2**（macOS）、Windows 的 x86 / x64 模拟、QEMU 用户态模拟：能运行 x86 程序，但有性能损失                                                                                                    |
| **交叉编译**             | 在 x86 上编译 Arm 目标：`aarch64-linux-gnu-gcc`，见《[GCC](/0159_Programing_Compiler_GCC)》                                                                                            |
| **库与框架**             | OpenBLAS、Arm Performance Libraries、oneDNN（Arm 后端）、PyTorch / TensorFlow 的 aarch64 版本，见《[oneDNN](/0404_Programing_Library_oneDNN)》                                            |
| **并发 bug**           | **弱内存模型**：x86 上"碰巧正确"的无锁代码可能在 Arm 上出错，需用 TSan 与压力测试验证                                                                                                                       |
| **Python 轮子（wheel）** | 部分包早期没有 aarch64 预编译版，需要源码编译；现在大部分已提供                                                                                                                                        |

表中两列：「方面」是项目，「说明」是内容。

## 性能调优注意点

| 方面    | 建议                                                                                                                                                                |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 编译选项  | `-mcpu=neoverse-n1` / `-mcpu=neoverse-v2` / `-mcpu=native`；`-march=armv8.2-a+dotprod+fp16`；Graviton 官方建议 `-moutline-atomics` 或直接 `-march=armv8.2-a+lse` 使用 LSE 原子 |
| 页大小   | Apple 16 KB 页减少 TLB 压力；Linux 上可选 64 KB 页的内核，大页配置见《[大页](/0375_Hardware_Memory_HugePage)》                                                                           |
| NUMA  | 大核数 Arm 服务器也有 NUMA 或网格互联，同样需要关注，见《[NUMA](/0158_Hardware_NUMA)》                                                                                                    |
| 向量化   | 尽量使用 SVE / NEON 自动向量化；检查编译器是否开启，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》                                                                                           |
| 频率    | 部分 Arm 服务器**固定频率运行**，性能稳定；不像 x86 有大幅睿频波动                                                                                                                          |
| 分析工具  | `perf`（Arm PMU 事件），**Arm Streamline**、Apple **Instruments**，见《[perf 使用实战](/0410_Hardware_PMUs_Perf)》                                                              |
| 性价比评估 | 比较 **每美元性能、每瓦性能**，而不是单看单核峰值，见《[CPU GPU NPU 选型指南](/0450_Hardware_Practice_Selection)》                                                                              |

表中两列：「方面」是项目，「建议」是做法。

## 如何确认平台与特性

``` bash
uname -m                              # aarch64
lscpu                                 # 型号、核心、缓存、特性（Features 列：asimd、sve、sve2、atomics、i8mm、bf16）
grep -m1 Features /proc/cpuinfo
getconf PAGE_SIZE                     # 页大小
sysctl machdep.cpu.brand_string       # macOS：芯片型号
sysctl hw.cachelinesize hw.l2cachesize
```

## Reference

  - [Arm architecture family -
    Wikipedia](https://en.wikipedia.org/wiki/ARM_architecture_family)
  - [Arm Neoverse](https://www.arm.com/products/silicon-ip-cpu)
  - [AWS Graviton Getting Started
    (官方移植指南)](https://github.com/aws/aws-graviton-getting-started)
  - [Apple M1 microarchitecture - Wikipedia / AnandTech
    评测](https://en.wikipedia.org/wiki/Apple_M1)
  - [NVIDIA Grace
    CPU](https://www.nvidia.com/en-us/data-center/grace-cpu/)
