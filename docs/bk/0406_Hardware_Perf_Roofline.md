-----

| Title     | Hardware Perf Roofline                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:16:25Z`                               |
| Updated @ | `2026-11-29T12:16:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/406) |

-----

# Roofline 模型

**Roofline
模型**是一个直观的性能分析模型：用**一张图**同时展示硬件的两个上限——**峰值算力**和**内存带宽**，再把程序画上去，一眼就能看出它**受算力限制还是受带宽限制**，以及**离硬件上限还有多远**。它是判断"该往哪个方向优化"的首选工具，在
CPU、GPU 的性能分析中都广泛使用。整体流程见《[性能分析与基准](/0405_Hardware_Perf)》。

## 核心思想

一个程序的性能由两件事决定：**算得多快**和**搬得多快**。对每个程序，定义**算术强度（Arithmetic Intensity）**：

$$ I = \\frac{\\text{FLOPs}}{\\text{Bytes}} $$

其中：

  - $I$：算术强度，单位 FLOP/Byte，表示**每从内存搬运 1 字节，要做多少次浮点运算**
  - $\\text{FLOPs}$：程序执行的浮点运算总数
  - $\\text{Bytes}$：程序与主存之间传输的总字节数（读 + 写）

程序能达到的性能上限为：

$$ P ;\\le; \\min\\bigl(P\_{\\text{peak}},; I \\times BW\\bigr) $$

