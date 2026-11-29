-----

| Title     | Hardware CPU MemoryModel                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:30Z`                               |
| Updated @ | `2026-11-29T13:20:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/408) |

-----

# 内存模型与内存序

多核程序里有一个反直觉的事实：**一个线程看到的内存读写顺序，和另一个线程实际执行的顺序，可能并不一致**。哪些重排是允许的，由**内存一致性模型（Memory
Consistency Model）** 规定。它决定了无锁代码、自旋锁、`std::atomic` 的正确写法，也是 x86
上能跑的并发代码搬到 Arm 上就出 bug 的根本原因。缓存一致性协议见《[缓存一致性
MESI](/0370_Hardware_CPU_Cache_Coherence)》，原子操作见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》。

## 一致性（Coherence）与内存序（Consistency）

| 概念                       | 关心什么                     | 由谁保证                  |
| ------------------------ | ------------------------ | --------------------- |
| **缓存一致性（Coherence）**     | **同一个地址**上，所有核心看到的写入顺序一致 | 硬件协议（MESI 等）          |
| **内存一致性模型（Consistency）** | **不同地址**的读写，在不同核心看来的先后顺序 | 架构规范 + 程序员用的屏障 / 原子操作 |

表中三列：「概念」是名称，「关心什么」是范围，「由谁保证」是保证者。**即使有
MESI，不同地址的读写顺序仍然可能被重排**，因此还需要内存模型来约束。

## 为什么会重排

重排有三个来源，**任何一个都足以让代码行为"出乎意料"**：

``` mermaid
flowchart TB
    SRC["源代码顺序"] --> COMP["编译器重排<br/>优化时调整指令顺序"]
    COMP --> CPU["CPU 乱序执行<br/>流水线、乱序窗口"]
    CPU --> SB["存储缓冲 Store Buffer<br/>写先进缓冲，延后进入缓存"]
    SB --> VIS["对其他核心可见的顺序"]
```

图中：

  - **编译器**在不改变**单线程**语义的前提下，可以随意调整指令顺序、合并或消除访存。
  - **CPU
    乱序执行**让后面的读可能早于前面的写完成，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。
  - **存储缓冲**是最重要的一个：CPU 执行 store
    后，先把数据放进核心私有的缓冲区就继续往下走，**稍后才写入缓存、对其他核心可见**；而后面的
    load 可以直接越过它去读缓存，于是出现"先写后读"被重排为"先读后写"。

## 经典例子：存储缓冲（Store Buffering）

``` c
// 初始 x = 0, y = 0
// 线程 1            线程 2
x = 1;               y = 1;
r1 = y;              r2 = x;
```

直觉上，至少有一个线程能读到另一个线程写入的 1，所以 `r1 == 0 && r2 == 0` 不可能。**但在 x86
上它是可能发生的**：两个线程都把写放进了存储缓冲，还没对外可见，就各自读到了对方旧值 0。

## 各架构的内存模型

| 模型                              | 允许的重排                                            | 代表平台                          |
| ------------------------------- | ------------------------------------------------ | ----------------------------- |
| **顺序一致（SC）**                    | 无重排，所有核心看到同一个全局顺序                                | 理论模型；很慢，没有主流硬件默认采用            |
| **TSO（Total Store Order，全存储序）** | **只允许 store → load 重排**（写后读可以被读先完成）              | **x86 / x86-64**、SPARC TSO    |
| **弱内存模型**                       | **读 / 写之间的四种重排都允许**（读读、读写、写读、写写），只有依赖关系和显式屏障保证顺序 | **Arm、RISC-V（RVWMO）、PowerPC** |

表中三列：「模型」是名称，「允许的重排」是硬件会做的重排，「代表平台」是典型架构。弱模型给了硬件更多优化空间（更省电、更快），代价是**程序员必须用屏障或原子操作显式表达顺序**。指令集背景见《[指令集
x86 与 ARM](/0355_Hardware_CPU_ISA)》。

| 重排类型          | SC  | x86（TSO） | Arm / RISC-V |
| ------------- | --- | -------- | ------------ |
| Load → Load   | 不允许 | 不允许      | 允许           |
| Load → Store  | 不允许 | 不允许      | 允许           |
| Store → Store | 不允许 | 不允许      | 允许           |
| Store → Load  | 不允许 | **允许**   | 允许           |

表中四列：第一列是被重排的操作顺序（"A → B" 表示程序里先 A 后 B，硬件可能让 B 先可见），后三列是各模型是否允许。**x86
的模型较强，很多错误的并发代码在 x86 上"碰巧能跑"，换到 Arm 才暴露。**

## 消息传递：最常用的模式

``` c
// 线程 1（生产者）          // 线程 2（消费者）
data = 42;                    while (flag == 0) { }   // 等待
flag = 1;                     r = data;               // 期望读到 42
```

  - 在 **x86** 上，store→store、load→load 都不会被重排，这段代码"看起来"正确（但编译器仍可能重排，所以仍需要
    `std::atomic`）。
  - 在 **Arm** 上，线程 1 的两个写可能被重排，线程 2 可能看到 `flag == 1` 但 `data` 仍是旧值。

正确做法是用 **release / acquire** 语义：

