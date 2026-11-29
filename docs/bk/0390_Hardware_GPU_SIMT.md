-----

| Title     | Hardware GPU SIMT                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:13Z`                               |
| Updated @ | `2026-11-29T12:03:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/390) |

-----

# SIMT 执行模型

**SIMT（Single Instruction, Multiple Threads，单指令多线程）** 是 GPU
的核心执行模型。对程序员来说，它像是在写**很多独立的线程**，每个线程运行同一段代码但处理不同数据；对硬件来说，这些线程被分成固定大小的**组**，一组线程在同一时刻执行**同一条指令**。SIMT
兼具 SIMD 的高效率和线程编程的灵活性。CPU 上的 SIMD 见《[SIMD 概览](/0007_Hardware_SIMD)》，GPU
与 CPU 的整体区别见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》。

## SIMT 与 SIMD 的区别

| 对比项  | SIMD（CPU 向量指令）            | SIMT（GPU）                              |
| ---- | ------------------------- | -------------------------------------- |
| 编程视角 | 程序员显式使用向量寄存器和向量指令         | 程序员写**标量代码**，描述单个线程做什么                 |
| 并行单位 | 一个向量寄存器里的若干**元素（lane）**   | 一组**线程**（warp / wavefront / sub-group） |
| 分支处理 | 要手工用掩码处理，各 lane 路径需统一     | 每个线程可以有自己的分支，硬件自动处理**分歧**              |
| 寄存器  | 每个向量寄存器固定宽度，由程序员管理        | 每个线程有自己的寄存器，数量灵活分配                     |
| 访存   | 连续加载/存储，gather/scatter 较慢 | 每个线程独立访存，**连续则合并**为一次大事务               |

表中三列：「对比项」是维度，后两列是 SIMD 与 SIMT 的特点。**SIMT 在硬件上仍然是 SIMD 执行**，只是把"向量
lane"包装成了"线程"，让编程更自然。

## 线程组：Warp、Wavefront、Sub-group

GPU 把线程分成固定大小的组，**一组线程锁步执行同一条指令**：

| 厂商               | 名称                | 组大小                    |
| ---------------- | ----------------- | ---------------------- |
| NVIDIA           | **Warp**          | 32 个线程                 |
| AMD              | **Wavefront**     | 64（GCN）或 32 / 64（RDNA） |
| Intel            | **Sub-group**     | 8 / 16 / 32（编译器选择）     |
| Apple / Arm Mali | SIMD-group / Warp | 32 或其他                 |

表中三列：「厂商」「名称」「组大小」。以下以 NVIDIA 的 Warp（32 线程）为例说明。

``` mermaid
flowchart TB
    BLK["线程块 Block（如 128 个线程）"] --> W0["Warp 0<br/>线程 0~31"]
    BLK --> W1["Warp 1<br/>线程 32~63"]
    BLK --> W2["Warp 2<br/>线程 64~95"]
    BLK --> W3["Warp 3<br/>线程 96~127"]
    W0 --> SCH["Warp 调度器<br/>每周期选一个就绪的 Warp 发射指令"]
    W1 --> SCH
    W2 --> SCH
    W3 --> SCH
    SCH --> SM["执行单元 CUDA Core / Tensor Core / 访存单元"]
```

