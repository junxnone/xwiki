-----

| Title     | Hardware CPU AMD                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:39:58Z`                               |
| Updated @ | `2026-11-29T13:39:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/431) |

-----

# AMD Zen 架构

**Zen** 是 AMD 自 2017 年起的 CPU 微架构系列，让 AMD 重新成为桌面和服务器的有力竞争者。Zen
最重要的创新不只是核心本身，而是**Chiplet（小芯片）封装**：把多个计算芯片（CCD）和一个
I/O 芯片（IOD）拼成一个处理器。同样是 x86-64，Zen 与 Intel 在**微架构细节、缓存组织、拓扑和 NUMA
行为**上有明显差异，写高性能程序和做性能分析时需要了解。Intel 的对应内容见《[Intel
CPU](/0003_Hardware_CPU_Intel)》《[Intel CPU
代号与产品线](/0365_Hardware_CPU_Intel_Codename)》。

## 产品线

| 产品线                          | 定位               | 说明                                                           |
| ---------------------------- | ---------------- | ------------------------------------------------------------ |
| **Ryzen**                    | 桌面与笔记本消费级        | 与 Intel Core 竞争                                              |
| **Ryzen PRO / Threadripper** | 商用 / 工作站 / 高端桌面  | Threadripper 有更多核心与内存通道                                      |
| **EPYC（霄龙）**                 | 服务器、数据中心         | 与 Intel Xeon 竞争，**核心数、内存通道、PCIe 通道多**                        |
| **Instinct**                 | 数据中心 GPU / APU   | AI、HPC 加速，见《[AMD GPU](/0437_Hardware_GPU_AMD)》               |
| **Ryzen AI / APU**           | 集成显卡与 NPU 的移动处理器 | 对应 Intel 的 Core Ultra，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》 |

表中三列：「产品线」是品牌，「定位」是面向，「说明」是特点。

## Zen 微架构演进

| 代          | 年份   | 主要特点                                                            | 代表产品                                |
| ---------- | ---- | --------------------------------------------------------------- | ----------------------------------- |
| **Zen**    | 2017 | 回归高性能核心，**SMT**，CCX（4 核复合体）设计                                   | Ryzen 1000、EPYC 7001（Naples）        |
| **Zen+**   | 2018 | 工艺优化（12 nm），频率提升                                                | Ryzen 2000                          |
| **Zen 2**  | 2019 | **Chiplet 架构**：7 nm 计算芯粒 CCD + 12 nm I/O 芯粒 IOD；缓存翻倍；AVX2 全宽    | Ryzen 3000、EPYC 7002（Rome，最多 64 核）  |
| **Zen 3**  | 2020 | **CCX 扩展为 8 核共享 L3**（统一）；IPC 提升约 19%；引入 **3D V-Cache**          | Ryzen 5000、EPYC 7003（Milan）         |
| **Zen 4**  | 2022 | 5 nm；**DDR5、PCIe 5.0**；**AVX-512 支持**（用 256 位数据通路"双泵"实现）；更大的 L2 | Ryzen 7000、EPYC 9004（Genoa，最多 96 核） |
| **Zen 4c** | 2023 | **紧凑核**：同一指令集，面积更小，**用于高核心数**                                   | EPYC 9004 的 Bergamo（128 核）          |
| **Zen 5**  | 2024 | 更宽的核心，**完整 512 位数据通路**，分支预测与前端改进                                | Ryzen 9000、EPYC 9005（Turin）         |
| **Zen 5c** | 2024 | Zen 5 的紧凑版本                                                     | EPYC 9005 的高核心数型号（最多 192 核）         |

表中四列：「代」是微架构，「年份」是首发时间，「主要特点」是关键特性，「代表产品」是典型型号。具体数据取自公开资料，**以官方规格为准**。

## Chiplet 架构

``` mermaid
flowchart TB
    subgraph PKG["EPYC 处理器（一个封装）"]
        IOD["I/O 芯粒 IOD<br/>内存控制器 · PCIe · Infinity Fabric 交换"]
        CCD0["计算芯粒 CCD 0<br/>8 核 + L3 32 MB"] --- IOD
        CCD1["计算芯粒 CCD 1<br/>8 核 + L3 32 MB"] --- IOD
        CCDN["…… 计算芯粒 CCD N"] --- IOD
    end
    IOD --- DRAM["DDR 内存（多通道）"]
    IOD --- PCIE["PCIe / CXL 设备"]
```

