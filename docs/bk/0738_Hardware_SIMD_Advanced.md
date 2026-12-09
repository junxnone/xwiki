-----

| Title     | Hardware SIMD Advanced                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:13Z`                               |
| Updated @ | `2026-12-09T10:56:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/738) |

-----

# 向量扩展进阶：AVX-512 Gather SVE2 与 RISC-V Vector

SIMD 的基础（SSE、AVX、NEON）已在前文介绍，本文讲进阶话题：AVX-512 的**子集碎片与降频**，Gather/Scatter
与掩码的**真实性能**，Arm 的 **SVE2/SME**，RISC-V 的 **Vector** 扩展。基础见《[SIMD
概览](/0007_Hardware_SIMD)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[ARM
NEON 与 SVE](/0416_Hardware_SIMD_ARM)》。

## AVX-512 子集与降频

AVX-512 不是一个指令集，而是一**族子集**，不同 CPU 支持不同组合。

| 子集                               | 内容                                                            |
| -------------------------------- | ------------------------------------------------------------- |
| F（Foundation）                    | 512 位基础：32 个 ZMM 寄存器、8 个掩码寄存器 k0–k7                           |
| CD                               | 冲突检测                                                          |
| BW、DQ                            | 字节与字、双字与四字操作                                                  |
| VL                               | 128、256 位向量也能使用 AVX-512 的新特性（掩码、新指令）                          |
| VNNI                             | 整数点积，见《[VNNI](/0385_Hardware_SIMD_VNNI)》                      |
| BF16、FP16                        | 低精度浮点                                                         |
| IFMA、VBMI/VBMI2、BITALG、VPOPCNTDQ | 大整数乘加、字节重排、位操作                                                |
| 其他                               | VAES、VPCLMULQDQ、GFNI（见《[专用指令](/0727_Hardware_CPU_Evolution)》） |

表中两列：「子集」「内容」。**碎片化**：`Skylake-X` 支持 F/CD/BW/DQ/VL，`Ice Lake` 加
VBMI/VNNI/IFMA 等，`Sapphire Rapids` 加 FP16；Intel 消费级 Alder Lake 一度因 P 核与
E 核指令集不一致而**禁用** AVX-512，后来 AVX10
试图统一，见《[AVX10](/0383_Hardware_SIMD_AVX_AVX10)》；AMD Zen 4
支持（256 位数据通路双泵）。使用时按 `cpuid` 运行时分发，见《[CPU 特性检测
cpuid](/0388_Hardware_SIMD_CPUID)》。

**降频（license-based throttling）**：早期的 Skylake-X 等核心执行 512
位重指令（尤其浮点与乘法）时，**为控制功耗与电流而降低频率**，且频率切换有数十微秒的过渡期，影响同核上的其他代码。常见分级（L0
标量与轻 SSE、L1 AVX2 重指令与 AVX-512 轻指令、L2 AVX-512 重指令）。**影响**：混合负载里零星使用
AVX-512 可能**总体变慢**；新核心（Ice Lake 之后，Sapphire Rapids）降频幅度大为缓解，AMD Zen 4
基本无此问题。**建议**：用 `perf stat` 看 `CORE_POWER.LVL*_TURBO_LICENSE`
事件；对**长时间向量密集**的核使用 512 位，零散使用时选 256
位版本（`-mprefer-vector-width=256`，AVX-512VL）；基准要在整机真实负载下比较，见《[观察降频与实验](/0774_Hardware_Lab_System)》。

## Gather Scatter 与掩码性能

| 操作                              | 作用                           | 性能特征                                                                                     |
| ------------------------------- | ---------------------------- | ---------------------------------------------------------------------------------------- |
| **Gather**                      | 按索引向量从不同地址加载元素（`VPGATHERDD`） | 本质是多次标量加载；每个元素可能触发一次缓存访问，**吞吐远低于连续加载**，在较新核心上改善但依然是每元素一个周期量级，且某些微码缓解（如 GDS，Downfall）使其更慢 |
| **Scatter**                     | 按索引向量写入不同地址（AVX-512 才有）      | 类似，且要处理冲突与顺序                                                                             |
| **掩码**（AVX-512 的 k 寄存器、SVE 的谓词） | 按位禁用部分通道，**不使用的通道不访存、不产生异常** | 比 AVX2 的混合（blend）更灵活；掩码操作通常无额外代价，但**合并掩码带来对目的寄存器的依赖**                                    |
| 压缩与扩展                           | `VPCOMPRESS`、`VPEXPAND`      | 过滤、稀疏打包的高效原语；部分平台内存目的版本很慢                                                                |
| 冲突检测                            | `VPCONFLICT`                 | 散点累加（直方图）时检测相同索引                                                                         |

