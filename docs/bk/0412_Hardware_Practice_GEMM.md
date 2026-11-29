-----

| Title     | Hardware Practice GEMM                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:43Z`                               |
| Updated @ | `2026-11-29T13:20:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/412) |

-----

# GEMM 优化演进

**矩阵乘法（GEMM，General Matrix Multiply）$C \\leftarrow C + A \\times B$**
是深度学习和科学计算里最重要的计算内核，也是**展示硬件优化的最佳案例**：同一个三重循环，从朴素实现到接近硬件峰值，可以相差**上百倍**，而每一步提速都对应前面章节的一个硬件知识点。本文用
FP32 的 $N \\times N$
方阵乘法，一步步走完这条路。工具库版本见《[oneMKL](/0403_X_BLAS_oneMKL)》《[BLAS](/0179_X_BLAS)》。

## 目标：先算出上限

GEMM 的运算量是 $2N^3$ 次浮点运算，数据量是三个 $N \\times N$ 矩阵：

$$ \\text{FLOPs} = 2N^{3}, \\qquad \\text{理论最小访存} = 3N^{2} \\times 4\\
\\text{B},\\qquad I = \\frac{2N^3}{12N^2} = \\frac{N}{6}\\
\\text{FLOP/Byte} $$

其中：

  - $N$：方阵边长（本文取 $N = 1024$）
  - $\\text{FLOPs}$：浮点运算次数，每个输出元素 $N$ 次乘加，共 $N^2$ 个输出
  - 理论最小访存：A、B、C 各读（C 还要写）一次，FP32 每元素 4 字节
  - $I$：理想情况下的算术强度，$N=1024$ 时约 170 FLOP/Byte，**远高于任何 CPU 的平衡点**，所以
    **GEMM 在最优实现下是计算受限的**，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》

因此优化的目标是**逼近硬件的峰值算力**：

$$ \\text{Peak} = f \\times N\_{\\text{FMA}} \\times L \\times 2 \\times
N\_{\\text{core}} $$

