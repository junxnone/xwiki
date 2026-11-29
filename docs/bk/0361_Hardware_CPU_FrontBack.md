-----

| Title     | Hardware CPU FrontBack                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:40Z`                               |
| Updated @ | `2026-11-29T11:36:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/361) |

-----

# 前端与后端

分析 CPU
性能时，常把核心流水线分成\*\*前端（Front-End）**和**后端（Back-End）\*\*两部分：前端负责"**把指令喂进来**"，后端负责"**把指令执行完**"。两者之间用队列解耦，性能瓶颈要么卡在前端没有足够的指令，要么卡在后端来不及执行。

## 整体结构

``` mermaid
flowchart LR
    subgraph FE["前端 Front-End"]
        BP[分支预测<br/>BTB] --> FETCH[取指<br/>L1 指令缓存]
        FETCH --> DEC[译码<br/>传统译码器]
        FETCH --> UOPC[uop 缓存]
        DEC --> Q[微操作队列]
        UOPC --> Q
    end
    Q -->|每周期 N 个 uop| ALLOC
    subgraph BE["后端 Back-End"]
        ALLOC[分配 / 重命名<br/>写入 ROB] --> SCH[调度器]
        SCH --> EXE[执行端口<br/>ALU · FPU · AGU]
        EXE --> MEM[Load/Store<br/>数据缓存 L1D]
        EXE --> RET[退休<br/>按序提交]
    end
```

图中：

  - **前端**：分支预测器告诉取指单元下一步该取哪里；取指单元从 L1 指令缓存读取指令；经**译码器**或**uop
    缓存**得到微操作（uop），放入微操作队列。
  - **队列分界线**：前端以每周期最多 $N$ 个 uop 的速度向后端供应，$N$ 就是核心的**分配宽度**（也是 TMA
    里的"流水线槽位"宽度）。
  - **后端**：分配/重命名阶段给每个 uop 分配物理寄存器和 ROB
    表项，调度器等待操作数就绪后发射到执行端口，**乱序执行**，结果经
    Load/Store 单元访问数据缓存，最后**按序退休**。
  - 本图对应的概念：流水线见《[流水线](/0359_Hardware_CPU_Pipeline)》，乱序执行见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

## 前端：喂指令

| 组件           | 作用                                                   | 瓶颈表现                        |
| ------------ | ---------------------------------------------------- | --------------------------- |
| 分支预测器 / BTB  | 预测分支方向和目标地址，保持取指不停顿，见《[分支预测](/0219_Hardware_CPU_BP)》 | 预测失败后要重新取指，前端空转             |
| 指令缓存 L1I     | 存放最近用到的指令                                            | 代码体积大、跳转分散时 I-Cache 缺失，取指停顿 |
| 指令 TLB（ITLB） | 指令地址的虚拟到物理转换                                         | 代码跨页多时 ITLB 缺失              |
| 译码器          | 把 x86 变长指令译成定长 uop，复杂指令要借助微码（MSROM）                  | 变长指令难译码，复杂指令译码慢             |
| uop 缓存（DSB）  | 缓存已译码的 uop，命中则**绕过译码器**，更快更省电                        | 热点循环太大放不进 uop 缓存            |
| 循环流检测器（LSD）  | 小循环直接从队列回放 uop，连取指也省了                                | 仅对很小的循环有效                   |

表中三列：「组件」是硬件模块，「作用」是功能，「瓶颈表现」是它成为瓶颈时的现象。Intel 的 DSB（Decoded Stream
Buffer）、LSD（Loop Stream Detector）和传统译码路径 MITE（Micro-Instruction
Translation Engine）是三条为后端供应 uop 的路径。

**x86 前端特别复杂**：指令长度 1\~15 字节，边界要边译码边确定；因此引入 uop 缓存减轻压力。ARM64
指令定长，前端相对简单。

## 后端：执行指令

| 组件            | 作用                                                        | 瓶颈表现                           |
| ------------- | --------------------------------------------------------- | ------------------------------ |
| 分配 / 重命名      | 每周期给 N 个 uop 分配物理寄存器与 ROB 项                               | 物理寄存器或 ROB 耗尽，分配停顿             |
| ROB           | 记录在途指令，保证按序退休                                             | 队头长延迟指令（如缓存缺失 load）堵住退休，ROB 填满 |
| 调度器 / 保留站     | 等待操作数就绪，选择可执行的 uop 发射                                     | 某类端口队列满                        |
| 执行端口          | ALU、乘除、浮点/向量、分支、地址生成等，见《[执行端口](/0362_Hardware_CPU_Ports)》 | 某类端口饱和（如向量乘加），其他端口空闲           |
| Load/Store 单元 | 访存与地址计算，访问 L1D、TLB                                        | 缓存缺失、带宽不足、store 转发失败           |
| 退休            | 按序提交，释放资源                                                 | 受 ROB 队头影响                     |

