-----

| Title     | Hardware Lib Math                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:50:40Z`                               |
| Updated @ | `2026-12-09T10:58:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/749) |

-----

# 计算库进阶：BLAS 原理 稀疏库与硬件加速库

线性代数、随机数、压缩与加密是几乎所有计算的底层，它们的**库**已经把硬件特性榨干。本文讲三件事：BLAS 为什么能接近峰值（GotoBLAS
的分块思想），稀疏计算库，随机数与压缩加密库怎样利用硬件。库概览见《[BLAS](/0179_X_BLAS)》《[oneMKL](/0403_X_BLAS_oneMKL)》《[GPU
计算库](/0446_Hardware_Lib_GPU)》，手工实现见《[GEMM
优化演进](/0412_Hardware_Practice_GEMM)》。

## BLAS 实现原理 GotoBLAS

**GEMM**（$C \\leftarrow \\alpha AB + \\beta C$）计算量 $2mnk$，访存量 $O(mk + kn
+ mn)$，**算术强度随矩阵增大而增加**，所以理论上可以达到算力峰值。但**朴素三重循环**远低于峰值，原因是缓存利用差。**Goto
算法**（GotoBLAS → OpenBLAS、BLIS 的基础）通过**多层分块与打包**让数据在各级缓存里充分复用：

``` mermaid
flowchart TB
    L5["第 5 层循环：按 n 分块 n_c（B 的大面板，驻留 L3）"] --> L4["第 4 层：按 k 分块 k_c，打包 B 面板"]
    L4 --> L3["第 3 层：按 m 分块 m_c，打包 A 块（驻留 L2）"]
    L3 --> L2["第 2、1 层：按 n_r、m_r 划分微块"]
    L2 --> UK["微内核：m_r × n_r 的 C 块驻留寄存器，沿 k 做外积累加（FMA）"]
```

图中：自外向内，每层的块大小由**对应缓存层的容量**决定——A 块（$m\_c \\times k\_c$）放 L2、B 的细条（$k\_c
\\times n\_r$）放 L1、C 的微块（$m\_r \\times n\_r$）放寄存器；**打包**把 A、B
块重排成微内核顺序访问的连续格式，消除 TLB 与缓存冲突。

| 层   | 参数                  | 约束                                                                              |
| --- | ------------------- | ------------------------------------------------------------------------------- |
| 微内核 | $m\_r \\times n\_r$ | 寄存器数量，FMA 延迟 × 吞吐（需要足够多独立累加器），见《[可移植 SIMD 与手写汇编](/0739_Hardware_SIMD_Portable)》 |
| L1  | $k\_c$              | $n\_r \\times k\_c$ 的 B 细条加 $m\_r \\times k\_c$ 的 A 细条能留在 L1                    |
| L2  | $m\_c$              | $m\_c \\times k\_c$ 的 A 块留在 L2                                                  |
| L3  | $n\_c$              | $k\_c \\times n\_c$ 的 B 面板留在 L3（或几乎不受限制）                                        |

表中三列：「层」「参数」「约束」。**BLIS 的贡献**：只需要优化**微内核**一个函数，其他部分用可移植的 C
实现（框架化），方便移植到新架构。**多线程**：在
$n\_c$、$m\_c$、$n\_r$ 等多层循环上并行，用共享打包缓冲避免重复打包；**NUMA**
与线程绑定影响大。**其他层次的 BLAS**：Level
1（向量，访存受限）、Level 2（矩阵向量，访存受限）、Level
3（矩阵乘，计算受限），见《[Roofline
模型](/0406_Hardware_Perf_Roofline)》；**批量 GEMM**（batched）服务于小矩阵；**混合精度
GEMM**（FP16/BF16 输入、FP32 累加，INT8）使用 AMX、VNNI、Tensor
Core，见《[AMX](/0384_Hardware_SIMD_AMX)》。选用：**oneMKL**（Intel 优化，也支持
AMD）、**OpenBLAS**（开源，动态架构检测）、**BLIS**、**Accelerate**（Apple）、**cuBLAS**、**ArmPL**；**性能验证**：对比库的
GFLOPS 与峰值，峰值 = 核数 × 频率 × 每周期 FMA 数 × 向量宽度 × 2。

## 稀疏计算库

**稀疏矩阵**：绝大多数元素为 0（图、有限元、推荐、剪枝网络），只存非零元素。**存储格式**：

| 格式             | 结构                                                   | 适用                         |
| -------------- | ---------------------------------------------------- | -------------------------- |
| **COO**        | (行, 列, 值) 三元组                                        | 构造与格式转换                    |
| **CSR / CSC**  | 行（列）指针 + 列（行）索引 + 值                                  | **SpMV 与 SpMM 的主流格式**，行访问快 |
| ELL / SELL-C-σ | 每行补齐到相同长度，列主序存放                                      | GPU 与 SIMD，规则性好            |
| BSR            | 块压缩，存稠密小块                                            | 有块结构（有限元）、可使用密集内核          |
| DIA            | 对角线存储                                                | 带状矩阵                       |
| 2:4 结构化稀疏      | 见《[FP4 与结构化稀疏](/0745_Hardware_GPU_LLM_Architecture)》 | 深度学习权重                     |