表中三列：「操作」「作用」「性能特征」。**优化原则**：能用连续加载就不用 gather（改数据布局：AoS 转
SoA，见《[多维数组布局与位运算](/0721_Hardware_Data_Layout)》）；gather
的所有元素尽量落在**同一或相邻缓存行**；对小表查找，用 `VPERMB` 等寄存器内置换代替内存
gather；掩码处理循环尾部（无需单独标量尾循环）；SVE 的谓词与
`whilelt` 让**同一份代码适应任意向量长度**。

## SVE2 与 SME

**SVE（可伸缩向量扩展）**：向量长度由硬件决定（128 到 2048 位，以 128
位为步长），**代码与长度无关**（vector-length
agnostic，VLA）；用**谓词寄存器**处理边界，无需标量尾循环；原生支持
gather/scatter、首个错误（first-fault）加载（用于向量化 `strlen`
一类循环）。**SVE2**：把 SVE 扩展到通用整数与媒体处理（原来 NEON
擅长的领域），补充位操作、`MATCH`、加密、复数运算等，使 SVE2 成为 NEON
的完整替代；Armv9 的基础。

**SME（Scalable Matrix Extension）**：为 Arm 加入**矩阵外积**加速：

| 概念                            | 说明                                                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **ZA 阵列**                     | 二维方形寄存器，边长等于向量长度 SVL；可按行、列或 **tile** 访问                                                                      |
| **流式 SVE 模式（Streaming Mode）** | 进入模式后 SVE 以流式长度运行，可能用专门的协处理器单元                                                                               |
| **外积指令**                      | `FMOPA` 等：两个向量的外积累加到 ZA tile，**一条指令完成 $O(\\text{SVL}^2)$ 乘加**，类似 Intel AMX，见《[AMX](/0384_Hardware_SIMD_AMX)》 |
| 用途                            | GEMM、卷积、AI 推理；数据类型含 FP32、BF16、FP16、INT8                                                                      |

表中两列：「概念」「说明」。**已知实现**：Apple M4 起支持 SME；Arm Neoverse 与 Cortex-X
新核逐步加入。**软件现状**：编译器支持 ACLE
内建函数（`arm_sve.h`、`arm_sme.h`），库（Arm Compute
Library、KleidiAI、OpenBLAS）逐步使用。**可移植性提示**：SVE 的 VLA
编程让二进制在不同向量长度的芯片上都能运行，但**不能假设向量长度**，对依赖固定宽度布局的算法需要重新设计。

## RISC-V Vector

**RVV（RISC-V Vector Extension 1.0）**同样是**向量长度无关**的设计，思路与 SVE 相似但机制不同：

| 概念            | 说明                                                                                |
| ------------- | --------------------------------------------------------------------------------- |
| `VLEN`        | 向量寄存器位宽，由实现决定（128 到数千位）                                                           |
| **`vsetvli`** | 设定元素宽度（SEW）、寄存器分组（LMUL）与本次循环要处理的元素数 `vl`，返回实际 `vl`，**条带挖掘（strip-mining）循环**天然处理尾部 |
| **LMUL**      | 把多个向量寄存器**编组**成一个更长的向量（1、2、4、8，或分数 1/2、1/4、1/8），用于提高效率或支持混合宽度                     |
| 掩码            | 用 `v0` 作为掩码寄存器，指令可选用                                                              |
| 内存访问          | 单位步长、跨步、索引（gather/scatter）、**首个错误**加载                                             |
| 配置文件          | RVA23 把 V 列为必需扩展，见《[RISC-V 与国产 CPU](/0726_Hardware_CPU_ISA_RISCV)》                |

表中两列：「概念」「说明」。典型循环（汇编示意）：每次 `vsetvli t0, a0, e32, m1` 取
`vl`，加载、计算、存储，指针前进 `vl`，`a0 -= vl`，直到为
0。**生态**：GCC/LLVM 支持自动向量化与内建函数（`riscv_vector.h`）；OpenCV、FFmpeg 等已有
RVV 优化（见 OpenCV 的 `hal/riscv-rvv`）；实现差异大（有的 VLEN 只有 128
位），**性能可移植性**仍是挑战，需要真机测试。

## 相关文章

  - 可移植 SIMD 库见《[可移植 SIMD
    与手写汇编](/0739_Hardware_SIMD_Portable)》；intrinsics
    见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》。

## Reference

  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - [Arm SVE and SVE2
    documentation](https://developer.arm.com/documentation/102340/latest/)
  - [RISC-V Vector Extension
    Specification](https://github.com/riscvarchive/riscv-v-spec)
  - Travis Downs, [Gathering Intel on Intel AVX-512
    Transitions](https://travisdowns.github.io/blog/2020/01/17/avxfreq1.html)
