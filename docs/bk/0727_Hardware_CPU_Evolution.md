-----

| Title     | Hardware CPU Evolution                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:47:52Z`                               |
| Updated @ | `2026-12-09T10:55:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/727) |

-----

# Intel 与 AMD 微架构演进与专用指令

读懂处理器规格，需要知道**每代微架构改了什么**，也要知道常用的**专用指令**能把哪些任务加速几倍。本文给出 Intel 与 AMD
近年微架构的演进脉络，以及 AES-NI、CLMUL、SHA、BMI 等专用指令。产品线见《[Intel CPU
代号与产品线](/0365_Hardware_CPU_Intel_Codename)》《[AMD
CPU](/0431_Hardware_CPU_AMD)》，微架构机制见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》。各代具体数字（流水线宽度、缓存大小）请以厂商手册为准，本文只给定性脉络。

## Intel 微架构演进

| 阶段        | 代表微架构                                                                                  | 主要变化                                                                    |
| --------- | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| 2008–2011 | Nehalem、Sandy Bridge                                                                   | 引入集成内存控制器与 QPI、重新引入超线程、统一 L3、AVX、环形总线、uop Cache（Sandy Bridge）           |
| 2012–2015 | Ivy Bridge、Haswell、Broadwell                                                           | AVX2 与 FMA（Haswell）、更宽的执行端口、事务内存 TSX（后因勘误在多数产品禁用）                       |
| 2015–2020 | Skylake 及其多代迭代（Kaby Lake、Coffee Lake 等）                                                | Skylake 架构长期沿用，AVX-512（服务器版本 Skylake-SP）、Mesh 互连（服务器）取代环形总线             |
| 2019–2021 | Sunny Cove / Cypress Cove（Ice Lake、Rocket Lake）                                        | 更宽更深的核心、更大的缓存与 ROB、更多执行端口                                               |
| 2021–     | **Golden Cove（P 核）与 Gracemont（E 核）**，Alder Lake 起                                      | **Hybrid 架构**，Thread Director，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》 |
| 后续        | Raptor Cove、Redwood Cove、Lion Cove 等；E 核 Crestmont、Skymont                             | 分块（tile/chiplet）封装、集成 NPU，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》        |
| 服务器       | Sapphire Rapids（AMX、DSA、QAT 加速器）、Emerald Rapids、Granite Rapids（P 核）、Sierra Forest（E 核） | 加速器引擎集成，见《[AMX](/0384_Hardware_SIMD_AMX)》                               |

表中三列：「阶段」是大致时期，「代表微架构」是名称，「主要变化」是特征。**演进的几条主线**：

1.  **更宽更深的乱序引擎**：每代加大发射宽度、ROB、物理寄存器、缓存，提高 IPC；
2.  **向量化**：SSE → AVX → AVX2 → AVX-512 → AMX（矩阵）；
3.  **互连**：环形 → Mesh → 分块封装（EMIB、Foveros），见《[Chiplet
    与先进封装](/0757_Hardware_Chip_Manufacturing)》；
4.  **能效与异构**：从统一核心到 P 核加 E 核；
5.  **安全修复**：硬件缓解（Spectre 家族），见《[Spectre 与
    Meltdown](/0767_Hardware_Security_SideChannel)》。

## AMD Zen 微架构演进

| 代               | 年份（大致）    | 主要变化                                                                       |
| --------------- | --------- | -------------------------------------------------------------------------- |
| **Zen / Zen+**  | 2017–2018 | 回归高性能 x86；\*\*CCX（核心复合体）\*\*分块；SMT；Infinity Fabric 互连；服务器 EPYC 用多裸片封装（MCM） |
| **Zen 2**       | 2019      | **Chiplet 化**：计算裸片（CCD，7nm）与 I/O 裸片（IOD，较成熟工艺）分离；更大的 L3；改进的分支预测            |
| **Zen 3**       | 2020      | **8 核共享一个 L3**（取消 CCX 内分裂），降低核间延迟；IPC 大幅提升                                 |
| **Zen 4**       | 2022      | 5nm；**AVX-512 支持**（以 256 位数据通路双泵实现）；DDR5、PCIe 5.0；3D V-Cache 版本            |
| **Zen 5**       | 2024 起    | 更宽的核心与更强的 AVX-512 实现；改进的前端                                                 |
| **Zen 4c / 5c** | —         | 紧凑核：同微架构，面积更小、频率较低，用于高核数云服务器                                               |

