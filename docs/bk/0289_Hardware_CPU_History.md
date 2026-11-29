-----

| Title     | Hardware CPU History                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-08-28T14:28:41Z`                               |
| Updated @ | `2026-11-29T11:37:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/289) |

-----

# CPU History

CPU 的历史，是**集成度不断提高、频率先升后停、再转向多核与异构**的历史。了解这条主线，有助于理解今天的微架构为什么是现在这个样子。

## 起源

  - 1947年12月16日，晶体管之父––威廉·肖克利和约翰·巴顿，沃特·布拉顿在贝尔实验室共同研制出世界上第一块晶体管
  - 1957年仙童半导体公司成立
  - 1968年诺伊斯，摩尔和格鲁夫离开了仙童半导体公司，创立了Intel公司
  - 1969年，仙童半导体公司的另外七名员工创办了AMD公司
  - 1971年11月15日，英特尔公司造出了世界上第一块CPU––4004微处理器 4bit, 10μm（10 微米，即 10000
    nm）工艺，约 2300 个晶体管

> 原文把 4004 的工艺写成 "10nm"，实际为 **10 μm**，也就是 10000 nm；10 nm 级别的工艺要到 2018
> 年前后才出现。

## 时间线

``` mermaid
timeline
    title 处理器发展主线
    1971 : Intel 4004 : 4 位，约 2300 晶体管
    1978 : Intel 8086 : x86 指令集诞生，16 位
    1985 : Intel 386 : 32 位，保护模式
    1989 : Intel 486 : 片内缓存与流水线
    1993 : Pentium : 超标量，双发射
    1995 : Pentium Pro : 乱序执行，P6 微架构
    2000 : Pentium 4 : NetBurst，追求高频
    2003 : AMD64 : 64 位扩展，Opteron / Athlon 64
    2005 : 双核 : 功耗墙，转向多核
    2008 : Nehalem : 集成内存控制器，超线程回归
    2011 : Sandy Bridge : AVX，集成图形
    2015 : Skylake : 14nm 长期主力
    2017 : Zen : AMD Ryzen 重回竞争
    2020 : Apple M1 : Arm 进入 PC 主流
    2021 : Alder Lake : Intel 首个 Hybrid 客户端 CPU
    2023 : Core Ultra : 多芯粒 tile 与 NPU
```

图中：

  - 横轴是年份，每个节点后面是该年的代表产品，冒号后是它引入的关键特性。
  - 可以看出几条主线：**位宽**（4 → 16 → 32 → 64 位）、**微架构**（流水线 → 超标量 →
    乱序）、**并行**（超线程 → 多核 → 异构）、**集成**（缓存 → 内存控制器 → 图形 →
    NPU）。

## 几个关键转折

| 年代         | 转折                      | 影响                                                                                         |
| ---------- | ----------------------- | ------------------------------------------------------------------------------------------ |
| 1978       | x86 诞生                  | 指令集延续至今，见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》                                         |
| 1980s      | RISC 兴起                 | 精简指令、流水线思想影响所有后来的 CPU                                                                      |
| 1989\~1995 | 片内缓存、超标量、乱序执行           | 单核性能快速提升，见《[流水线](/0359_Hardware_CPU_Pipeline)》《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》 |
| 2000\~2004 | NetBurst 追求极高频率         | 流水线过深、功耗过高，路线失败                                                                            |
| 2003       | AMD64                   | 64 位成为主流，x86-64 延续至今                                                                       |
| 2005 前后    | 进入多核时代                  | 单核频率无法继续提高，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》                                        |
| 2008       | 内存控制器集成进 CPU            | 访存延迟下降，NUMA 概念普及，见《[NUMA](/0158_Hardware_NUMA)》                                            |
| 2011 起     | AVX 等向量扩展               | SIMD 位宽不断增加，见《[SIMD 概览](/0007_Hardware_SIMD)》                                              |
| 2020 前后    | Arm 进入桌面与服务器            | 异构与定制化成为趋势                                                                                 |
| 2021 起     | Hybrid、芯粒、专用加速（NPU/AMX） | 见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》《[NPU](/0367_Hardware_CPU_Intel_NPU)》             |

表中三列：「年代」是大致时间，「转折」是事件，「影响」是对后来设计的作用。

## 摩尔定律与登纳德缩放

**摩尔定律**：集成电路上的晶体管数量大约每 18\~24 个月翻一番。

$$ N(t) = N\_0 \\cdot 2^{,t / T} $$

其中：

  - $N(t)$：$t$ 年后单颗芯片上的晶体管数量
  - $N\_0$：起始年份的晶体管数量
  - $t$：经过的年数
  - $T$：翻倍周期，约 2 年（常被说成 18\~24 个月）

例如 4004 约有 2300 个晶体管；今天的高端处理器有数百亿个晶体管，约经历了 $\\log\_2(10^{11}/2300)
\\approx 25$ 次翻倍，与 50 多年的时间量级吻合。

**登纳德缩放（Dennard Scaling）** 指晶体管缩小时，功耗密度保持不变，因此可以同时提高频率而不增加功耗。这一规律在
**2005 年前后失效**：电压不能再随尺寸继续下降，漏电增大，**频率提升停滞**（"功耗墙"）。于是处理器的提升转向：

  - **更多的核心**（多核，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》）；
  - **更宽的并行**（SIMD、GPU）；
  - **专用加速器**（NPU、AMX）；
  - **异构核心**（大小核）。

频率与功耗的关系见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## 相关文章

  - 各代 Intel 微架构的详细表格见《[Intel CPU](/0003_Hardware_CPU_Intel)》。
  - 代号、产品线与微架构的对应见《[Intel CPU
    代号与产品线](/0365_Hardware_CPU_Intel_Codename)》。
  - 总览见《[CPU 概览](/0002_Hardware_CPU)》。

## Reference

  - [Intel 4004 - Wikipedia](https://en.wikipedia.org/wiki/Intel_4004)
  - [Moore's law -
    Wikipedia](https://en.wikipedia.org/wiki/Moore%27s_law)
  - [Dennard scaling -
    Wikipedia](https://en.wikipedia.org/wiki/Dennard_scaling)
  - [Microprocessor chronology -
    Wikipedia](https://en.wikipedia.org/wiki/Microprocessor_chronology)