图中：

  - 处理器由**一个 I/O 芯粒（IOD）** 和**多个计算芯粒（CCD）** 通过 **Infinity Fabric（IF）**
    连接而成。
  - **CCD** 只放核心和 L3 缓存，用**最先进的工艺**；**IOD** 放内存控制器、PCIe、IF
    交换，用成熟的工艺，成本低。
  - 好处：**良率高、成本低、容易堆核心**（做 EPYC 只要放更多 CCD）；坏处：**核心访问内存要经过 IF 到 IOD，延迟比
    Intel 的单片设计略高；跨 CCD 的核心通信延迟也更高**。

### 关键层次

| 单位                        | 含义                                             | 影响                                     |
| ------------------------- | ---------------------------------------------- | -------------------------------------- |
| **Core**                  | 一个物理核心（支持 SMT 2 线程）                            | 见《[超线程](/0295_Hardware_CPU_HT)》        |
| **CCX（Core Complex）**     | **共享同一块 L3 缓存**的一组核心（Zen 3 起为 8 核；Zen 2 为 4 核） | **同一 CCX 内核心通信和 L3 访问快**；跨 CCX 要走 IF，慢 |
| **CCD（Core Complex Die）** | 一个计算芯粒，含 1\~2 个 CCX（Zen 3 起 1 个）               |                                        |
| **IOD**                   | I/O 芯粒                                         | 所有 CCD 与内存的交汇点                         |
| **Socket**                | 一个封装                                           | 多路系统间用 xGMI 互联                         |