表中三列：「代」「年份（大致）」「主要变化」。与 Intel 的差异：AMD 较早大规模采用 chiplet，把核心与 I/O
分开制造以降成本、提良率；缓存与互连设计也不同，见《[3D V-Cache
与大容量缓存](/0733_Hardware_Memory_Types)》与《[NUMA](/0158_Hardware_NUMA)》。**对软件的影响**：Zen
的 CCX/CCD 拓扑使跨 CCD 访问延迟更高，线程绑定与 NUMA-aware 部署更重要（EPYC 可配置 NPS 模式）。

## 专用指令 AES-NI CLMUL SHA BMI

专用指令把常见的**固定功能**做成单条或少数几条指令，速度与能效远超通用指令实现。

| 指令集                  | 功能                                                                                  | 典型用途与收益                                                               |
| -------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **AES-NI**           | AES 加解密轮函数（`AESENC`、`AESDEC`、`AESKEYGENASSIST`）                                     | 磁盘与网络加密（TLS、LUKS、BitLocker），硬件实现比查表实现快数倍，并且**避免表查找带来的缓存时序侧信道**        |
| **PCLMULQDQ（CLMUL）** | 无进位乘法（GF(2) 多项式乘）                                                                   | GCM 的 GHASH、CRC 并行计算，见《[校验纠错 哈希与压缩编码](/0722_Hardware_Data_Integrity)》 |
| **SHA 扩展**           | SHA-1 与 SHA-256 的消息调度与轮函数                                                           | 哈希与签名；Intel 在较新的核心、AMD 自 Zen 起支持                                      |
| VAES、VPCLMULQDQ      | 把 AES 与 CLMUL 扩展到 256/512 位向量                                                       | 并行处理多个块                                                               |
| **BMI1 / BMI2**      | `ANDN`、`BLSI`、`BLSR`、`TZCNT`、`LZCNT`（BMI1）；`PDEP`、`PEXT`、`MULX`、`RORX`、`BZHI`（BMI2） | 位操作与掩码、压缩与解压位域、位集合迭代，见《[多维数组布局与位运算](/0721_Hardware_Data_Layout)》      |
| POPCNT               | 统计 1 的位数                                                                            | 汉明距离、位图                                                               |
| RDRAND / RDSEED      | 硬件随机数                                                                               | 密钥与随机种子                                                               |
| ADX（ADCX、ADOX）       | 两条独立的进位链加法                                                                          | 大整数乘法与椭圆曲线                                                            |
| GFNI                 | 伽罗瓦域仿射变换                                                                            | 加密与位矩阵运算                                                              |

表中三列：「指令集」「功能」「典型用途与收益」。**`PDEP`/`PEXT`** 是强大的位重排原语（按掩码散布与提取位），但**在部分
AMD 微架构上（Zen 3 及以前）由微码实现、延迟很高**（Zen 3
起该问题已显著改善）——体现了「指令存在不等于快」的常识，要实测。使用方法：检测
`cpuid`（见《[CPU 特性检测
cpuid](/0388_Hardware_SIMD_CPUID)》）后选择代码路径；加密库（OpenSSL、BoringSSL、libsodium）已自动使用。**Arm
对应物**：Armv8 Cryptography Extensions（AES、SHA、PMULL），见《[ARM NEON 与
SVE](/0416_Hardware_SIMD_ARM)》。编译时用 `-maes -mpclmul -msha -mbmi2` 或
`-march`，见《[编译选项与 -march](/0750_Hardware_Lib_Compiler)》。

## 相关文章

  - RISC-V 与国产 CPU 见《[RISC-V 与国产
    CPU](/0726_Hardware_CPU_ISA_RISCV)》；SIMD
    的进阶话题见《[向量扩展进阶](/0738_Hardware_SIMD_Advanced)》。

## Reference

  - [Intel Architecture Instruction Set Extensions Programming
    Reference](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
  - [AMD64 Architecture Programmer's
    Manual](https://www.amd.com/en/search/documentation/hub.html)
  - [Wikichip](https://en.wikichip.org/)
  - [Chips and Cheese](https://chipsandcheese.com/)（微架构测评）
