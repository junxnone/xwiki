-----

| Title     | Hardware CPU Intel PECore                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-03-02T03:38:39Z`                               |
| Updated @ | `2026-11-29T11:37:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/215) |

-----

# P-Core & E-Core

  - **P-Core** `Performance-cores` 为性能核心,
    专门负责强化单线程处理能力，在游戏、生产力创作中都可以提供超强性能
  - **E-Core** `Efficient-cores` 为能效核心,
    主要加强多线程处理能力，可以应对大吞吐量负载，并针对后台应用进行优化。

这是 Intel 在 Hybrid 架构中给两类核心的命名，Hybrid 的背景见《[Hybrid
架构](/0302_Hardware_CPU_Hybrid)》。

## 架构

<img src="https://user-images.githubusercontent.com/2216970/222324288-41813051-f7d6-437e-91b5-b007ccdc2bd0.png" alt="Hybrid 处理器的整体架构：P-Core 与 E-Core 通过互联共享 L3 与内存" width="70%" height="70%">

图中：P-Core、E-Core 分别组成各自的核心群，通过片上互联共享 L3 缓存、内存控制器和系统代理（System Agent）。

## 核心的主要差别

| 对比项    | P-Core                                                | E-Core                                  |
| ------ | ----------------------------------------------------- | --------------------------------------- |
| 设计目标   | 单线程性能、低延迟                                             | 能效比、多线程吞吐、面积效率                          |
| 微架构复杂度 | 宽发射、深乱序窗口、大缓存                                         | 较窄、较简化，但仍是乱序核心                          |
| 面积     | 大                                                     | 小，Intel 称约 4 个 E-Core 的面积相当于 1 个 P-Core |
| 超线程    | 通常支持（1 个物理核 = 2 个逻辑核），见《[超线程](/0295_Hardware_CPU_HT)》 | 不支持（1 物理核 = 1 逻辑核）                      |
| 频率     | 较高                                                    | 较低                                      |
| 缓存组织   | 每核私有 L2（较大）                                           | 每 4 个核共享一块 L2                           |
| 向量指令   | 支持最新的 SIMD 扩展                                         | 支持的向量宽度可能较窄，且需要与 P-Core 保持指令集一致         |
| 典型任务   | 前台交互、游戏、单线程热点                                         | 后台任务、批处理、多线程并行                          |

表中三列：「对比项」是维度，后两列是 P-Core 与 E-Core 的表现。细节随代际变化，**以对应微架构的官方资料为准**。

## 各代微架构对应关系

| 产品                                         | P-Core 微架构   | E-Core 微架构                        |
| ------------------------------------------ | ------------ | --------------------------------- |
| Alder Lake（12 代）                           | Golden Cove  | Gracemont                         |
| Raptor Lake（13/14 代）                       | Raptor Cove  | Gracemont                         |
| Meteor Lake（Core Ultra Series 1）           | Redwood Cove | Crestmont（另有低功耗 E-Core 位于 SoC 芯粒） |
| Lunar Lake / Arrow Lake（Core Ultra 200 系列） | Lion Cove    | Skymont                           |

表中三列：「产品」是产品系列，「P-Core 微架构」「E-Core 微架构」是对应的核心设计。更完整的代号和工艺对应见《[Intel CPU
代号与产品线](/0365_Hardware_CPU_Intel_Codename)》。

## 一些处理器的 P/E Core

![image](media/6648601f637cb1e357d24a093405efe3b6a1e0f6.png)

常见型号的核心配置（核心数 / 线程数，供对照理解）：

| 型号                      | P-Core | E-Core            | 线程数              |
| ----------------------- | ------ | ----------------- | ---------------- |
| Core i5-12600K          | 6      | 4                 | 16               |
| Core i9-12900K          | 8      | 8                 | 24               |
| Core i9-13900K / 14900K | 8      | 16                | 32               |
| Core Ultra 7 155H       | 6      | 8 + 2（低功耗 E-Core） | 22               |
| Core Ultra 9 285K       | 8      | 16                | 24（P-Core 不带超线程） |

表中四列：「型号」是处理器，「P-Core」「E-Core」是各类核心数，「线程数」是逻辑处理器总数。线程数的计算：

$$ N\_{\\text{thread}} = N\_{P} \\times s + N\_{E} $$

其中：

  - $N\_{\\text{thread}}$：逻辑处理器（线程）总数
  - $N\_P$：P-Core 数量，$N\_E$：E-Core 数量（含低功耗 E-Core）
  - $s$：每个 P-Core 的硬件线程数，有超线程时为 2，没有时为 1

例如 i9-12900K：$8 \\times 2 + 8 = 24$；Core Ultra 9 285K：$8 \\times 1 + 16
= 24$。具体规格以 [Intel ARK](https://ark.intel.com/) 为准。

## 调度与使用

  - 线程在 P-Core 与 E-Core 之间如何分配，由操作系统调度器配合硬件反馈决定，见《[Thread
    Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。
  - 并行程序要考虑两类核心的性能差异，避免把任务平均分配，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》。
  - BIOS 中有一些与 P/E 核有关的设置（如关闭 E-Core、调整频率），见《[BIOS
    常用设置](/0344_X_BIOS_Settings)》。

## 相关文章

  - 总览见《[Intel CPU](/0003_Hardware_CPU_Intel)》。
  - 频率与功耗见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。