表中三列：「组件」是硬件模块，「作用」是功能，「瓶颈表现」是成为瓶颈时的现象。后端瓶颈可以进一步分为**核心受限（执行单元不够）**和**内存受限（等数据）**。

## 自顶向下分析（TMA）

Intel 的 **TMA（Top-down Microarchitecture Analysis）**
方法把每个周期的"流水线槽位"分成四类，帮助快速判断瓶颈：

``` mermaid
flowchart TB
    S[所有流水线槽位] --> A{槽位是否被分配?}
    A -->|没有| FB[前端受限<br/>Frontend Bound]
    A -->|有| B{后续是否退休?}
    B -->|没有 被冲刷| BS[错误推测<br/>Bad Speculation]
    B -->|是| C{后端是否阻塞?}
    C -->|后端拒收| BB[后端受限<br/>Backend Bound]
    C -->|否| RT[正常退休<br/>Retiring]
```

图中：

  - 先看槽位有没有被分配：**没有被分配且不是因为后端挡住**，说明前端供应不足，归为**前端受限**。
  - 分配了但最终没有退休（因为分支预测失败被冲刷），归为**错误推测**。
  - 分配了、后端因资源不足拒收的，归为**后端受限**。
  - 分配并最终退休的是有效工作，归为**正常退休**。

这四类占比之和为 1：

$$ \\text{Retiring} + \\text{Bad Speculation} + \\text{Frontend Bound} +
\\text{Backend Bound} = 1 $$

每一类的计算以**槽位**为单位：

$$ \\text{slots} = W \\times \\text{cycles} $$

其中：

  - $W$：核心的流水线宽度，即每周期的分配宽度（如 Skylake 为 4，较新的核心为 6）
  - $\\text{cycles}$：这段时间的总时钟周期数
  - 各类占比 = 属于该类的槽位数 ÷ $\\text{slots}$

| 类别              | 值高意味着                   | 常见对策                                |
| --------------- | ----------------------- | ----------------------------------- |
| Retiring        | 效率高；若也高但程序仍慢，要减少指令数或向量化 | 算法优化、SIMD                           |
| Frontend Bound  | 前端喂不饱后端                 | 缩小代码体积、优化布局、PGO、改善 I-Cache/uop 缓存命中 |
| Bad Speculation | 分支预测失败多                 | 减少不可预测分支、改用无分支写法                    |
| Backend Bound   | 等数据或执行单元不够              | 改善缓存局部性、减少依赖、均衡端口使用                 |

表中三列：「类别」是 TMA 一级分类，「值高意味着」是含义，「常见对策」是优化方向。具体方法见
[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)，工具使用见
[VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)。

## 前后端宽度的演进

| 核心                  | 年代   | 分配宽度（约） | ROB 大小（约） |
| ------------------- | ---- | ------- | --------- |
| Skylake             | 2015 | 4       | 224       |
| Sunny Cove          | 2019 | 5       | 352       |
| Golden Cove（P-Core） | 2021 | 6       | 512       |

表中四列：「核心」是 Intel 微架构，「年代」是首次发布时间，「分配宽度」是每周期可分配的 uop 数，「ROB
大小」是重排序缓冲的表项数，均为公开资料中的大致数值。**每代核心都在加宽前端、增大后端的乱序窗口**，更详细的代际信息见《[Intel
CPU](/0003_Hardware_CPU_Intel)》《[P-Core 与
E-Core](/0215_Hardware_CPU_Intel_PECore)》。

## 相关文章

  - 后端的并行执行资源见《[执行端口](/0362_Hardware_CPU_Ports)》。
  - 缓存对前后端的影响见《[Cache](/0016_Hardware_CPU_Cache)》。
  - 总览见《[CPU 概览](/0002_Hardware_CPU)》。

## Reference

  - [A Top-Down Method for Performance Analysis and Counters
    Architecture
    (Yasin, 2014)](https://ieeexplore.ieee.org/document/6844459)
  - [Intel 64 and IA-32 Architectures Optimization Reference
    Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
  - [Top-down Microarchitecture Analysis Method - Intel VTune
    文档](https://www.intel.com/content/www/us/en/docs/vtune-profiler/cookbook/current/top-down-microarchitecture-analysis-method.html)
  - [WikiChip: Golden
    Cove](https://en.wikichip.org/wiki/intel/microarchitectures/golden_cove)
