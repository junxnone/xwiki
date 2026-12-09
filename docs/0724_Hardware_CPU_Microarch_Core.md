---
Title | Hardware CPU Microarch Core
-- | --
Created @ | `2026-12-09T10:47:29Z`
Updated @| `2026-12-09T10:55:28Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/724)

---
# 微架构核心机制：重命名 ROB 预测 与访存单元

现代高性能 CPU 能每周期执行多条指令，靠的是一组相互配合的机制：**寄存器重命名**消除假依赖，**重排序缓冲（ROB）**保证乱序执行后按序提交，**uop Cache** 与**分支预测**喂饱前端，**推测执行**在预测错误时能恢复，**访存单元**管理乱序的读写。本文把这五项放在一起讲。基础流水线见《[流水线](/0359_Hardware_CPU_Pipeline)》，乱序执行见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》，前后端见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。

## 寄存器重命名与 ROB

**假依赖**：指令之间有三类数据依赖：RAW（读后写，真依赖）、WAR（写后读）、WAW（写后写）。后两类只是因为**寄存器名字复用**，数据本身并不相关。**寄存器重命名**把指令里的架构寄存器（如 `rax`）映射到更多的**物理寄存器**，每次写入分配新的物理寄存器，WAR 与 WAW 随之消失。

```mermaid
flowchart LR
    DEC["译码后的 uop"] --> RAT["重命名：RAT 把架构寄存器映射到物理寄存器"]
    RAT --> ROB["分配 ROB 条目，按程序顺序记录"]
    RAT --> RS["进入调度器 / 保留站"]
    RS --> EXE["操作数就绪即可乱序执行"]
    EXE --> ROB
    ROB --> RET["按序提交（退休）：更新架构状态、释放旧物理寄存器"]
