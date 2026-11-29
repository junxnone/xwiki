-----

| Title     | Hardware CPU Hybrid                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2024-04-11T00:38:58Z`                               |
| Updated @ | `2026-11-29T11:37:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/302) |

-----

# Hybrid

**Hybrid（异构多核）指在同一颗处理器里放入两种或多种性能与能效不同的核心**，一般指**大小核架构**：少量高性能的"大核"负责对延迟敏感的任务，较多的低功耗"小核"负责后台和多线程吞吐，在相同功耗下获得更高的整体性能和更长的续航。

  - 一般指 大小核架构, 能效高
  - Arm big.LITTLE 2011（Cortex-A15 + Cortex-A7）
  - Intel AlderLake
  - AMD Zen4c

## 为什么要有大小核

功耗与频率近似成立方关系，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》：

$$ P \\propto f \\cdot V^{2} \\approx f^{3} $$

其中 $P$ 是功耗，$f$ 是频率，$V$ 是电压（随频率升高而升高）。

  - 单个大核追求高频和宽发射，性能强但**每瓦性能低**。
  - 小核结构简单、频率较低，**面积小、每瓦性能高**。
  - 同样的芯片面积和功耗预算下，**用若干小核替换一个大核，多线程吞吐可以更高**；而少数大核仍保证单线程响应速度。

| 目标          | 大核（高性能核）     | 小核（高能效核）       |
| ----------- | ------------ | -------------- |
| 单线程性能       | 高            | 较低             |
| 多线程吞吐（相同面积） | 较低           | 更高             |
| 每瓦性能        | 较低           | 高              |
| 典型负载        | 前台交互、游戏、延迟敏感 | 后台任务、批处理、低负载待机 |

表中三列：「目标」是评价维度，后两列是两类核心的表现。大小核的组合让处理器在**突发高性能**与**长时间低功耗**之间灵活切换。

## 主要实现

| 厂商 / 平台  | 名称                           | 核心组合                                      | 备注                                                    |
| -------- | ---------------------------- | ----------------------------------------- | ----------------------------------------------------- |
| Arm      | big.LITTLE（2011 年提出）、DynamIQ | 大核（Cortex-A7x、Cortex-X）+ 小核（Cortex-A5x）   | 手机、平板的主流设计，三档或更多核心                                    |
| Apple    | M 系列、A 系列                    | 性能核 + 能效核                                 | 同样基于 Arm 指令集，调度由 macOS / iOS 负责                       |
| Intel    | Alder Lake（12 代）起            | P-Core + E-Core，Meteor Lake 起再加低功耗 E-Core | 见《[P-Core 与 E-Core](/0215_Hardware_CPU_Intel_PECore)》 |
| AMD      | Zen 4c / Zen 5c              | 同一指令集的"紧凑核"                               | 与标准核**指令集和特性相同**，只是面积更小、频率更低，调度更简单                    |
| Qualcomm | Snapdragon X / 8 系           | Oryon 核心 / Kryo 大中小核                      | Windows on Arm、手机                                     |

表中四列：「厂商 / 平台」是产品方，「名称」是该技术或产品系列，「核心组合」是大小核搭配，「备注」补充特点。

**同构异频 vs 异构指令集**：AMD 的 c 核与标准核是同一个 ISA，只在微架构规模上不同；Intel 早期的 Alder Lake
中 P-Core 支持 AVX-512 而 E-Core 不支持，导致**同一颗芯片内部指令集不对称**，所以厂商最终在客户端禁用了
AVX-512。**核心之间指令集的一致性**是 Hybrid 设计的重要约束，见《[指令集 x86 与
ARM](/0355_Hardware_CPU_ISA)》。

## 架构示意

``` mermaid
flowchart TB
    subgraph CPU["Hybrid 处理器"]
        subgraph P["大核集群（P-Core）"]
            P1[P-Core]
            P2[P-Core]
        end
        subgraph E["小核集群（E-Core）"]
            E1[E-Core]
            E2[E-Core]
            E3[E-Core]
            E4[E-Core]
        end
        L3[共享 L3 缓存 / 互联]
    end
    P --> L3
    E --> L3
    L3 --> MEM[(内存)]
    OS[操作系统调度器] -.->|决定线程放哪类核心| P
    OS -.-> E
```

图中：

  - 大核与小核通常分成各自的**集群**，同一集群内核心共享一部分缓存（如小核集群共享 L2）。
  - 两类核心共同连接共享的 L3 与内存，因此内存带宽和缓存是被所有核心**共同使用**的。
  - **虚线**表示操作系统调度器决定线程运行在哪类核心上，这是 Hybrid 架构软件方面的核心难题。

## 软件面临的挑战

| 挑战      | 说明                                                                                                                |
| ------- | ----------------------------------------------------------------------------------------------------------------- |
| 线程放置    | 前台、延迟敏感的线程应放大核，后台线程放小核；仅凭占用率判断并不准确，Intel 为此增加了硬件辅助，见《[Thread Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》 |
| 并行任务划分  | 核心性能不均等，**把任务平均分给所有线程，会让大核等小核**；需要动态调度（任务窃取、分块较小）                                                                 |
| 性能测试    | 同一程序多次运行结果可能因调度而不同，需要绑核或固定核心类型                                                                                    |
| 超线程交互   | 大核通常有 SMT，小核没有，逻辑核心数 ≠ 物理核心数，见《[超线程](/0295_Hardware_CPU_HT)》                                                      |
| 指令集一致性  | 核心之间支持的指令必须一致，否则程序迁移核心后会崩溃                                                                                        |
| 缓存与内存带宽 | 小核集群共享缓存，容量与带宽被多个核心争抢                                                                                             |

表中两列：「挑战」是问题，「说明」是原因与对策。

## 如何使用

  - **普通应用**：交给操作系统调度；现代 Windows 11、Linux、macOS 都对 Hybrid 有专门优化。
  - **高性能计算**：根据核心类型设置线程数和绑核策略，参见《[多核与多路](/0363_Hardware_CPU_MultiCore)》。
  - **查看核心类型**：

<!-- end list -->

``` bash
cat /sys/devices/cpu_core/cpus    # Intel P-Core（Linux）
cat /sys/devices/cpu_atom/cpus    # Intel E-Core（Linux）
lscpu -e                          # 查看每个逻辑 CPU 的最大频率
```

## Reference

  - [技术解读: vCPU 从 SMP 走向
    Hybrid](https://blog.csdn.net/csdnnews/article/details/131485743)
  - [big.LITTLE -
    Wikipedia](https://en.wikipedia.org/wiki/ARM_big.LITTLE)
  - [Heterogeneous computing -
    Wikipedia](https://en.wikipedia.org/wiki/Heterogeneous_computing)
  - [Alder Lake - Wikipedia](https://en.wikipedia.org/wiki/Alder_Lake)
