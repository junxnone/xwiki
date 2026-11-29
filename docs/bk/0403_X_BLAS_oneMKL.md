-----

| Title     | X BLAS oneMKL                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:16:15Z`                               |
| Updated @ | `2026-11-29T12:16:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/403) |

-----

# oneMKL

**oneMKL（oneAPI Math Kernel Library，原 Intel MKL）** 是 Intel
提供的高度优化的**数学函数库**，覆盖
BLAS、LAPACK、稀疏求解器、FFT、随机数、向量数学等。它针对 Intel
CPU（以及通过 SYCL 的 GPU）做了大量底层优化，会在**运行时检测 CPU 的指令集**并选用最快的内核，所以同一个程序在不同 CPU
上无需重新编译就能获得最优性能。BLAS / LAPACK
的接口与命名规则见《[BLAS](/0179_X_BLAS)》《[LAPACK](/0180_X_LAPACK)》，库中函数分类清单见
[IntelMKL](https://junxnone.github.io/opt/#/0041_LIB_OneAPI_IntelMKL)。本文讲**如何使用和调优**。

## 为什么用 oneMKL 而不是自己写

以矩阵乘 GEMM 为例，一个优化到极致的实现需要综合：

| 技术                   | 作用                                                                                                                       |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 多级分块（cache blocking） | 让数据块适应 L1/L2/L3，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》                                                   |
| 数据打包（packing）        | 重排数据，使访问连续，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》                                                                |
| SIMD 微内核             | 用 AVX2 / AVX-512 / AMX 手写汇编，打满 FMA 单元，见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[执行端口](/0362_Hardware_CPU_Ports)》 |
| 多线程并行                | 在多个核心间划分，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》                                                                        |
| 针对 CPU 型号的调优         | 针对不同微架构选取不同块大小与指令                                                                                                        |

表中两列：「技术」是优化手段，「作用」是目的。**自己写的朴素三重循环通常只能达到库的 1%\~10%**，因此数值计算应优先使用成熟的库。

GEMM（$C \\leftarrow \\alpha AB + \\beta C$）的运算量与效率：

$$ \\text{FLOPs} = 2MNK, \\qquad \\eta = \\frac{2MNK / t}{\\text{Peak
FLOPS}} $$

其中：

  - $M, N, K$：$A$ 为 $M\\times K$、$B$ 为 $K\\times N$ 的矩阵维度；每个输出元素需要 $K$
    次乘加，共 $MN$ 个输出，所以乘加 $MNK$ 次，计 $2MNK$ 次浮点运算
  - $t$：GEMM 的运行时间
  - $\\text{Peak FLOPS}$：硬件理论峰值，计算方式见《[执行端口](/0362_Hardware_CPU_Ports)》
  - $\\eta$：计算效率，优秀的 GEMM 实现在大矩阵上可达峰值的 80%\~95%

## 组成

| 领域                  | 内容                                   |
| ------------------- | ------------------------------------ |
| BLAS                | Level 1/2/3 基本线性代数，`sgemm`、`dgemm` 等 |
| LAPACK              | 线性方程组、特征值、SVD、QR/LU/Cholesky 分解      |
| Sparse BLAS / 稀疏求解器 | 稀疏矩阵运算、PARDISO 直接求解器                 |
| FFT                 | 1D/2D/3D 快速傅里叶变换                     |
| 向量数学（VM）            | 批量的 `exp`、`log`、`sin` 等函数            |
| 随机数生成（RNG）          | 各种分布与生成器                             |
| 统计与数据拟合             | 基本统计、样条插值等                           |
| SYCL / DPC++ 接口     | 在 GPU 上运行上述功能的 `oneapi::mkl::*` 命名空间 |

表中两列：「领域」是模块，「内容」是功能。

## 获取与安装

| 方式            | 命令                                                                                  |
| ------------- | ----------------------------------------------------------------------------------- |
| oneAPI 工具包    | 安装 Intel oneAPI Base Toolkit，用 `source /opt/intel/oneapi/setvars.sh` 设置环境           |
| Conda         | `conda install mkl mkl-devel -c conda-forge`（NumPy、SciPy、PyTorch 的 CPU 版常通过它链接 MKL） |
| pip           | `pip install mkl mkl-devel`                                                         |
| apt（Intel 仓库） | `sudo apt install intel-oneapi-mkl-devel`                                           |

表中两列：「方式」是途径，「命令」是写法。

## 在 C 程序中调用

``` c
#include <stdio.h>
#include <mkl.h>

int main() {
    const MKL_INT M = 1024, N = 1024, K = 1024;
    double *A = (double*)mkl_malloc(M * K * sizeof(double), 64);   // 64 字节对齐，匹配缓存行
    double *B = (double*)mkl_malloc(K * N * sizeof(double), 64);
    double *C = (double*)mkl_malloc(M * N * sizeof(double), 64);
    for (int i = 0; i < M * K; i++) A[i] = 1.0;
    for (int i = 0; i < K * N; i++) B[i] = 2.0;
    for (int i = 0; i < M * N; i++) C[i] = 0.0;

    // C = 1.0 * A * B + 0.0 * C，行主序，不转置
    cblas_dgemm(CblasRowMajor, CblasNoTrans, CblasNoTrans,
                M, N, K, 1.0, A, K, B, N, 0.0, C, N);

    printf("C[0] = %f\n", C[0]);          // 期望 1024 * 2 = 2048
    mkl_free(A); mkl_free(B); mkl_free(C);
}
```

`cblas_dgemm` 的参数：存储顺序、$A$ 与 $B$ 是否转置、$M,N,K$、$\\alpha$、$A$
及其主维度（leading dimension）、$B$ 及其主维度、$\\beta$、$C$
及其主维度。**行主序时主维度是每行的元素个数**。

### 编译与链接

链接 MKL 的选项比较多，**推荐使用官方的 [Link Line
Advisor](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html)
生成**，常见的两种：

``` bash
# 使用 oneAPI 提供的简化选项：-qmkl
icx -O2 -qmkl dgemm.c -o dgemm                 # 默认多线程（Intel OpenMP）
icx -O2 -qmkl=sequential dgemm.c -o dgemm      # 单线程版本

# GCC：手工指定库
gcc -O2 dgemm.c -o dgemm \
    -I${MKLROOT}/include -L${MKLROOT}/lib/intel64 \
    -lmkl_intel_lp64 -lmkl_gnu_thread -lmkl_core -lgomp -lpthread -lm -ldl
```

### 三层库结构

``` mermaid
flowchart LR
    A["应用"] --> I["接口层 Interface<br/>LP64 或 ILP64<br/>mkl_intel_lp64 / ilp64"]
    I --> T["线程层 Threading<br/>Intel OpenMP / GNU OpenMP /<br/>TBB / Sequential"]
    T --> C["计算核心层 Core<br/>mkl_core + 针对 CPU 的内核"]
```

图中：

  - **接口层**决定整数参数的位宽：**LP64** 用 32 位整数（`int`），**ILP64** 用 64
    位整数（`long`），ILP64 可以处理元素数超过 $2^{31}$ 的超大数组。
  - **线程层**决定并行方式：Intel OpenMP、GNU
    OpenMP、TBB，或单线程（Sequential）。**要与程序本身使用的
    OpenMP 运行时一致**，否则可能出现多个 OpenMP 运行时共存、线程超订的问题。
  - **计算核心层**是实际的优化内核，内部再按 CPU 能力选择具体实现。

## 运行时控制

| 环境变量                             | 作用                                            |
| -------------------------------- | --------------------------------------------- |
| `MKL_NUM_THREADS`                | 设置 MKL 使用的线程数（优先于 `OMP_NUM_THREADS`）          |
| `MKL_VERBOSE=1`                  | 打印每次 MKL 调用的函数、参数、耗时、线程数，**排查性能最方便**          |
| `MKL_ENABLE_INSTRUCTIONS`        | 限制可使用的最高指令集，如 `AVX2`、`AVX512`，用于对比或兼容         |
| `MKL_CBWR`                       | 条件数值可复现（CNR）模式，保证不同机器、不同线程数下结果完全一致，见下         |
| `MKL_DYNAMIC`                    | 是否允许 MKL 根据负载自动减少线程数                          |
| `KMP_AFFINITY` / `OMP_PROC_BIND` | 线程绑核，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》 |

表中两列：「环境变量」是名称，「作用」是功能。

``` bash
MKL_VERBOSE=1 ./dgemm
# MKL_VERBOSE oneMKL 2024.0 ... Intel(R) AVX-512 ...
# MKL_VERBOSE DGEMM(N,N,1024,1024,1024,0x...,0x...,1024,0x...,1024,0x...,0x...,1024) 15.30ms CNR:OFF Dyn:1 FastMM:1 TID:0  NThr:16
```

输出里可以看到：**使用的指令集**（AVX-512）、**函数与参数**、**耗时（15.30
ms）**、**线程数（NThr:16）**。用公式 $2MNK / t$ 就能算出实际 GFLOPS：$2
\\times 1024^3 / 0.0153 \\approx 140$ GFLOPS。

## 数值可复现性

浮点加法不满足结合律，**线程数、指令集、内存对齐不同，MKL
的结果在最后几位可能有差异**，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。需要**逐位一致**时：

``` bash
export MKL_CBWR=AVX2          # 固定使用 AVX2 的算法，不同 CPU 间结果一致
# 或在程序中：mkl_cbwr_set(MKL_CBWR_AVX2);
```

代价是可能比最快路径慢。条件数值可复现还需要**固定线程数、保证内存对齐**。

## 在 GPU 上使用：SYCL 接口

oneMKL 提供 SYCL 接口，可以在 Intel GPU（以及通过后端的其他 GPU）上运行：

``` cpp
#include <sycl/sycl.hpp>
#include <oneapi/mkl.hpp>

int main() {
    sycl::queue q{sycl::gpu_selector_v};
    int64_t m = 1024, n = 1024, k = 1024;
    float *A = sycl::malloc_device<float>(m * k, q);
    float *B = sycl::malloc_device<float>(k * n, q);
    float *C = sycl::malloc_device<float>(m * n, q);
    // ...（初始化数据，略）

    oneapi::mkl::blas::column_major::gemm(
        q, oneapi::mkl::transpose::nontrans, oneapi::mkl::transpose::nontrans,
        m, n, k, 1.0f, A, m, B, k, 0.0f, C, m).wait();
}
```

GPU 内存与编程模型见
[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。注意 SYCL
接口默认使用**列主序**命名空间（`column_major` /
`row_major`）。

## 与其他 BLAS 实现对比

| 库                         | 厂商     | 特点                                 |
| ------------------------- | ------ | ---------------------------------- |
| oneMKL                    | Intel  | Intel CPU 上通常最快，支持 GPU（SYCL），闭源但免费 |
| OpenBLAS                  | 开源     | 通用、性能好，NumPy 默认之一                  |
| BLIS                      | 开源     | 架构清晰，AMD 的 AOCL-BLAS 基于它           |
| AOCL-BLAS（BLIS）           | AMD    | AMD CPU 上推荐                        |
| cuBLAS                    | NVIDIA | NVIDIA GPU                         |
| Accelerate                | Apple  | Apple 平台                           |
| Arm Performance Libraries | Arm    | Arm 服务器                            |

表中三列：「库」是名称，「厂商」是维护者，「特点」是定位。完整对比见《[BLAS](/0179_X_BLAS)》。

## 常见性能问题

| 现象                      | 排查与处理                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------ |
| 比预期慢很多                  | 用 `MKL_VERBOSE=1` 确认用了 MKL、指令集和线程数是否合适                                                           |
| 多个库一起用时变慢               | **线程超订**：外层 OpenMP 并行里又调用多线程 MKL。把 MKL 设为单线程（`MKL_NUM_THREADS=1`）或使用 `mkl_set_num_threads_local` |
| 小矩阵性能差                  | 小矩阵用批量接口（`gemm_batch`）、紧凑格式，或自己用 SIMD 实现                                                         |
| 内存带宽受限（如 `gemv`、`axpy`） | 算术强度低，受限于带宽而非算力，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》                                   |
| AMD CPU 上性能不及预期         | 某些版本的 MKL 对非 Intel CPU 不选最优路径，可以改用 OpenBLAS / AOCL                                               |

表中两列：「现象」是问题，「排查与处理」是做法。

## 在 Python 中

  - NumPy、SciPy 的 Conda 默认版本使用 MKL；可以用 `numpy.show_config()` 查看。
  - 控制线程：`threadpoolctl` 包或环境变量 `MKL_NUM_THREADS`。
  - 使用 `mkl-service` 包可以在 Python 中调用 MKL 的配置函数。

## Reference

  - [Intel oneAPI Math Kernel Library -
    Intel](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl.html)
  - [oneMKL Developer Reference
    (C)](https://www.intel.com/content/www/us/en/docs/onemkl/developer-reference-c/current/overview.html)
  - [oneMKL Link Line
    Advisor](https://www.intel.com/content/www/us/en/developer/tools/oneapi/onemkl-link-line-advisor.html)
  - [oneMKL Interfaces - GitHub](https://github.com/oneapi-src/oneMKL)
  - [BLAS -
    Wikipedia](https://en.wikipedia.org/wiki/Basic_Linear_Algebra_Subprograms)