其中 $f$ 是频率，$N\_{\\text{FMA}}$ 是每周期 FMA 指令数，$L$
是向量元素数，$N\_{\\text{core}}$
是核心数，详见《[执行端口](/0362_Hardware_CPU_Ports)》《[AVX2
与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》。例如 3.5 GHz、2 个 FMA 端口、AVX2（8
个 FP32）、单核：$3.5 \\times 2 \\times 8 \\times 2 = 112$
GFLOPS。后面的每一步，都在问"离这个数还有多远，为什么"。

## 优化路线总览

``` mermaid
flowchart LR
    V0["v0 朴素 ijk<br/>约 1~2 GFLOPS"] --> V1["v1 循环交换 ikj<br/>访问连续"]
    V1 --> V2["v2 分块 Tiling<br/>数据留在缓存"]
    V2 --> V3["v3 SIMD + FMA<br/>向量化"]
    V3 --> V4["v4 寄存器分块 + 数据打包<br/>微内核"]
    V4 --> V5["v5 多线程<br/>多核并行"]
    V5 --> V6["对比 oneMKL<br/>接近峰值"]
```

图中：

  - 每一步对应一类硬件知识：**v1 缓存行与局部性、v2 缓存层次、v3 SIMD、v4 寄存器与端口、v5 多核**。
  - 数值（GFLOPS）是**典型数量级**，实际随机器而异；重点是**每一步为什么变快**，以及如何用测量验证。
  - 最后与 oneMKL 对比，看自己的实现达到峰值的百分之几。

## v0：朴素实现

``` c
// C[i][j] += A[i][k] * B[k][j]，行主序
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        for (int k = 0; k < N; k++)
            C[i*N + j] += A[i*N + k] * B[k*N + j];
```

  - 最内层循环 `k` 访问 `B[k*N + j]`：**每次跳 $N$ 个元素（步长 4096
    字节）**，几乎每次访问都落在新的缓存行，见《[Cache
    Line](/0369_Hardware_CPU_Cache_Line)》。
  - 4096 字节步长恰好是 2
    的幂次，还会让多行映射到同一缓存组，造成冲突缺失，见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》。
  - 用 `perf stat` 会看到**极低的 IPC 和大量 L1/L2 缺失**，见《[perf
    使用实战](/0410_Hardware_PMUs_Perf)》。典型性能约 **1\~2 GFLOPS**（峰值的
    1%\~2%）。

## v1：循环交换，让访问连续

把循环顺序改为 `i, k, j`：

``` c
for (int i = 0; i < N; i++)
    for (int k = 0; k < N; k++) {
        float a = A[i*N + k];                     // 在内层循环中保持不变
        for (int j = 0; j < N; j++)
            C[i*N + j] += a * B[k*N + j];         // C 和 B 都按行连续访问
    }
```

  - 内层循环对 `B` 和 `C` 都是**步长 1 的连续访问**，一个缓存行的 16 个 float
    全部被利用，硬件预取器也能发挥作用。
  - 编译器看到内层循环无依赖，**可以自动向量化**（`-O3
    -march=native`），见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》。
  - 典型提升到 **5\~15 GFLOPS**。但 $N$ 很大时，`B` 的整个一行被反复遍历，数据超出 L2 后又会缺失。

## v2：分块（Tiling），让数据留在缓存里

把矩阵切成小块，每次只处理一个能放进缓存的小块：

``` c
#define BS 64
for (int ii = 0; ii < N; ii += BS)
 for (int kk = 0; kk < N; kk += BS)
  for (int jj = 0; jj < N; jj += BS)
   for (int i = ii; i < ii + BS; i++)
    for (int k = kk; k < kk + BS; k++) {
        float a = A[i*N + k];
        for (int j = jj; j < jj + BS; j++)
            C[i*N + j] += a * B[k*N + j];
    }
```

块大小要使**三个块同时放进缓存**：

$$ 3 \\times BS^{2} \\times 4\\ \\text{B} ;\\le; C\_{\\text{cache}} $$

其中 $BS$ 是块的边长，$C\_{\\text{cache}}$ 是目标缓存容量（如 L1 的 32~~48 KB 或 L2 的 1~~2
MB）。取 $BS = 64$ 时三块共 $3 \\times 64^2 \\times 4 = 48$ KB，适合 L2。

分块把算术强度从"每个元素读一次"提高到：

$$ I\_{\\text{block}} = \\frac{2,BS^{3}}{3,BS^{2} \\times 4\\ \\text{B}}
= \\frac{BS}{6}\\ \\text{FLOP/Byte} $$

其中符号含义同上。$BS = 64$ 时约 10.7 FLOP/Byte，**每块数据被复用 $BS$
次**，对内存带宽的压力大幅降低，见《[L1 L2 L3
缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。典型提升到 **15\~30
GFLOPS**。

## v3：显式 SIMD 与 FMA

用 AVX2 + FMA 手写内层循环：

``` c
#include <immintrin.h>
// 对 B、C 的一行做 c[j] += a * b[j]，一次处理 8 个 float
__m256 va = _mm256_set1_ps(a);
for (int j = 0; j < BS; j += 8) {
    __m256 vb = _mm256_loadu_ps(&B[k*N + jj + j]);
    __m256 vc = _mm256_loadu_ps(&C[i*N + jj + j]);
    vc = _mm256_fmadd_ps(va, vb, vc);                // 一条 FMA 完成 8 个乘加
    _mm256_storeu_ps(&C[i*N + jj + j], vc);
}
```

  - 每条 FMA 做 8 个乘加。但这里**每次迭代都要 load `C`、store `C`**：每 1 次 FMA 对应 2 次
    load 和 1 次 store，**load/store
    端口成为瓶颈**，见《[执行端口](/0362_Hardware_CPU_Ports)》，离
    FMA 峰值仍有距离。
  - 典型提升到 **30\~50 GFLOPS**（单核）。

## v4：寄存器分块与数据打包（微内核）

高性能 GEMM 的核心是**微内核（micro-kernel）**：让一小块 $C$（如 $6 \\times 16$）**常驻寄存器**，沿
$K$ 方向累加，期间**不读写 $C$**：

``` mermaid
flowchart TB
    subgraph REG["寄存器中的 C 小块：6 行 × 2 个向量（共 12 个 YMM 累加器）"]
        c0["C 行 0：ymm0 ymm1"]
        c1["C 行 1：ymm2 ymm3"]
        c5["…… C 行 5：ymm10 ymm11"]
    end
    BK["B 的一行：2 个 YMM（16 个 float）<br/>每步加载一次"] --> REG
    AK["A 的 6 个标量<br/>每个广播到一个 YMM"] --> REG
```

图中：

  - **12 个 YMM 寄存器**存放 $6 \\times 16$ 的 $C$ 累加器，另用 2 个装载 $B$ 的一行、1
    个装载广播的 $A$ 元素，共 15 个，几乎用满 16 个 YMM（AVX-512 有 32
    个，可以做更大的块）。
  - 每一步 $k$：加载 **B 的一行（2 个向量）** 一次，对 A 的 6 个元素各广播并做 **2 个 FMA**，共 12 个
    FMA，**只需 2 次向量 load + 6 次标量广播 load**，访存远少于 FMA 次数。
  - 12 个互相独立的累加器，满足"延迟 × 吞吐 ≤ 并行度"的条件（延迟 4 周期 × 每周期 2 条 = 8，而这里有 12
    个），能**让 FMA
    单元持续满载**，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

<!-- end list -->

``` c
// 微内核示意：6x16，K 次迭代，C 整块在寄存器中累加
static void micro_6x16(int K, const float* Ap, const float* Bp, float* C, int ldc) {
    __m256 c00 = _mm256_setzero_ps(), c01 = _mm256_setzero_ps(), /* ...共 12 个累加器... */ c51;
    for (int k = 0; k < K; k++) {
        __m256 b0 = _mm256_loadu_ps(Bp + 16*k);
        __m256 b1 = _mm256_loadu_ps(Bp + 16*k + 8);
        __m256 a0 = _mm256_broadcast_ss(Ap + 6*k + 0);
        c00 = _mm256_fmadd_ps(a0, b0, c00);  c01 = _mm256_fmadd_ps(a0, b1, c01);
        /* ...对 a1..a5 重复...  */
    }
    /* 循环结束后再把 12 个累加器加到 C 上 */
}
```

为了让微内核**连续读取**，还要对 $A$、$B$ 做**打包（packing）**：把当前处理的块复制到一块连续、对齐的缓冲区里：

| 步骤                              | 做法                                          | 目的                                                                   |
| ------------------------------- | ------------------------------------------- | -------------------------------------------------------------------- |
| 打包 $B$ 的 $K\_c \\times N\_c$ 面板 | 按微内核的 $N\_R=16$ 列一条条重排成连续                   | 微内核每步读 B 的一行都连续，驻留在 L3/L2                                            |
| 打包 $A$ 的 $M\_c \\times K\_c$ 块  | 按 $M\_R=6$ 行一条条重排                           | A 的块驻留在 L2，微内核的 A 访问连续                                               |
| 多级分块                            | $K\_c$、$M\_c$、$N\_c$ 分别按 L1 / L2 / L3 的容量选择 | 每一级缓存存放对应层级的块，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| 对齐与大页                           | 缓冲区按 64 字节对齐，必要时使用大页                        | 减少 TLB 缺失，见《[大页](/0375_Hardware_Memory_HugePage)》                    |

表中三列：「步骤」是做法，「做法」是细节，「目的」是收益。这就是 **GotoBLAS / BLIS**
的经典五层循环结构，oneMKL、OpenBLAS 的 GEMM 都是同一思路。典型性能达到
**单核峰值的 80%\~95%**，即约 **90\~105 GFLOPS**（本例峰值 112 GFLOPS）。

## v5：多线程

多核并行主要有两个注意点：

``` c
// 在最外层的 ic 循环（划分 A 的行块）上并行
#pragma omp parallel for schedule(static)
for (int ic = 0; ic < M; ic += MC) {
    /* 每个线程独立打包自己的 A 块，共享已打包的 B 面板；写不同的 C 行块，没有写冲突 */
}
```

| 事项         | 做法                                                                                       |
| ---------- | ---------------------------------------------------------------------------------------- |
| 划分方式       | 沿 $M$（行）方向划分最干净：不同线程写 C 的不同行，**没有伪共享和同步**，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》 |
| 共享 vs 私有缓存 | 每个线程的 A 块放私有 L2；已打包的 B 面板被所有线程共享，放 L3                                                    |
| 线程绑定       | 绑核，避免迁移；超线程不一定有收益，见《[超线程](/0295_Hardware_CPU_HT)》《[多核与多路](/0363_Hardware_CPU_MultiCore)》 |
| NUMA       | 数据按 first-touch 放在使用它的节点，见《[NUMA](/0158_Hardware_NUMA)》                                  |
| 频率         | 全核 AVX 满载时频率可能下降，**峰值要按实际全核向量频率计算**，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》          |

表中两列：「事项」是考虑点，「做法」是处理。**多核后可扩展性受内存带宽限制**：GEMM
计算受限，通常能随核心数接近线性扩展，直到功耗墙或带宽限制。

## 结果汇总

| 版本     | 关键改动       | 主要利用的硬件知识                  | 典型 GFLOPS（单核，量级） | 占峰值       |
| ------ | ---------- | -------------------------- | ---------------- | --------- |
| v0     | 朴素 ijk     | \-                         | 1\~2             | 1%\~2%    |
| v1     | 循环交换       | 缓存行、预取、自动向量化               | 5\~15            | 5%\~13%   |
| v2     | 分块         | 缓存层次、复用                    | 15\~30           | 13%\~27%  |
| v3     | AVX2 + FMA | SIMD、FMA                   | 30\~50           | 27%\~45%  |
| v4     | 微内核 + 打包   | 寄存器、端口、延迟吞吐、预取             | 90\~105          | 80%\~95%  |
| v5     | 多线程        | 多核、NUMA                    | 近似线性增长           | 取决于核数与频率  |
| oneMKL | 厂商库        | 以上全部 + 架构特化（AVX-512 / AMX） | 峰值附近             | 85%\~95%+ |

表中各列：「版本」是步骤，「关键改动」是做了什么，「主要利用的硬件知识」对应前面章节，「典型 GFLOPS」是**数量级示意**（以峰值 112
GFLOPS 的机器为例，实际随机器和编译器而异），「占峰值」是比例。

## 动手测量

``` bash
# 编译
gcc -O3 -march=native -ffast-math -fopenmp gemm.c -o gemm

# 固定频率与绑核，减少噪声
sudo cpupower frequency-set -g performance
OMP_NUM_THREADS=1 OMP_PROC_BIND=true ./gemm

# 看 IPC、缓存缺失、向量指令占比
perf stat -e cycles,instructions,L1-dcache-load-misses,LLC-load-misses ./gemm

# 看 MKL 的实际 GFLOPS：MKL_VERBOSE=1 会打印每次调用耗时，再用 2N^3 / t 计算
MKL_VERBOSE=1 ./gemm_mkl
```

每一版都要：

1.  **先验证正确性**：与朴素版结果比较（注意浮点误差，容差而非相等，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》）；
2.  **再测性能**：多次取最优，报告 GFLOPS 与占峰值比例；
3.  **用工具找下一个瓶颈**：`perf`、TMA、Roofline，见《[性能分析与基准](/0405_Hardware_Perf)》。

## 拓展方向

| 方向            | 说明                                                                                                                   |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| AVX-512 / AMX | 更宽的向量和矩阵单元，微内核更大（如 $14 \\times 32$），见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[AMX](/0384_Hardware_SIMD_AMX)》     |
| 低精度           | FP16 / BF16 / INT8，借助 VNNI / AMX 提高吞吐，见《[VNNI](/0385_Hardware_SIMD_VNNI)》《[INT8 与量化](/0353_Hardware_Precision_INT8)》 |
| GPU 版本        | 线程块分块 + 共享内存 + Tensor Core，见《[GPU 优化实战](/0413_Hardware_GPU_Optimize)》                                                |
| 批量 / 小矩阵      | `gemm_batch`、紧凑格式                                                                                                    |
| 稀疏矩阵          | 算术强度低，受带宽限制，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》                                                           |

表中两列：「方向」是延伸，「说明」是要点。其他循环优化技术（循环展开、融合、交换）见 [opt 的
RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap) 第 5
章"循环与向量化"，其中的 `GEMM 分块优化` 案例对应本文。

## Reference

  - [Anatomy of High-Performance Matrix Multiplication (Goto & van de
    Geijn, 2008)](https://www.cs.utexas.edu/~flame/pubs/GotoTOMS_revision.pdf)
  - [BLIS: A Framework for Rapidly Instantiating BLAS
    Functionality](https://github.com/flame/blis)
  - [How to Optimize GEMM (UT Austin FLAME /
    ulaff.net)](https://github.com/flame/how-to-optimize-gemm)
  - [Matrix multiplication algorithm -
    Wikipedia](https://en.wikipedia.org/wiki/Matrix_multiplication_algorithm)
  - [Fast Multidimensional Matrix Multiplication on CPU from Scratch
    (Simon Boehm)](https://siboehm.com/articles/22/Fast-MMM-on-CPU)