``` cpp
#include <atomic>
int data = 0;
std::atomic<int> flag{0};

// 线程 1
data = 42;
flag.store(1, std::memory_order_release);     // release：此前的所有写，在 flag 可见之前先可见

// 线程 2
while (flag.load(std::memory_order_acquire) == 0) { }   // acquire：此后的读写不会被提前到它之前
int r = data;                                            // 保证读到 42
```

## 屏障（Fence）与 C++ memory\_order

| C++ memory\_order | 含义                    | 常见用途                       |
| ----------------- | --------------------- | -------------------------- |
| `relaxed`         | 只保证原子性，**不保证顺序**      | 计数器、统计                     |
| `acquire`（读）      | 之后的读写不能提前到它之前         | 获取锁、读取"数据已就绪"标志            |
| `release`（写）      | 之前的读写不能推迟到它之后         | 释放锁、发布"数据已就绪"              |
| `acq_rel`         | 同时有 acquire 与 release | 读-改-写操作（如 `fetch_add`、CAS） |
| `seq_cst`         | **全局顺序一致**，最强，**默认值** | 不确定时的安全选择                  |

表中三列：「memory\_order」是 C++11 的枚举，「含义」是保证的顺序，「常见用途」是典型场景。**acquire /
release 成对使用**建立"先发生于（happens-before）"关系：release 之前的写，对 acquire 之后的读可见。

这些语义在不同硬件上对应不同代价的指令：

| 操作                     | x86                               | Arm64                                  |
| ---------------------- | --------------------------------- | -------------------------------------- |
| acquire load           | 普通 `mov`（TSO 已保证）                 | `ldar`                                 |
| release store          | 普通 `mov`                          | `stlr`                                 |
| seq\_cst store         | `xchg`（或 `mov` + `mfence`），**较贵** | `stlr`（+ 配对 load 为 `ldar`）             |
| 全屏障                    | `mfence`                          | `dmb ish`                              |
| 读-改-写（CAS、`fetch_add`） | `lock cmpxchg`、`lock xadd`（自带全屏障） | `ldaxr/stlxr` 循环，或 LSE 原子指令（`casal` 等） |

表中三列：「操作」是 C++ 层面的语义，后两列是对应的汇编。可见 **x86 上 acquire / release
几乎免费，seq\_cst 的 store 和所有原子 RMW 才有可观代价；而 Arm
上每个同步点都有真实的屏障代价**，所以在 Arm 上不要滥用
`seq_cst`。

## `volatile` 不能代替原子

C/C++ 的 `volatile` 只告诉编译器"不要优化掉这次访问"，**不保证原子性，也不产生任何 CPU
屏障**，不能用于线程同步（Java 的 `volatile` 与此不同，它有
happens-before 语义）。多线程共享变量应使用 `std::atomic` 或互斥锁。

## 数据竞争

**数据竞争（Data Race）**：两个线程同时访问同一内存位置，**至少一个是写，且没有同步**。在 C++
里这是**未定义行为**——不只是"读到旧值"，而是编译器可以做任何假设，导致完全意想不到的结果。

  - 用互斥锁、原子操作保护共享数据。
  - 使用 **ThreadSanitizer**（`-fsanitize=thread`）检测数据竞争。
  - 内存模型的细节验证可以用 `herd7`、`litmus7` 等工具跑"石蕊测试（litmus test）"。

## 性能影响与建议

| 现象               | 说明                                                               | 建议                               |
| ---------------- | ---------------------------------------------------------------- | -------------------------------- |
| 屏障与 `lock` 指令很贵  | 要排空存储缓冲、等待之前的访存完成，约几十周期                                          | 减少同步频率，批量处理                      |
| `seq_cst` 默认值有代价 | 在 Arm 上尤其明显                                                      | 能证明 acquire / release 足够时使用更弱的顺序 |
| 伪共享放大屏障代价        | 同缓存行的写入会让屏障后的访存更慢，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》 | 对齐 / 填充                          |
| 过度使用锁            | 争用时线程睡眠与唤醒更贵                                                     | 分片、无锁结构，先测量再决定                   |

表中三列：「现象」是问题，「说明」是原因，「建议」是做法。

## 跨平台移植的检查清单

  - 在 x86 上通过的无锁代码，**必须在 Arm 上重新验证**（最好用 TSan 和压力测试）。
  - 搜索代码里的 `relaxed` 与裸写标志位的地方，确认顺序依赖是否被显式保证。
  - 查看生成的汇编是否包含预期的屏障指令，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。

## 相关文章

  - 原子指令与锁的实现见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》。
  - 缓存一致性见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》。
  - 多核并行的整体介绍见《[多核与多路](/0363_Hardware_CPU_MultiCore)》，并行编程的同步部分见 [opt 的
    RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap) 的"同步与并发"。

## Reference

  - [Memory ordering -
    Wikipedia](https://en.wikipedia.org/wiki/Memory_ordering)
  - [std::memory\_order -
    cppreference](https://en.cppreference.com/w/cpp/atomic/memory_order)
  - [A Primer on Memory Consistency and Cache Coherence (Sorin, Hill,
    Wood)](https://link.springer.com/book/10.1007/978-3-031-01764-3)
  - [Preshing on Programming: Memory
    Ordering](https://preshing.com/20120710/memory-barriers-are-like-source-control-operations/)
  - [Arm Memory Model - Arm
    Developer](https://developer.arm.com/documentation/102336/latest/)