```

图中：重命名阶段使用 **RAT（寄存器别名表）**，同时在 **ROB** 里按程序顺序分配条目；调度器按操作数就绪情况乱序发射；执行结果写回物理寄存器并标记 ROB 条目完成；ROB 头部的指令按序**退休**，才真正更新对外可见的状态并释放旧的物理寄存器。

| 结构 | 作用 | 容量的意义 |
| -- | -- | -- |
| 物理寄存器堆（PRF） | 保存推测的值 | 限制可同时在飞的有结果指令数 |
| ROB | 保存所有在飞指令的顺序与状态 | 决定**乱序窗口**大小，窗口越大越能隐藏长延迟（如缓存缺失） |
| 调度器 / 保留站 | 等待操作数的指令 | 影响找到可并行指令的能力 |
| Load/Store 队列 | 在飞的访存指令 | 见下文访存单元 |

表中三列：「结构」「作用」「容量的意义」。近年核心的 ROB 容量从数百到近千项（各代不同，以厂商资料与微基准测量为准）。**零惯用语**优化：`xor eax, eax` 与 `mov` 消除可在重命名阶段完成，不占执行端口，见《[执行端口](/0362_Hardware_CPU_Ports)》。

## uop Cache 与循环流检测

x86 指令长度可变、译码复杂（CISC），译码器是前端瓶颈和功耗大户。**uop Cache**（Intel 称 DSB，AMD 称 Op Cache）缓存**已译码的微操作**，命中时绕过译码器，每周期可送出更多 uop 且更省电。

| 机制 | 说明 |
| -- | -- |
| 命中条件 | 取指地址对应的 uop 已缓存；容量约数千 uop 量级（各代不同） |
| 带来的变化 | 命中率高时前端吞吐接近后端宽度；代码**局部性好、热点循环小**更受益 |
| 循环流检测（LSD，Loop Stream Detector） | 极小循环被锁定在 uop 队列里反复发射，不再访问取指与译码，进一步省电；部分微架构因勘误或设计取舍把它关闭 |
| 前端停顿类型 | uop Cache 缺失时回退传统译码路径，吞吐骤降；可以用性能计数器区分，见《[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)》 |

表中两列：「机制」「说明」。**代码布局影响前端**：热点函数跨过过多 64 字节缓存行、对齐不当、巨大的内联展开，都会让 uop Cache 压力增大，编译器的对齐选项（`-falign-loops`）与 PGO 有帮助。

## 分支预测器 TAGE 与 BTB

分支预测基础见《[分支预测](/0219_Hardware_CPU_BP)》。预测要回答两个问题：**是否跳转**（方向预测）与**跳到哪**（目标预测）。

| 组件 | 作用 |
| -- | -- |
| **BTB（分支目标缓冲）** | 缓存分支指令的目标地址，多级（小而快的 L0/L1 与大而慢的 L2），还要识别该地址是否是分支 |
| 返回地址栈（RAS） | 预测 `ret` 的目标，对调用栈做压栈与弹栈 |
| 间接分支预测器 | 对虚函数、`switch` 表跳转，用历史预测多个目标 |
| **方向预测器** | 预测条件分支是否跳转 |

方向预测器的演进：静态预测 → 2 位饱和计数器 → 两级自适应（历史加模式表）→ gshare → 感知机（perceptron）→ **TAGE（TAgged GEometric history length）**。TAGE 用**几何增长的多个历史长度**，每个表带**标签**以避免别名；预测时取**命中且历史最长**的表的结果，没有命中就用基础预测器；更新时在预测错误时向更长历史的表分配新条目。它能同时捕捉短周期与长相关的模式，是现代高端核心预测器的基础（厂商实现多为 TAGE 的变体与混合体，细节通常不公开）。预测错误的代价约等于流水线深度（十几到二十个周期），所以数据相关的随机分支应尽量改成无分支或排序后处理。

## 推测执行与恢复

CPU 在分支结果出来前就**沿预测路径继续执行**，称为推测执行。要保证**推测错误时能无痕撤销**：

| 机制 | 作用 |
| -- | -- |
| 推测状态隔离 | 推测指令只写物理寄存器与 ROB，**退休前不更新架构状态** |
| 存储缓冲 | 推测的 store 先写进 store buffer，**退休后才写入缓存**，错误路径的 store 直接丢弃 |
| 分支错预测恢复 | 恢复 RAT 到分支点的检查点（或沿 ROB 回滚），清空错误路径的 uop，从正确地址重新取指 |
| 异常精确性 | 异常只在指令**退休时**才被处理，保证按程序顺序、先前指令都已完成，后续指令没有副作用 |

表中两列：「机制」「作用」。**安全含义**：推测执行遗留的**微架构侧效应**（缓存状态、预测器状态）不会被回滚，这是 Spectre/Meltdown 类漏洞的根源，见《[Spectre 与 Meltdown](/0767_Hardware_Security_SideChannel)》与《[CPU 安全](/0418_Hardware_CPU_Security)》。

## 访存单元 Load Store Buffer

访存单元（Load/Store Unit，LSU）处理所有内存读写，它必须在**乱序执行**的前提下维持**程序语义**与**内存模型**。

| 结构 | 作用 |
| -- | -- |
| **Load Buffer** | 记录在飞的 load，等待地址与数据，保证内存序 |
| **Store Buffer** | 记录在飞与已退休未写出的 store；退休后异步写入 L1，见《[内存模型](/0408_Hardware_CPU_MemoryModel)》的存储缓冲 |
| 地址生成单元（AGU） | 计算有效地址，专用端口 |
| **Store-to-Load 转发** | load 的地址命中 store buffer 里更早的 store，直接取其数据，无需等待写入缓存 |
| 内存依赖预测 | load 是否可以越过地址未知的更早 store 提前执行，用预测器猜测，猜错则回滚 |
| TLB 与缓存访问 | 地址翻译与 L1D 访问，见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》 |
| Fill Buffer / MSHR | 管理在飞的缓存缺失，决定**内存级并行**（MLP）上限 |
| 硬件预取 | 见《[预取](/0433_Hardware_CPU_Cache_Prefetch)》 |

表中两列：「结构」「作用」。性能含义：load 缓冲、store 缓冲、MSHR 的条目数，限制了能隐藏多少内存延迟；**指针追逐**无法并行，而独立的流式访问能填满 MSHR，见《[测量缓存大小与延迟](/0773_Hardware_Lab_Cache)》。**常见陷阱**：store 转发失败（load 的范围部分重叠或跨越多个 store，或地址对齐问题）会带来数十周期停顿；**4K 别名**（地址低 12 位相同导致误判依赖）；以及伪共享，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》。

## 相关文章

- 页表遍历与特权级见《[特权级 上下文切换 MMU 与 IOMMU](/0725_Hardware_CPU_Privilege)》；性能模型见《[CPI IPC 与 Amdahl 定律](/0731_Hardware_CPU_Perf_Model)》。

## Reference

- [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- Seznec, *A new case for the TAGE branch predictor*, MICRO 2011
- *Computer Architecture: A Quantitative Approach*, Hennessy & Patterson
- [Agner Fog: The microarchitecture of Intel, AMD and VIA CPUs](https://www.agner.org/optimize/microarchitecture.pdf)

