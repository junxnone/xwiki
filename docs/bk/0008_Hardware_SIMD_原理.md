-----

| Title     | Hardware SIMD 原理                                   |
| --------- | -------------------------------------------------- |
| Created @ | `2021-08-02T02:42:03Z`                             |
| Updated @ | `2026-11-29T15:41:01Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/8) |

-----

# SIMD 原理

  - SIMD - `Single Instruction Multiple Data` - 单**指令流**多**数据流**
  - ALU - `arithmetic and logic unit` - 算术逻辑单元

**SIMD 用一条指令同时对多个数据执行相同的操作**。普通（标量）指令一次只处理一个数；SIMD
把多个数据**打包**到一个宽寄存器中，让硬件的多个运算通道（Lane）同时计算，从而在几乎不增加指令数的情况下**成倍提升吞吐**。它是现代
CPU（SSE/AVX/NEON）和 GPU 的基础并行方式。

<img width=800 src="https://user-images.githubusercontent.com/2216970/162369549-ca1fb468-98b8-449b-91f8-66afd8cc66f0.png">

## 从标量到 SIMD

以两个数组逐元素相加 `c[i] = a[i] + b[i]` 为例：

``` mermaid
flowchart LR
    subgraph S["标量：8 次加法指令"]
        s1["a0+b0"] --> s2["a1+b1"] --> s3["…"] --> s4["a7+b7"]
    end
    subgraph V["SIMD（256 位，8 个 FP32 通道）：1 条指令"]
        v1["[a0..a7] + [b0..b7] → [c0..c7]"]
    end
```

图中：

  - 左侧标量代码需要 8 次加法（还有 8 次取数、8 次存数）；
  - 右侧 SIMD 把 8 个 FP32 放入一个 256 位寄存器，**一条加法指令**完成全部 8 个通道；
  - 每个通道相互独立，**同一条指令对所有通道执行同样的操作**（这也是 SIMD 要求"数据并行、操作相同"的原因）。

向量宽度与每条指令处理的元素数（Lane 数）：

$$ N\_{\\text{lane}} = \\frac{W}{b} $$

其中：

  - $N\_{\\text{lane}}$：一条 SIMD 指令同时处理的元素个数；
  - $W$：向量寄存器宽度，单位 bit（SSE 为 128，AVX/AVX2 为 256，AVX-512 为 512）；
  - $b$：单个元素的位宽（FP32 为 32，FP64 为 64，INT8 为 8）。

| 指令集            | 寄存器宽度   | FP32 通道数 | FP64 通道数 | INT8 通道数 |
| -------------- | ------- | -------- | -------- | -------- |
| **SSE**        | 128 bit | 4        | 2        | 16       |
| **AVX / AVX2** | 256 bit | 8        | 4        | 32       |
| **AVX-512**    | 512 bit | 16       | 8        | 64       |
| **ARM NEON**   | 128 bit | 4        | 2        | 16       |

表中五列：「寄存器宽度」是向量寄存器大小，其余列是该宽度下不同数据类型的通道数，**数据类型越小，同一寄存器里并行元素越多**（这也是低精度量化能加速的原因之一）。

理想加速比约为 $N\_{\\text{lane}}$
倍，但实际受**内存带宽、数据对齐、尾部处理、频率下降**等因素影响，通常达不到理论值，见《[Roofline](/0406_Hardware_Perf_Roofline)》。

## Scalar & SIMD Mode

![image](media/d8005bb1493d64ef46582879906e987e6625c659.png)

## SIMD Arch

<img width=300 src="https://user-images.githubusercontent.com/2216970/127798065-e41ca06b-46db-4833-ba38-a2f7723ed21a.png">

## Pipeline

下面三张图依次是 128 位（SSE）、256 位（AVX2）和 512
位（AVX-512）在执行流水线中的示意，**宽度越大，每条指令处理的数据越多**。

![128](media/d5824668ebec4f8f3d5fbbe35ba4ddcf4d2a8feb.gif)

![avx2](media/4d488109117cbff4f1c9546ef288db79ad6ce28c.gif)

![avx512](media/9dad4613bfb0412ca947629ce6dc9e49898b4d47.gif)

## 典型 SIMD 操作

| 类别                        | 例子                                    |
| ------------------------- | ------------------------------------- |
| **算术**                    | 加、减、乘、融合乘加（FMA：$a\\times b + c$ 一条指令） |
| **比较与掩码**                 | 逐元素比较生成掩码；AVX-512 有专用掩码寄存器            |
| **逻辑与移位**                 | 按位与/或/异或、移位                           |
| **数据重排（Shuffle/Permute）** | 在通道之间移动数据，实现转置、交织                     |
| **加载/存储**                 | 对齐加载、非对齐加载、Gather（按索引收集）、Scatter      |
| **归约（Reduction）**         | 水平求和/最大值（需要多条指令，开销较大）                 |
| **类型转换**                  | FP32 ↔ INT32、FP32 ↔ FP16/BF16         |
| **点积类**                   | VNNI（INT8 点积累加）、AMX 矩阵块运算             |

表中两列：「类别」，「例子」。**水平归约和数据重排的代价较高**，写 SIMD 代码时尽量减少通道间的数据移动。

## 怎样使用 SIMD

1.  **自动向量化**：编译器自动把循环转换为 SIMD 指令（加 `-O3
    -march=native`），见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》；
2.  **库**：直接使用已向量化的库（oneMKL、oneDNN、NumPy），见《[oneMKL](/0403_X_BLAS_oneMKL)》；
3.  **Intrinsics**：在 C/C++
    里用内建函数手写，可精细控制，见《[Intrinsics](/0386_Hardware_SIMD_Intrinsics)》；
4.  **汇编**：极少数极致优化场景，见《[汇编](/0357_Hardware_CPU_Assembly)》。

使用前需要检查 CPU 是否支持某个指令集，见《[CPUID](/0388_Hardware_SIMD_CPUID)》。

## 与 GPU 的对比

GPU 采用的是 **SIMT（单指令多线程）**，与 CPU 的 SIMD 概念相近但编程模型不同：SIMD 需要显式地处理向量，SIMT
让每个线程写标量代码，由硬件把一组线程（Warp）合并执行，见《[GPU
SIMT](/0390_Hardware_GPU_SIMT)》。

## 小结

  - **SIMD = 一条指令 + 多个数据**，通道数 = 寄存器宽度 ÷ 元素位宽；
  - 适合**数据并行、操作相同、内存连续**的循环；
  - 理论加速比 $\\approx N\_{\\text{lane}}$，实际受带宽和对齐限制；
  - 各指令集详见 [SSE](/0380_Hardware_SIMD_SSE) →
    [AVX2/FMA](/0381_Hardware_SIMD_AVX_AVX2FMA) →
    [AVX-512](/0382_Hardware_SIMD_AVX_AVX512) →
    [AMX](/0384_Hardware_SIMD_AMX)，ARM 平台见《[ARM
    SIMD](/0416_Hardware_SIMD_ARM)》。

## Reference

  - [SIMD简介](https://zhuanlan.zhihu.com/p/55327037)
  - [Basics of SIMD
    Programming](http://ftp.cvut.cz/kernel/people/geoff/cell/ps3-linux-docs/CellProgrammingTutorial/BasicsOfSIMDProgramming.html)