表中三列：「格式」「结构」「适用」。**性能特征**：SpMV（稀疏矩阵乘向量）**算术强度极低**（每个非零约 2 次浮点运算而要读 12
字节以上），**强烈受内存带宽限制**，且对 $x$
的访问不规则（缓存与预取不友好）。优化手段：**重排序**（RCM、图划分，提高局部性与降低带宽）、**块化**、**向量化**（SELL-C-σ、AVX-512
gather）、**多线程负载均衡**（按非零数而非行数划分，如 merge-path）。**库**：

| 库                                           | 说明                                           |
| ------------------------------------------- | -------------------------------------------- |
| **oneMKL Sparse BLAS**                      | CPU 与 GPU，I/E（inspector-executor）模式：先分析再优化执行 |
| **cuSPARSE / cuSPARSELt / hipSPARSE**       | GPU 稀疏运算、稀疏 Tensor Core                      |
| **SuiteSparse、SuperLU、PARDISO、MUMPS**       | 稀疏**直接求解器**（LU、Cholesky）                     |
| **PETSc、Trilinos、Hypre**                    | 大规模并行迭代求解器与预条件子                              |
| **Eigen（Sparse 模块）、SciPy.sparse、Armadillo** | 通用接口                                         |
| **GraphBLAS（SuiteSparse:GraphBLAS）**        | 把图算法表达为稀疏线性代数                                |

表中两列：「库」「说明」。选格式与库的原则：先**测非零分布与带宽**，对比 CSR 与 SELL；能用块结构就用
BSR；SpMM（稀疏乘稠密矩阵）算术强度比 SpMV 高，更能发挥算力。

## 随机数与压缩加密库的硬件加速

| 领域          | 硬件加速                                                                                                                                                                      | 库与做法                                                                                                                             |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **随机数**     | `RDRAND`/`RDSEED`（硬件熵源）；向量化的 PRNG（SIMD 并行多个流）；GPU 的 `curand`（Philox、XORWOW、MRG32k3a）                                                                                      | **Intel MKL VSL**、`std::mt19937` 的 SIMD 版（SFMT）、PCG、xoshiro；**可复现与并行流**：Philox、Threefry 等**基于计数器**的生成器，每个线程用不同计数区间或密钥，无需共享状态     |
| **密码学（对称）** | **AES-NI、VAES**、ARM Crypto、SHA 扩展；见《[专用指令 AES-NI CLMUL SHA BMI](/0727_Hardware_CPU_Evolution)》                                                                            | OpenSSL、BoringSSL、libsodium（ChaCha20-Poly1305 用 SIMD）；**QAT（Intel QuickAssist）**、卸载加密到专用引擎；**网卡与 DPU 的 inline 加密**（IPsec、TLS 卸载） |
| **非对称与大整数** | **ADX、MULX、AVX-512 IFMA**                                                                                                                                                 | 加速 RSA、ECC 的大整数乘；Intel 的 IPP Crypto                                                                                              |
| **压缩**      | 软件 SIMD 优化（zstd、LZ4、Brotli）；**Intel QAT 与 IAA（In-Memory Analytics Accelerator）**、**DSA（Data Streaming Accelerator）**；GPU 的 **nvCOMP**、Hopper 的**解压缩引擎**；Zstandard 的字典与多线程 | **zlib-ng**（SIMD 加速的 zlib 分支）、**libdeflate**、Intel ISA-L（x86 高速 CRC、压缩）；存储与网络场景用硬件卸载以节省 CPU                                      |
| **哈希与校验**   | CRC32C 指令、PCLMULQDQ、SHA 扩展                                                                                                                                                | 见《[校验纠错 哈希与压缩编码](/0722_Hardware_Data_Integrity)》                                                                                 |
| **视频编解码**   | GPU 媒体引擎（NVENC/NVDEC、Quick Sync、VCN）                                                                                                                                      | 见《[媒体引擎与视频编解码](/0440_Hardware_GPU_MediaEngine)》                                                                                  |
| **FFT**     | 向量化与 GPU                                                                                                                                                                  | 见《[FFT 库](/0447_Hardware_Lib_FFT)》                                                                                               |

表中三列：「领域」「硬件加速」「库与做法」。**使用原则**：优先使用**成熟库**（它们已做运行时 CPU 特性分发）；用 `perf`
或库的开关确认**确实走了硬件路径**（如 OpenSSL 的 `openssl speed -evp aes-256-gcm`
对比有无 AES-NI）；**侧信道**：恒定时间实现比速度更重要（AES-NI
避免查表的时序泄露）；**加速器卸载**要计入**拷贝与提交开销**，小块数据可能反而更慢。

## 相关文章

  - 编译器与推理引擎见《[深度学习编译器与推理引擎](/0750_Hardware_Lib_Compiler)》；基准见《[基准进阶](/0751_Hardware_Perf_Benchmarks)》。

## Reference

  - Goto & van de Geijn, *Anatomy of High-Performance Matrix
    Multiplication*, ACM TOMS 2008
  - [BLIS](https://github.com/flame/blis)；[OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)
  - [SuiteSparse](https://people.engr.tamu.edu/davis/suitesparse.html)
  - [Intel QuickAssist
    Technology](https://www.intel.com/content/www/us/en/architecture-and-technology/intel-quick-assist-technology-overview.html)