图中：

  - 一个**线程块**被硬件切成若干 **Warp**，每个 Warp 32 个线程，编号连续。
  - 同一个 Warp 的 32 个线程**共享同一个程序计数器**（在较新架构上每个线程有独立 PC，但仍倾向合并执行）。
  - **Warp 调度器**在每个周期从就绪的 Warp 中选一个，发射一条指令到执行单元。
  - 一个 SM（流多处理器）通常有多个调度器，可以同时调度多个 Warp，见《[CUDA
    编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》。

## 线程分歧（Divergence）

同一个 Warp 内的线程遇到分支时，如果有的走 `if`、有的走
`else`，**硬件必须把两条路径依次执行**，每次只让对应的线程"活跃"，其他线程被掩码屏蔽：

``` c
if (threadIdx.x % 2 == 0)      // 偶数线程走这里
    a = f(x);
else                            // 奇数线程走这里
    a = g(x);
```

``` mermaid
sequenceDiagram
    participant W as Warp（32 线程）
    Note over W: 线程 0~31 同时进入
    W->>W: 执行 if 分支（奇数线程被屏蔽，只有 16 个线程在工作）
    W->>W: 执行 else 分支（偶数线程被屏蔽，另外 16 个线程在工作）
    Note over W: 重新汇合，32 个线程再次一起执行
```

图中：

  - 偶数线程走 `if`，此时奇数线程**空闲等待**；然后奇数线程走 `else`，偶数线程空闲。
  - 两个分支**串行**执行，所以整个 Warp 的耗时 ≈ 两条路径之和，**利用率降到约 50%**。
  - 最后在分支汇合点重新汇合，继续同步执行。

分歧的代价可以估算：

$$ T\_{\\text{warp}} \\approx \\sum\_{p \\in \\text{paths}} T\_p,
\\qquad \\text{利用率} = \\frac{\\text{活跃线程数}}{32} $$

其中：

  - $T\_{\\text{warp}}$：整个 Warp 执行该分支结构所需的时间
  - $p$：Warp 中至少有一个线程走到的分支路径
  - $T\_p$：路径 $p$ 的执行时间
  - 活跃线程数：当前指令中没有被屏蔽的线程数量

**最坏情况下 32 个线程各走不同路径，速度退化为串行的 32 倍慢**。因此编写 GPU 代码要尽量**让同一个 Warp
内的线程走相同的分支**。

### 减少分歧的做法

| 做法            | 说明                                     |
| ------------- | -------------------------------------- |
| 按数据分组         | 让条件相近的数据落在同一个 Warp，如先排序或分桶             |
| 用算术代替分支       | `x = cond ? a : b` 可以编译成选择指令，没有真正的分支   |
| 以 Warp 为粒度分支  | 条件依赖 `threadIdx.x / 32`，使整个 Warp 走同一条路 |
| 避免线程间提前退出的不均衡 | 循环次数不一致，会让快的线程空等                       |

表中两列：「做法」是手段，「说明」是原理。这与 CPU 上分支预测失败的代价不同：CPU 是预测错了冲刷流水线，GPU 是两条路径都要走。

## 延迟隐藏：靠线程切换而不是缓存

GPU 的缓存很小，访存延迟却很高（几百个周期）。它用**大量并发 Warp** 来"填满"等待时间：

``` mermaid
sequenceDiagram
    participant S as 调度器
    participant A as Warp A
    participant B as Warp B
    participant C as Warp C
    S->>A: 发射指令（计算）
    A->>A: 发起访存，开始等待数百周期
    S->>B: 切换到 Warp B，发射指令
    B->>B: 发起访存，开始等待
    S->>C: 切换到 Warp C，发射指令
    A-->>S: 数据返回，A 重新就绪
    S->>A: 继续执行 Warp A
```

图中：

  - Warp A 发起访存后进入等待，调度器**零开销**地切换到另一个就绪的 Warp B、C，持续有指令在执行。
  - 当 A 的数据回来，A 重新变成就绪状态，继续执行。
  - 只要**同时驻留的 Warp 够多**，访存延迟就被完全隐藏，执行单元始终忙碌。这与 CPU 靠乱序执行和大缓存隐藏延迟的方式根本不同。

### 占用率（Occupancy）

SM 上同时驻留的 Warp 数量与硬件上限的比值称为**占用率**：

$$ \\text{Occupancy} = \\frac{\\text{活跃 Warp 数}}{\\text{SM 支持的最大 Warp
数}} $$

其中：

  - 活跃 Warp 数：SM 上实际驻留、可被调度的 Warp 数量
  - 最大 Warp 数：该架构每个 SM 同时驻留的 Warp 上限（取决于具体型号）

占用率受**每线程寄存器数、每块共享内存用量、每块线程数**等限制。**占用率不是越高越好**，但太低会无法隐藏延迟。注意同样的原理也可以与
CPU 的《[超线程](/0295_Hardware_CPU_HT)》类比：用多线程填补空闲槽位，只是 GPU 的规模大得多。

## 访存合并（Coalescing）

Warp 内 32
个线程同时访存，如果地址**连续**，硬件会把它们**合并成少数几次大事务**；如果地址分散，则要发起多次事务，带宽利用率大幅下降：

| 访问模式  | 示例                    | 事务数（32 个 4 字节访问） |
| ----- | --------------------- | ---------------- |
| 连续对齐  | `a[threadIdx.x]`      | 约 1 次（128 字节）    |
| 步长为 2 | `a[2 * threadIdx.x]`  | 约 2 次，带宽利用率 50%  |
| 步长很大  | `a[32 * threadIdx.x]` | 最坏 32 次，利用率约 3%  |
| 随机    | `a[idx[threadIdx.x]]` | 取决于分布，通常很差       |

表中四列：「访问模式」是类型，「示例」是代码，「事务数」是估计的内存事务数量。这与 CPU 上连续访问利用缓存行的原理一致，见《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》，显存细节见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 小结：对编程的指导

| 原则                           | 原因                |
| ---------------------------- | ----------------- |
| 线程块大小取 Warp 大小的倍数（如 128、256） | 避免不满的 Warp 浪费线程槽位 |
| 让一个 Warp 内的线程走相同的分支          | 避免分歧导致串行          |
| 让相邻线程访问相邻的地址                 | 合并访存              |
| 提供足够多的线程                     | 隐藏延迟，让所有 SM 吃饱    |
| 控制每线程的寄存器和共享内存用量             | 保持足够的占用率          |

表中两列：「原则」是做法，「原因」是理由。

## 相关文章

  - 编程接口见《[CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》，以及
    [NDRange](https://junxnone.github.io/opt/#/0018_PARA_NDRange)、[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)。
  - NVIDIA 架构术语见《[NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)》，Intel
    的对应概念见《[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)》。

## Reference

  - [Single instruction, multiple threads -
    Wikipedia](https://en.wikipedia.org/wiki/Single_instruction,_multiple_threads)
  - [CUDA C++ Programming Guide: SIMT
    Architecture](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#simt-architecture)
  - [NVIDIA Volta Architecture Whitepaper (independent thread
    scheduling)](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
  - [GPU architecture - Wikipedia
    相关条目](https://en.wikipedia.org/wiki/Graphics_processing_unit)
