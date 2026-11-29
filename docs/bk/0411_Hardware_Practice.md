-----

| Title     | Hardware Practice                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:39Z`                               |
| Updated @ | `2026-11-29T13:20:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/411) |

-----

# 实战与选型

前面各章讲的是**原理**：CPU 怎么执行、数据怎么流动、SIMD 和 GPU
怎么并行、怎么测量。本章把这些原理**串起来用在具体问题上**：一个程序怎么一步步优化、性能不对时怎么排查、买什么硬件、怎么配置。**原理
+ 方法 + 案例 + 决策**，才是完整的硬件知识。

## 本章内容

| 主题    | 解决的问题                                 | 文章                                                      |
| ----- | ------------------------------------- | ------------------------------------------------------- |
| 优化案例  | 一个完整的 GEMM 从朴素实现优化到接近峰值，每一步用到哪一章的哪个知识 | 《[GEMM 优化演进](/0412_Hardware_Practice_GEMM)》             |
| 排查    | 程序慢 / 内存慢 / GPU 慢 / 结果抖动，按症状走决策树      | 《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》   |
| 选型    | CPU、GPU、NPU 怎么选，各自适合什么负载              | 《[CPU GPU NPU 选型指南](/0450_Hardware_Practice_Selection)》 |
| 配置    | 内存通道、容量、存储、网络怎么搭配才不浪费                 | 《[内存与存储配置指南](/0451_Hardware_Practice_Config)》           |
| 功耗与散热 | 功耗预算、散热、机房 / 机箱设计                     | 《[功耗与散热预算](/0452_Hardware_Practice_PowerThermal)》       |

表中三列：「主题」是方向，「解决的问题」是目标，「文章」是详细内容。

## 把原理映射到实战

``` mermaid
flowchart LR
    P1["原理<br/>缓存 · SIMD · 端口 · 内存 · PCIe · GPU"] --> M["方法<br/>perf · Roofline · TMA · STREAM"]
    M --> C["案例<br/>GEMM 优化演进"]
    M --> D["排查<br/>症状 → 瓶颈 → 对策"]
    P1 --> S["选型与配置<br/>按负载特征选硬件"]
    C --> O["优化后的程序"]
    D --> O
    S --> O
```

图中：

  - **原理**是前面八章的内容，**方法**是第 7、8 章的工具和模型。
  - **案例**展示方法与原理如何配合完成一次完整优化；**排查**把常见症状归纳成决策树；**选型与配置**用原理反推"该买什么、怎么配"。
  - 三者共同的目标是得到一个**运行在合适硬件上、没有明显瓶颈**的程序。

## 实战中的通用原则

| 原则             | 说明                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------- |
| **先测量，再判断**    | 用 `perf`、Roofline、TMA 找到真正的瓶颈，见《[perf 使用实战](/0410_Hardware_PMUs_Perf)》《[Roofline 模型](/0406_Hardware_Perf_Roofline)》 |
| **先知道上限**      | 用 STREAM 和 GEMM 测出机器的带宽和算力上限，再看程序离它多远，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》                                  |
| **一次只改一个变量**   | 否则无法知道哪项改动起了作用                                                                                                      |
| **控制环境**       | 固定频率、绑核、预热、多次重复，见《[性能分析与基准](/0405_Hardware_Perf)》                                                                   |
| **优化数据，再优化代码** | 访存常常比计算更决定性能，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》                                                          |
| **选对硬件比调优更重要** | 瓶颈在带宽时，换更高带宽的硬件比改代码更有效，见《[CPU GPU NPU 选型指南](/0450_Hardware_Practice_Selection)》                                     |

表中两列：「原则」是做法，「说明」是理由。

## 相关路线

  - 程序层面的优化方法（循环、向量化、并行、库）见 [程序性能优化
    RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)。
  - 系统层面的性能与排错（CPU、内存、磁盘、网络观测）见 [Linux
    RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) 的第 4
    章。
  - 整个硬件系列的学习路径见《[硬件
    RoadMap](/0339_Hardware_RoadMap)》和《[阅读路径](/0453_Hardware_Paths)》。

## Reference

  - [Systems Performance, 2nd Edition (Brendan
    Gregg)](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
  - [Performance Analysis and Tuning on Modern CPUs (Denis
    Bakhvalov)](https://book.easyperf.org/)
  - Hennessy & Patterson, *Computer Architecture: A Quantitative
    Approach*
