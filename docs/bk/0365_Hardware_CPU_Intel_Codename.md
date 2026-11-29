-----

| Title     | Hardware CPU Intel Codename                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:52Z`                               |
| Updated @ | `2026-11-29T11:36:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/365) |

-----

# Intel CPU 代号与产品线

Intel 的处理器有好几套"名字"：**产品品牌**（Core i7、Xeon）、**第几代**（12th
Gen）、**产品代号**（Alder Lake）、**核心微架构**（Golden
Cove）和**制程工艺**（Intel
7）。它们互相关联又互相独立，不搞清楚就容易混淆。型号命名规则和历史微架构表见《[Intel
CPU](/0003_Hardware_CPU_Intel)》，本文讲**代号、微架构、产品线之间的对应关系**。

## 几个层次的名字

``` mermaid
flowchart TB
    B[品牌 / 产品线<br/>Core Ultra · Core · Xeon · Atom] --> G[代 / 系列<br/>12th Gen · Core Ultra Series 2 · Xeon 6]
    G --> C[产品代号<br/>Alder Lake · Meteor Lake · Sapphire Rapids]
    C --> A[核心微架构<br/>Golden Cove · Gracemont · Redwood Cove]
    A --> P[制程工艺<br/>Intel 7 · Intel 4 · Intel 3 · 外部代工]
```

图中：

  - **品牌 / 产品线**面向用户，如 Core、Core Ultra、Xeon、Atom。
  - **代 / 系列**是同一品牌下的发布批次，如 12th Gen、Core Ultra 200 系列、Xeon 6。
  - **产品代号**是 Intel 内部的项目名，一般以湖泊、河流、山峰命名，例如 Alder Lake、Sapphire
    Rapids。**一个产品代号对应一代产品**，可以包含多种核心。
  - **核心微架构**是 CPU 核心本身的设计，如 P-Core 用 Golden Cove，E-Core 用
    Gracemont。**同一个微架构可以用在多个产品代号里**。
  - **制程工艺**是芯片的制造技术，一个产品里不同的"芯粒（tile）"可以使用不同工艺，甚至外部代工。

## 客户端产品对应关系（Core / Core Ultra）

| 代数 / 系列              | 产品代号                     | P-Core 微架构                 | E-Core 微架构 | 主要工艺（计算部分）                 |
| -------------------- | ------------------------ | -------------------------- | ---------- | -------------------------- |
| 10th Gen（桌面）         | Comet Lake               | Skylake                    | 无          | Intel 14nm                 |
| 10th Gen（移动，部分）      | Ice Lake                 | Sunny Cove                 | 无          | Intel 10nm                 |
| 11th Gen             | Tiger Lake / Rocket Lake | Willow Cove / Cypress Cove | 无          | Intel 10nm SuperFin / 14nm |
| 12th Gen             | Alder Lake               | Golden Cove                | Gracemont  | Intel 7                    |
| 13th / 14th Gen      | Raptor Lake（及其刷新版）       | Raptor Cove                | Gracemont  | Intel 7                    |
| Core Ultra Series 1  | Meteor Lake              | Redwood Cove               | Crestmont  | Intel 4（计算芯粒）              |
| Core Ultra 200V      | Lunar Lake               | Lion Cove                  | Skymont    | 外部代工                       |
| Core Ultra 200S/H/HX | Arrow Lake               | Lion Cove                  | Skymont    | 外部代工                       |

表中各列：「代数 / 系列」是对外名称，「产品代号」是内部名，「P-Core / E-Core
微架构」是核心设计，「主要工艺」是计算部分所用的制程。可以看出：

  - 从 **12 代 Alder Lake** 开始进入 Hybrid 时代，见《[Hybrid
    架构](/0302_Hardware_CPU_Hybrid)》《[P-Core 与
    E-Core](/0215_Hardware_CPU_Intel_PECore)》。
  - **Meteor Lake** 起采用多芯粒（tile）封装：计算、图形、SoC、I/O 分成不同芯粒，不同芯粒可以用不同工艺。
  - 本表是常见产品的梳理，**具体 SKU 的规格以 Intel ARK 官方数据库为准**。

## 服务器产品对应关系（Xeon）