表中三列：「单位」是名称，「含义」是定义，「影响」是对性能的意义。**线程的位置影响缓存共享**：同一 CCX 内的线程共享 L3，跨 CCX
的线程各自有独立的 L3（总容量大，但无法互相命中），见《[L1 L2 L3
缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》《[缓存一致性
MESI](/0370_Hardware_CPU_Cache_Coherence)》。

## 缓存与内存特点

| 特点                     | 说明                                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------- |
| **L3 按 CCX 私有**        | 每个 CCX 一块 L3（如 32 MB），**不跨 CCX 共享**；总 L3 很大，但单线程只能用到本 CCX 的那块                         |
| **3D V-Cache**         | 在 CCD 上**垂直堆叠一层额外的 SRAM**，L3 容量翻倍甚至三倍（如每 CCD 96 MB）；对**缓存敏感的工作负载**（游戏、EDA、部分 HPC）收益巨大 |
| **Infinity Fabric 频率** | IF 时钟与内存频率关联（Zen 4 起可异步），影响内存延迟与核间延迟                                                  |
| **内存通道**               | EPYC 9004 / 9005：**12 通道 DDR5**；Ryzen 桌面：2 通道，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |
| **内存延迟**               | 因为多一跳 IOD，**空闲延迟通常比 Intel 同代略高**（约 10\~30 ns），带宽充足                                    |

表中两列：「特点」是名称，「说明」是内容。

## NUMA 与 NPS

AMD EPYC 在 BIOS 里提供 **NPS（NUMA nodes Per Socket）** 设置，决定一个 Socket 被划分成几个
NUMA 节点：

| 设置       | 含义                                 | 特点                                                         |
| -------- | ---------------------------------- | ---------------------------------------------------------- |
| **NPS1** | 整个 Socket 一个 NUMA 节点，内存跨所有通道**交织** | 默认；编程简单，带宽均衡，**延迟居中**                                      |
| **NPS2** | 一个 Socket 分成 2 个节点，每个节点内交织         | 本地延迟略低                                                     |
| **NPS4** | 一个 Socket 分成 4 个节点（每个对应 3 个内存通道）   | **本地延迟最低**，需要软件做 NUMA 感知的绑定，见《[NUMA](/0158_Hardware_NUMA)》 |

表中三列：「设置」是选项，「含义」是划分方式，「特点」是取舍。这类似 Intel 的 Sub-NUMA
Clustering（SNC）。选择依据：**HPC / 数据库如果能绑核和就近分配内存，用 NPS4
获得更低延迟；通用负载用 NPS1**。

``` bash
lscpu | grep -E "Model name|NUMA|L3|Thread|Core"
numactl -H
lstopo                         # 查看 CCD / CCX / L3 的共享关系，见《lscpu 与 lspci》
```

## 指令集与向量

| 特性          | Zen 2 / 3 | Zen 4                                      | Zen 5                                      |
| ----------- | --------- | ------------------------------------------ | ------------------------------------------ |
| AVX2 / FMA  | 256 位全宽   | 256 位全宽                                    | 256 位全宽                                    |
| **AVX-512** | 不支持       | **支持**，但 512 位运算**拆成两个 256 位半宽周期执行**（"双泵"） | **完整 512 位数据通路**（桌面与服务器型号；部分移动型号仍为半宽），吞吐翻倍 |
| VNNI / BF16 | 无         | AVX-512 VNNI、BF16                          | 同                                          |
| AMX 类矩阵扩展   | 无         | 无                                          | 无（AMD 通过 GPU / NPU 提供矩阵能力）                 |
| 加密 / 其他     | AES、SHA   | \+                                         | \+                                         |

表中四列：「特性」是项目，后三列是对应代的支持。**Zen 4 的 AVX-512 双泵实现使功耗和降频影响比 Intel
早期实现小得多**，是比较友好的 AVX-512
平台；指令集见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[VNNI](/0385_Hardware_SIMD_VNNI)》。

## 与 Intel 的主要差异

| 对比项         | AMD Zen（EPYC / Ryzen）                  | Intel（Xeon / Core）                                                                             |
| ----------- | -------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 封装          | **Chiplet**（CCD + IOD）                 | Xeon 早期单片，较新的 Sapphire Rapids / Granite Rapids 也采用多 tile                                       |
| 核心数（服务器）    | **更多**（最多 192 核 Zen 5c）                | 最多 128 个 P-core 或 288 个 E-core（Xeon 6），见《[Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》 |
| 内存通道（服务器）   | 12 通道 DDR5                             | 8\~12 通道                                                                                       |
| L3 组织       | **按 CCX 私有**                           | **整个 Socket 共享**（环 / 网格），容量大                                                                   |
| Hybrid（大小核） | 同 ISA 的紧凑核（c 核），**不异构**                | P-Core + E-Core，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》                                      |
| 矩阵加速        | 无 CPU 矩阵扩展                             | AMX，见《[AMX](/0384_Hardware_SIMD_AMX)》                                                          |
| SMT         | 全核心支持                                  | P-Core 支持，E-Core 不支持                                                                           |
| 性能分析工具      | **AMD uProf**，perf                     | VTune、PCM、perf                                                                                 |
| 功耗接口        | RAPL 兼容的 `amd_energy`、`amd_rapl`（较新内核） | RAPL，见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》                                                    |

表中三列：「对比项」是维度，后两列是 AMD 与 Intel 的特点。**没有绝对的"谁更好"**，取决于具体型号、负载和价格。

## 性能分析与优化建议

| 方面     | 建议                                                                                               |
| ------ | ------------------------------------------------------------------------------------------------ |
| 线程放置   | **尽量让协作的线程放在同一个 CCX 内**，共享 L3；用 `lstopo` 或 `lscpu -e` 看 CCX 与 L3 的对应关系                           |
| 缓存敏感程序 | 考虑 3D V-Cache 型号；也可以把数据按 CCX 分区                                                                  |
| 内存延迟敏感 | 选择 NPS4 + 绑核；注意内存频率与 IF 频率的搭配                                                                    |
| 带宽受限   | 插满 12 通道，开启 XMP / EXPO（桌面），见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》                          |
| 向量化    | AVX-512 在 Zen 4 / 5 上可用；注意 Zen 4 是半宽                                                             |
| 工具     | 使用 **AMD uProf** 做采样与微架构分析，或 `perf` 的 AMD 事件，见《[perf 使用实战](/0410_Hardware_PMUs_Perf)》            |
| 编译选项   | `-march=znver3`、`-march=znver4`、`-march=znver5`，见《[AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)》 |
| 电源管理   | `amd-pstate` 驱动与 EPP，见《[电源管理](/0415_Hardware_CPU_PowerMgmt)》                                     |

表中两列：「方面」是项目，「建议」是做法。

## Reference

  - [Zen (microarchitecture) -
    Wikipedia](https://en.wikipedia.org/wiki/Zen_\(microarchitecture\))
  - [AMD EPYC
    Processors](https://www.amd.com/en/products/processors/server/epyc.html)
  - [AMD uProf](https://www.amd.com/en/developer/uprof.html)
  - [WikiChip: AMD
    Zen 4](https://en.wikichip.org/wiki/amd/microarchitectures/zen_4)
  - [Chiplets - Wikipedia](https://en.wikipedia.org/wiki/Chiplet)