其中：

  - $P$：程序可达到的性能，单位 FLOPS
  - $P\_{\\text{peak}}$：硬件的峰值算力，见《[执行端口](/0362_Hardware_CPU_Ports)》《[AVX2
    与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》
  - $BW$：内存带宽，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》《[STREAM
    带宽测试](/0407_Hardware_Perf_STREAM)》
  - $I \\times BW$：**带宽决定的性能上限**——即使算力无限，每秒也只能搬 $BW$ 字节，对应最多 $I \\times
    BW$ 次运算

## 图的画法

``` mermaid
flowchart LR
    subgraph ROOF["Roofline 图（双对数坐标）"]
        direction LR
        A["左侧斜线<br/>P = I × BW<br/>带宽屋顶"] --> R["拐点 I* = P_peak / BW<br/>Ridge Point"] --> B["右侧水平线<br/>P = P_peak<br/>算力屋顶"]
    end
```

图中（**文字描述的 Roofline 形状**）：

  - 横轴是算术强度 $I$（FLOP/Byte），纵轴是性能 $P$（FLOPS），**两个坐标轴都是对数刻度**。
  - **左侧斜线**：$P = I \\times BW$，在对数坐标下是一条斜率为 1 的直线，称为**带宽屋顶**。
  - **右侧水平线**：$P = P\_{\\text{peak}}$，称为**算力屋顶**。
  - 两条线的交点称为**拐点（Ridge Point）**，横坐标为：

$$ I^{\*} = \\frac{P\_{\\text{peak}}}{BW} $$

其中 $I^{*}$ 是**机器平衡点**：算术强度低于 $I^{*}$ 的程序受带宽限制（在斜线上），高于 $I^{\*}$
的受算力限制（在水平线上）。

| 位置    | 算术强度          | 瓶颈         | 优化方向                                           |
| ----- | ------------- | ---------- | ---------------------------------------------- |
| 拐点左侧  | $I \< I^{\*}$ | **内存带宽受限** | 减少数据搬运、提高缓存复用、使用低精度、算子融合                       |
| 拐点右侧  | $I \> I^{\*}$ | **计算受限**   | 向量化、使用 FMA / 矩阵单元（AMX、Tensor Core）、提高 IPC、多核并行 |
| 贴近屋顶  | \-            | 已接近硬件极限    | 收益有限，除非换算法                                     |
| 远低于屋顶 | \-            | 有优化空间      | 找出原因：访存模式、依赖、分歧等                               |

表中四列：「位置」是在图上的位置，「算术强度」是条件，「瓶颈」是类型，「优化方向」是做法。

## 例子：计算拐点

某 CPU：峰值 1 TFLOPS（FP32），内存带宽 100 GB/s：

$$ I^{\*} = \\frac{10^{12}\\ \\text{FLOP/s}}{10^{11}\\ \\text{B/s}} =
10\\ \\text{FLOP/Byte} $$

**算术强度低于 10 的程序都受带宽限制**，哪怕把计算优化到极致也不会更快。典型值：

| 内核                                | 公式                           | 算术强度 $I$ | 在该 CPU 上的上限                                       |
| --------------------------------- | ---------------------------- | -------- | ------------------------------------------------- |
| 向量加 $c\_i = a\_i + b\_i$（FP32）    | 1 FLOP / 12 B（读 2 写 1，各 4 B） | 0.083    | $0.083 \\times 100,\\text{G} \\approx 8.3$ GFLOPS |
| SAXPY $y\_i = a x\_i + y\_i$      | 2 FLOP / 12 B                | 0.167    | 约 16.7 GFLOPS                                     |
| 稀疏矩阵向量乘（SpMV）                     | 约 2 FLOP / 12 B              | 约 0.17   | 约 17 GFLOPS                                       |
| 3D 模板计算（iso3dfd 类）                | 取决于阶数与缓存分块，约 1\~5            | 1\~5     | 约 100\~500 GFLOPS，见 [iso3dfd](/0209_X_iso3dfd)    |
| 大矩阵乘 GEMM（$N\\times N$，FP32，理想分块） | $2N^3$ FLOP / $12N^2$ B      | $N/6$    | $N \\ge 60$ 时超过 10，进入**计算受限**                     |

表中各列：「内核」是计算类型，「公式」是 FLOP 与字节的估算，「算术强度」是其比值，「在该 CPU 上的上限」是 $I \\times
BW$ 的估计。可以看到：**逐元素运算、稀疏计算几乎都是带宽受限；矩阵乘随矩阵增大变成计算受限**，这是 GEMM 容易跑到峰值，而
SAXPY 永远跑不到峰值的原因。

## 更精细的屋顶（Ceilings）

真实的机器有**多层屋顶**：

| 屋顶类型    | 含义                                                                                                                           |
| ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 多条带宽屋顶  | L1、L2、L3、DRAM 各自的带宽，数据在缓存里时屋顶更高，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》                                       |
| 多条算力屋顶  | 标量 → SIMD → FMA 逐级提高；AVX-512、AMX 更高；没有向量化或未用 FMA 时只能达到较低的屋顶                                                                  |
| 多核 / 单核 | 单线程只能达到单核的屋顶，要用多线程才能抵达整机屋顶                                                                                                   |
| 不同精度    | FP64、FP32、FP16、INT8 各有自己的算力屋顶，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》《[INT8 与量化](/0353_Hardware_Precision_INT8)》 |

表中两列：「屋顶类型」是分类，「含义」是解释。**程序点落在哪两条屋顶之间，就能直接看出缺少哪项优化**：例如点低于 SIMD
屋顶、高于标量屋顶，说明已经有向量化但没用 FMA；点低于 DRAM 带宽屋顶，说明访存模式不好。

## 如何得到一个程序的坐标

要在图上画出程序，需要两个数：**算术强度 $I$** 和**实测性能 $P$**。

| 量         | 获取方法                                                                 |
| --------- | -------------------------------------------------------------------- |
| FLOPs     | 用性能计数器统计浮点指令数（需要按向量宽度折算），或按算法理论计算                                    |
| Bytes     | 用内存控制器的计数器统计 DRAM 读写字节数（如 Intel PCM、`perf` 的 uncore 事件），或按算法理论估算     |
| 时间        | 直接计时                                                                 |
| $I$ 与 $P$ | $I = \\text{FLOPs} / \\text{Bytes}$，$P = \\text{FLOPs} / \\text{时间}$ |

表中两列：「量」是需要的数据，「获取方法」是手段。**计数器统计 FLOPs 很容易有偏差（向量指令的折算、FMA 算 2
次），建议用工具自动完成**。

## 工具

| 工具                              | 说明                                                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **Intel Advisor（Roofline 分析）**  | 自动测量机器的屋顶，再为每个循环/函数画出点，给出优化建议，是 CPU / GPU（Intel）上最方便的工具，见 [Intel Advisor](https://junxnone.github.io/opt/#/0008_Tools_Advisor) |
| NVIDIA Nsight Compute           | 对 GPU 内核给出 Roofline 图，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》中的监控工具对比                                                   |
| Empirical Roofline Toolkit（ERT） | 用微基准实测机器的屋顶                                                                                                                    |
| 手工绘制                            | 用 STREAM 测带宽、GEMM 测算力，用 Python / Excel 画图                                                                                      |

表中两列：「工具」是名称，「说明」是特点。

### 手工画一个 Roofline

``` python
import numpy as np
import matplotlib.pyplot as plt

peak = 1000.0      # GFLOPS，用 GEMM 实测或理论计算
bw   = 100.0       # GB/s，用 STREAM 实测

I = np.logspace(-2, 3, 200)                     # 算术强度：0.01 ~ 1000 FLOP/Byte
P = np.minimum(peak, I * bw)                    # Roofline

plt.loglog(I, P, label="Roofline")
plt.scatter([0.167, 40], [14, 600], c="r")     # 两个示例点：SAXPY 和 GEMM（演示数值）
plt.xlabel("Arithmetic Intensity (FLOP/Byte)")
plt.ylabel("Performance (GFLOPS)")
plt.legend(); plt.grid(True, which="both"); plt.show()
```

## 局限性

| 局限       | 说明                                                                                                  |
| -------- | --------------------------------------------------------------------------------------------------- |
| 忽略延迟     | Roofline 只考虑吞吐，**延迟受限**（指针追逐、依赖链）的程序会远低于屋顶，却不是带宽或算力问题，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》 |
| 不考虑通信与同步 | 多线程、多卡的同步开销不在模型内                                                                                    |
| 算术强度依赖缓存 | 同一个程序，缓存分块后访问 DRAM 的字节数下降，算术强度提高                                                                    |
| 只描述上限    | 告诉你"最多能多快"，不告诉你具体为什么慢；需要配合 TMA 等工具，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》                         |
| 非浮点程序    | 整数、字符串、图计算要把"运算"替换为合适的操作单位（如 GOPS、GTEPS）                                                            |

表中两列：「局限」是不足，「说明」是原因。

## 在 AI 场景的应用

大模型推理的解码阶段，每生成一个 token 要读取全部权重，$I \\approx 1$ FLOP/Byte（FP16 下每参数 2 字节、2
次运算），远低于加速器的拐点（H100 约几百
FLOP/Byte），因此是**严重的带宽受限**，这就是《[HBM](/0376_Hardware_Memory_HBM)》与量化能显著加速推理的原因。**批大小增大（batch）会提高算术强度**，使其逐渐进入计算受限区域。

## Reference

  - [Roofline model -
    Wikipedia](https://en.wikipedia.org/wiki/Roofline_model)
  - [Roofline: An Insightful Visual Performance Model for Multicore
    Architectures (Williams, Waterman,
    Patterson, 2009)](https://dl.acm.org/doi/10.1145/1498765.1498785)
  - [Intel Advisor Roofline -
    Intel](https://www.intel.com/content/www/us/en/docs/advisor/user-guide/current/analyze-cpu-roofline.html)
  - [Empirical Roofline Toolkit - Berkeley
    Lab](https://bitbucket.org/berkeleylab/cs-roofline-toolkit/)