| 产品                          | 产品代号                      | 核心微架构                | 备注                           |
| --------------------------- | ------------------------- | -------------------- | ---------------------------- |
| 1st / 2nd Gen Xeon Scalable | Skylake-SP / Cascade Lake | Skylake              | 14nm，AVX-512                 |
| 3rd Gen Xeon Scalable       | Ice Lake-SP / Cooper Lake | Sunny Cove / Skylake | 10nm / 14nm                  |
| 4th Gen Xeon Scalable       | Sapphire Rapids           | Golden Cove          | Intel 7，加入 AMX、DDR5、PCIe 5.0 |
| 5th Gen Xeon Scalable       | Emerald Rapids            | Raptor Cove          | Intel 7                      |
| Xeon 6 (P-core)             | Granite Rapids            | Redwood Cove         | Intel 3，性能核                  |
| Xeon 6 (E-core)             | Sierra Forest             | Crestmont            | Intel 3，能效核，核心数多             |

表中各列：「产品」是对外名称，「产品代号」是内部名，「核心微架构」是核心设计，「备注」是工艺和特色。服务器产品代号多使用
**"Rapids"（激流）** 命名，客户端多使用 **"Lake"（湖）**。Xeon 与 Core 的区别见《[Xeon 与
Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》。

## 命名规则的演变

  - **Tick-Tock（2007\~2016）**：一"tick"换制程（微架构不变），一"tock"换微架构（制程不变），两年一轮。
  - **Process-Architecture-Optimization（2016 起）**：14nm 滞留多年，出现
    Skylake、Kaby Lake、Coffee Lake 等同一微架构的多次优化版。
  - **工艺重命名**：Intel 把 10nm Enhanced SuperFin 改称 **Intel 7**，后续为 Intel
    4、Intel 3、Intel 20A、Intel 18A，名称不再对应具体的纳米数值，**与其他代工厂的"nm"不能直接比较**。
  - **品牌更新（2023 起）**：去掉 "i" 与代数，引入 **Core Ultra**，并使用数字 + 后缀标识系列。

## 如何确认手上的 CPU

``` bash
# Linux
lscpu | grep -E "Model name|Family|Model|Stepping"
grep -m1 -E "model name|cpu family|model\s|stepping" /proc/cpuinfo

# 内核识别出的微架构（部分发行版）
dmesg | grep -i -E "microcode|hybrid|intel"
```

  - Windows 上用 `systeminfo`、任务管理器或 CPU-Z 查看处理器型号。
  - 得到型号后，到 [Intel ARK](https://ark.intel.com/)
    查询**代号、工艺、核心数、缓存、支持的指令集**。
  - `Family` / `Model` / `Stepping` 三个数字是 CPU 的"身份证"，同一代号的不同产品会有不同的
    Model，微码更新、BIOS 兼容性说明里常用到它们。

## 为什么要关心代号和微架构

| 场景    | 关注点                                                                                  |
| ----- | ------------------------------------------------------------------------------------ |
| 性能优化  | 同一微架构的流水线、缓存、端口一致，优化经验可以复用，见《[执行端口](/0362_Hardware_CPU_Ports)》                       |
| 指令集支持 | AVX-512、AMX 等不是所有产品都有，要按代号和型号查，见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》            |
| 驱动与内核 | 内核、编译器的 `-mcpu`/`-march` 选项以微架构名命名，如 `-march=skylake-avx512`、`-march=sapphirerapids` |
| 问题排查  | 微码、BIOS、已知问题通常按代号发布                                                                  |
| 采购选型  | 同代数不同代号（如服务器和客户端）差异很大                                                                |

表中两列：「场景」是使用情境，「关注点」是需要看的内容。

## 相关文章

  - 型号命名和历史表见《[Intel CPU](/0003_Hardware_CPU_Intel)》。
  - 大小核调度见《[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。
  - Intel 集成图形与 NPU 见《[Intel GPU 概览](/0005_Hardware_GPU_iGPU)》《[Intel
    NPU](/0367_Hardware_CPU_Intel_NPU)》。

## Reference

  - [Intel ARK - 产品规格数据库](https://ark.intel.com/)
  - [List of Intel CPU microarchitectures -
    Wikipedia](https://en.wikipedia.org/wiki/List_of_Intel_CPU_microarchitectures)
  - [WikiChip: Intel](https://en.wikichip.org/wiki/intel)
  - [Intel processor naming -
    Intel](https://www.intel.com/content/www/us/en/processors/processor-numbers.html)
