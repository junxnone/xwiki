-----

| Title     | Hardware Perf                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:16:21Z`                               |
| Updated @ | `2026-11-29T12:16:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/405) |

-----

# 性能分析与基准

做性能优化最怕"凭感觉改"。**正确的流程是：先测量，再判断瓶颈在哪里，最后针对性优化，再测量验证。**
本文把本系列里与性能分析相关的方法、工具和基准负载串成一条工作流程，并指向各个具体文章。

## 一个通用的分析流程

``` mermaid
flowchart TB
    A["1 建立基线<br/>用基准负载测出机器的能力上限<br/>峰值算力、内存带宽"] --> B["2 测量程序<br/>时间、IPC、缓存缺失、带宽、频率、功耗"]
    B --> C["3 判断瓶颈类型<br/>Roofline · TMA"]
    C --> D{"瓶颈在哪？"}
    D -->|计算受限| E["向量化、多核、提高 IPC、用矩阵指令"]
    D -->|内存带宽受限| F["减少数据量、提高复用、低精度、算子融合"]
    D -->|内存延迟受限| G["提高内存级并行、预取、大页、改善数据结构"]
    D -->|前端 / 分支受限| H["改善代码布局、减少不可预测的分支"]
    D -->|功耗 / 温度受限| I["调整功耗墙、散热、降低指令密度"]
    E --> J["4 优化后重新测量，验证收益"]
    F --> J
    G --> J
    H --> J
    I --> J
    J --> B
```

图中：

  - **步骤 1 建立基线**：先知道机器理论和实测的上限（峰值算力、峰值带宽），否则无法判断程序"够不够快"。
  - **步骤 2\~3**：测量程序，再用 Roofline 或 TMA 判断瓶颈类型。
  - **分支**：不同瓶颈对应不同的优化方向，如果方向选错，投入再多也没有收益。
  - **步骤 4**：优化后**必须重新测量**，形成闭环。

## 方法与工具一览

| 层面     | 方法 / 工具                       | 回答的问题                 | 文章                                                                                                                             |
| ------ | ----------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 机器上限   | STREAM、MLC（带宽）；GEMM（算力）       | 这台机器最多能算多快、搬多快？       | 《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》                                        |
| 瓶颈判断   | **Roofline 模型**               | 程序受算力还是带宽限制？离上限有多远？   | 《[Roofline 模型](/0406_Hardware_Perf_Roofline)》                                                                                  |
| 瓶颈判断   | **TMA（自顶向下分析）**               | 周期花在前端、后端、分支还是正常退休？   | 《[前端与后端](/0361_Hardware_CPU_FrontBack)》、[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)                                   |
| 事件计数   | **PMU / perf**                | IPC 多少？缓存、TLB、分支缺失多少？ | 《[PMUs](/0243_Hardware_PMUs)》                                                                                                  |
| 热点定位   | perf record、VTune             | 时间花在哪些函数、哪些指令？        | [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)、[Linux 程序性能分析工具](https://junxnone.github.io/opt/#/0005_Tools_Linux) |
| 频率与功耗  | turbostat、RAPL、HWiNFO         | 实际频率是多少？被功耗墙或温度限制了吗？  | 《[turbostat](/0399_Hardware_PMUs_Turbostat)》《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》《[CPU-Z 与 HWiNFO](/0402_Hardware_Info_CPUZ)》  |
| 硬件配置核对 | lscpu、lspci、dmidecode         | 配置是否符合预期？链路、内存通道正常吗？  | 《[硬件信息](/0400_Hardware_Info)》《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》                                                      |
| 指令级    | 汇编、llvm-mca、uops.info         | 编译器生成了什么指令？端口压力如何？    | 《[汇编入门](/0357_Hardware_CPU_Assembly)》《[执行端口](/0362_Hardware_CPU_Ports)》                                                        |
| GPU    | nvidia-smi、Nsight、XPU Manager | GPU 利用率、显存、功耗如何？      | 《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》《[XPU Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》                         |

表中四列：「层面」是分析层次，「方法 / 工具」是手段，「回答的问题」是它能解决什么，「文章」是对应的详细说明。

## 示例负载与库

用于练习、比较和验证性能的常见程序和库：

| 名称                         | 类型    | 说明                                                               |
| -------------------------- | ----- | ---------------------------------------------------------------- |
| [iso3dfd](/0209_X_iso3dfd) | 示例负载  | 3D 有限差分模板计算，典型的访存密集型 HPC 内核，用于演示 SIMD、多线程、缓存分块优化                 |
| STREAM                     | 带宽基准  | 内存带宽的行业标准测试，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》         |
| GEMM（矩阵乘）                  | 算力基准  | 计算受限的典型负载，见《[oneMKL](/0403_X_BLAS_oneMKL)》《[BLAS](/0179_X_BLAS)》 |
| oneDNN `benchdnn`          | 算子基准  | 神经网络算子的性能测试，见《[oneDNN](/0404_Programing_Library_oneDNN)》         |
| HPL / HPCG                 | 超算基准  | Top500 使用的 Linpack 与共轭梯度                                         |
| MLPerf                     | AI 基准 | 训练与推理的标准基准套件                                                     |

表中三列：「名称」是基准或库，「类型」是它的角色，「说明」是特点和链接。**不同基准暴露不同瓶颈**：GEMM 看算力，STREAM
看带宽，iso3dfd 看缓存与带宽的综合表现。

## 测试时的通用注意事项

| 事项        | 做法                                                                                     |
| --------- | -------------------------------------------------------------------------------------- |
| 环境稳定      | 固定电源模式与频率策略、关闭无关后台程序，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                       |
| 预热        | 先运行几次让缓存、频率、温度达到稳态，丢弃第一次结果                                                             |
| 多次重复      | 报告最小值 / 中位数及波动范围，不要只看一次                                                                |
| 线程与内存绑定   | 绑核、绑 NUMA 节点，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》《[NUMA](/0158_Hardware_NUMA)》     |
| 数据规模      | 工作集要代表真实使用（既不能小到全部装进缓存，也要与实际一致），见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| 同时记录频率与温度 | 才能解释结果为什么不同，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》                              |
| 记录完整配置    | CPU、内存频率与通道、BIOS 设置、编译器与选项、库版本，见《[硬件信息](/0400_Hardware_Info)》                          |
| 编译选项      | `-O3 -march=native` 等，注意向量化是否生效，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》                |

表中两列：「事项」是要点，「做法」是具体操作。

## 相关文章

  - 整个硬件系列的学习路径见《[硬件 RoadMap](/0339_Hardware_RoadMap)》。

## Reference

  - [Roofline: An Insightful Visual Performance Model for Multicore
    Architectures (Williams et
    al., 2009)](https://dl.acm.org/doi/10.1145/1498765.1498785)
  - [Performance Analysis and Tuning on Modern CPUs (Denis
    Bakhvalov)](https://book.easyperf.org/)
  - [Brendan Gregg: Systems
    Performance](https://www.brendangregg.com/systems-performance-2nd-edition-book.html)
  - [MLPerf - MLCommons](https://mlcommons.org/benchmarks/)
