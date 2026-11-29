---
Title | Hardware CPU Pipeline
-- | --
Created @ | `2026-11-29T11:36:34Z`
Updated @| `2026-11-29T11:36:34Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/359)

---
# 流水线

**流水线（Pipeline）把一条指令的执行拆成多个阶段，让多条指令像工厂流水线一样重叠执行**。每个阶段只做一小部分工作，因此时钟可以更快，同时每个周期都有指令完成，**吞吐率大幅提高**。

## 经典五级流水线

最经典的 RISC 流水线分为五个阶段：

| 阶段 | 缩写 | 工作 |
| -- | -- | -- |
| 取指 | IF（Instruction Fetch） | 按 PC 从指令缓存取出指令 |
| 译码 | ID（Instruction Decode） | 译码，读取寄存器 |
| 执行 | EX（Execute） | ALU 运算，或计算访存地址 |
| 访存 | MEM（Memory Access） | 读写数据缓存 |
| 写回 | WB（Write Back） | 把结果写回寄存器 |

表中三列：「阶段」是中文名，「缩写」是通用英文缩写，「工作」是该阶段做的事。这五个阶段对应《[冯诺依曼结构](/0340_Hardware_VonNeumann)》里的取指、译码、执行、写回循环。

## 流水线如何重叠执行

下表展示 4 条指令在理想流水线中的执行情况，横轴是时钟周期：

| 指令 | 周期 1 | 周期 2 | 周期 3 | 周期 4 | 周期 5 | 周期 6 | 周期 7 | 周期 8 |
| -- | -- | -- | -- | -- | -- | -- | -- | -- |
| I1 | IF | ID | EX | MEM | WB | | | |
| I2 | | IF | ID | EX | MEM | WB | | |
| I3 | | | IF | ID | EX | MEM | WB | |
| I4 | | | | IF | ID | EX | MEM | WB |

表中每一行是一条指令，每一列是一个时钟周期，格子里是该指令此周期所在的阶段。可以看到：

- 每条指令仍然需要 5 个周期才能完成（**延迟没有变短**）。
- 但从周期 5 开始，**每个周期都有一条指令完成**（**吞吐率提高到每周期 1 条**）。

## 加速比

设流水线有 $k$ 个阶段，每个阶段耗时 $\tau$，执行 $n$ 条指令：

$$
T_{\text{no-pipe}} = n\,k\,\tau, \qquad T_{\text{pipe}} = (k + n - 1)\,\tau
$$

$$
S = \frac{T_{\text{no-pipe}}}{T_{\text{pipe}}} = \frac{n\,k}{k + n - 1} \;\xrightarrow{\,n \to \infty\,}\; k
$$

其中：

- $k$：流水线级数
- $n$：指令条数
- $\tau$：每级耗时，也就是时钟周期（取最慢一级的时间）
- $T_{\text{no-pipe}}$：不使用流水线的总时间，每条指令串行走完 $k$ 个阶段
- $T_{\text{pipe}}$：流水线总时间，前 $k$ 个周期填满流水线，之后每周期完成一条
- $S$：加速比，指令很多时趋近于级数 $k$

这是理想上限。**实际加速比远小于 $k$，因为存在各种"冒险"（hazard）导致流水线停顿**。

## 流水线冒险

| 冒险类型 | 原因 | 例子 |
| -- | -- | -- |
| 结构冒险 | 两条指令同一周期需要同一个硬件资源 | 取指和访存同时访问同一个存储器端口 |
| 数据冒险 | 后一条指令需要前一条指令还没算出的结果 | `add r1, r2, r3` 后紧跟 `sub r4, r1, r5`（读后写 RAW） |
| 控制冒险 | 分支指令的结果决定下一条取哪里，取指已经走在前面 | `beq` 之后不知道该取哪一条 |

表中三列：「冒险类型」是名称，「原因」是产生条件，「例子」是典型情况。

**数据冒险**按先后访问关系又分为三种：

| 类型 | 含义 | 是否真依赖 |
| -- | -- | -- |
| RAW（Read After Write） | 先写后读，后一条要用前一条的结果 | 真依赖，无法消除 |
| WAR（Write After Read） | 先读后写，写覆盖了前面还没读的值 | 假依赖，可用寄存器重命名消除 |
| WAW（Write After Write） | 两条指令写同一个寄存器 | 假依赖，可用寄存器重命名消除 |

表中三列：「类型」是缩写，「含义」是顺序关系，「是否真依赖」说明能否通过硬件消除。**真依赖决定了指令间的最大并行度**。

## 缓解冒险的办法

```mermaid
flowchart TB
    H[冒险导致停顿] --> F[数据旁路 Forwarding<br/>把 EX 结果直接送给下一条指令]
    H --> S[插入气泡 Stall<br/>等待数据就绪]
    H --> B[分支预测<br/>猜测方向，预先取指]
    H --> R[寄存器重命名 + 乱序执行<br/>先执行不依赖的指令]
```

图中：

- **旁路（Forwarding）**：不必等结果写回寄存器，就把 EX 阶段的输出直接送回下一条指令的输入，把停顿从 2~3 个周期降到 0~1 个。
- **气泡（Stall）**：实在无法避免时，插入空操作等待，如加载指令后立即使用该值（load-use 冒险）通常至少停 1 个周期。
- **分支预测**：猜测分支方向，继续取指，猜错再冲刷流水线，见《[分支预测](/0219_Hardware_CPU_BP)》。
- **寄存器重命名与乱序执行**：消除假依赖，并在等待时先执行后面不依赖的指令，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

停顿对性能的影响可以用 CPI 表示：

$$
CPI = CPI_{\text{ideal}} + \text{stall cycles per instruction}
$$

其中：

- $CPI_{\text{ideal}}$：理想流水线的 CPI，标量流水线为 1
- $\text{stall cycles per instruction}$：平均每条指令因冒险等待的周期数，来自数据、控制、缓存缺失等

## 深度流水线的取舍

更多的级数意味着每级工作更少，**可以跑更高的频率**，但：

- 分支预测失败的代价更大：需要清空更多级。
- 数据旁路和控制逻辑更复杂，功耗更高。
- 级间寄存器的开销占比上升。

| 微架构 | 大约流水线级数 | 特点 |
| -- | -- | -- |
| Pentium III | 约 10 | 平衡 |
| Pentium 4（NetBurst） | 20~31 | 追求高频，功耗高，效率低，后被放弃 |
| 现代 Intel / AMD 核心 | 约 14~20（预测命中的路径） | 在频率、IPC 和功耗间折中 |

表中三列：「微架构」是代表，「大约流水线级数」是粗略数量级，「特点」是取舍。具体级数官方很少公布，不同资料略有出入，这里只表示数量级。

## 现代 CPU 的流水线

现代 CPU 的流水线远比五级复杂：

- **前端**取指、译码后产生内部微操作（uop），**后端**乱序执行、退休，两端用队列解耦，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。
- 每周期可以同时处理多条指令（超标量），见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。
- 多个**执行端口**并行工作，见《[执行端口](/0362_Hardware_CPU_Ports)》。

## 相关文章

- 总览见《[CPU 概览](/0002_Hardware_CPU)》。
- 频率与功耗见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## Reference

- [Instruction pipelining - Wikipedia](https://en.wikipedia.org/wiki/Instruction_pipelining)
- [Classic RISC pipeline - Wikipedia](https://en.wikipedia.org/wiki/Classic_RISC_pipeline)
- Hennessy & Patterson, *Computer Architecture: A Quantitative Approach*, Appendix C

