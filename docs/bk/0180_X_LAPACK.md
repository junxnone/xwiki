-----

| Title     | X LAPACK                                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-08-03T05:26:11Z`                               |
| Updated @ | `2026-11-29T12:16:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/180) |

-----

# LAPACK

**LAPACK（Linear Algebra PACKage）**
是**求解线性代数问题的标准库**：线性方程组、最小二乘、特征值、奇异值分解（SVD）以及各种矩阵分解。它建立在
**BLAS** 之上，把算法组织成**分块**形式，让绝大部分计算落在高效的 Level 3
BLAS（矩阵乘）上，从而在各种硬件上获得高性能。

## Reference

  - [Code](https://github.com/Reference-LAPACK/lapack)

## Brief

  - 高级的线性运算库/接口 - `基于 BLAS`
  - LAPACK - `Fortran`
  - CLAPACK - `C`
  - ScaLAPACK - `C & Fortran`

## 与 BLAS 的关系

``` mermaid
flowchart TB
    APP["应用：求解方程、PCA、最小二乘、特征分析"] --> LAP["LAPACK<br/>方程组 · 特征值 · SVD · 矩阵分解"]
    LAP --> BLAS["BLAS Level 3（矩阵乘 gemm 等）<br/>计算量最大的部分"]
    BLAS --> HW["硬件：SIMD、多核、缓存"]
```

图中：

  - 应用调用 LAPACK 解决具体的线性代数问题。
  - LAPACK 把矩阵分成块，**大部分运算转化为 BLAS 的矩阵乘**（Level 3），这一级的算术强度高，能充分利用缓存和
    SIMD，见《[BLAS](/0179_X_BLAS)》《[Roofline
    模型](/0406_Hardware_Perf_Roofline)》。
  - 所以 **LAPACK 的性能取决于底层 BLAS 的性能**：把 BLAS 换成 oneMKL 或 OpenBLAS，LAPACK
    就跟着变快，见《[oneMKL](/0403_X_BLAS_oneMKL)》。

## 主要功能

| 问题类型        | 数学形式                                 | 常用例程                      | 说明                       |
| ----------- | ------------------------------------ | ------------------------- | ------------------------ |
| 线性方程组       | $Ax = b$                             | `gesv`（一般矩阵）、`posv`（对称正定） | 内部先分解再回代                 |
| 最小二乘        | $\\min\_x \\lVert Ax - b \\rVert\_2$ | `gels`、`gelsd`            | 超定 / 欠定方程组               |
| 特征值与特征向量    | $Av = \\lambda v$                    | `syev`（对称）、`geev`（一般）     | 对称矩阵的特征值总是实数             |
| 奇异值分解       | $A = U \\Sigma V^{T}$                | `gesvd`、`gesdd`           | 降维、伪逆、低秩近似               |
| LU 分解       | $A = P L U$                          | `getrf`                   | 配合 `getrs` 求解            |
| Cholesky 分解 | $A = L L^{T}$                        | `potrf`                   | 对称正定矩阵，速度约为 LU 的两倍       |
| QR 分解       | $A = Q R$                            | `geqrf`                   | 最小二乘、正交化                 |
| 求逆          | $A^{-1}$                             | `getri`                   | **一般不建议显式求逆**，直接解方程更稳定更快 |

表中四列：「问题类型」是用途，「数学形式」是公式，「常用例程」是去掉精度前缀后的函数名，「说明」是补充。

## 命名规则

LAPACK 的函数名由三部分组成：

    <精度><矩阵类型><操作>
    例：dgesv = d（double）+ ge（general 一般矩阵）+ sv（solve 求解）

| 精度前缀 | 含义        | 矩阵类型        | 含义            |
| ---- | --------- | ----------- | ------------- |
| `s`  | float 实数  | `ge`        | 一般矩阵（general） |
| `d`  | double 实数 | `sy` / `he` | 对称 / 厄米特矩阵    |
| `c`  | float 复数  | `po`        | 对称（厄米特）正定     |
| `z`  | double 复数 | `tr`        | 三角矩阵          |
|      |           | `gb` / `sb` | 带状矩阵          |

表中四列：左两列是精度前缀与含义，右两列是矩阵类型与含义。精度的含义与《[IEEE 754 FP32
FP64](/0350_Hardware_Precision_IEEE754)》对应：`s` 为 FP32，`d` 为 FP64。

## 一个例子：解线性方程组

用 C 接口 LAPACKE 求解 $Ax = b$（$A$ 为 $3\\times3$）：

``` c
#include <stdio.h>
#include <lapacke.h>

int main() {
    double A[9] = { 2, 1, 1,
                    1, 3, 2,
                    1, 0, 0 };           // 行主序
    double b[3] = { 4, 5, 6 };
    lapack_int ipiv[3];

    // dgesv: 先做 LU 分解，再求解；结果 x 覆盖 b
    lapack_int info = LAPACKE_dgesv(LAPACK_ROW_MAJOR, 3, 1, A, 3, ipiv, b, 1);
    if (info != 0) { printf("failed, info = %d\n", info); return 1; }
    printf("x = %f %f %f\n", b[0], b[1], b[2]);
}
```

``` bash
gcc solve.c -o solve -llapacke -llapack -lblas     # 或链接 oneMKL / OpenBLAS
```

要点：

  - `info == 0` 表示成功；`info > 0` 表示矩阵奇异；`info < 0` 表示第 `-info` 个参数有误。
  - **LAPACK 原生是 Fortran 接口，使用列主序**；LAPACKE（C 接口）通过 `LAPACK_ROW_MAJOR` /
    `LAPACK_COL_MAJOR` 参数处理两种存储顺序，行主序有时需要内部转置，性能略低。
  - 输入矩阵通常会被**原地覆盖**（存放分解结果），需要保留原矩阵时要先拷贝。

## 数值稳定性与条件数

求解 $Ax = b$ 的精度受矩阵**条件数**影响：

$$ \\kappa(A) = \\lVert A \\rVert \\cdot \\lVert A^{-1} \\rVert, \\qquad
\\frac{\\lVert \\delta x \\rVert}{\\lVert x \\rVert} \\lesssim
\\kappa(A) \\cdot \\varepsilon $$

其中：

  - $\\kappa(A)$：矩阵 $A$ 的条件数，越大表示矩阵越"病态"
  - $\\lVert\\cdot\\rVert$：矩阵范数
  - $\\delta x$：解的误差，$\\varepsilon$：机器精度（FP64 约
    $2.2\\times10^{-16}$，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》）

例如 $\\kappa(A) = 10^{8}$ 时，FP64 解大约只有 $16 - 8 = 8$
位有效数字；**FP32（$\\varepsilon \\approx
1.2\\times10^{-7}$）则几乎没有有效数字**。因此条件数大的问题要用高精度，并且 LAPACK
提供了**条件数估计**例程（`gecon`）和**迭代精化**例程（`gerfs`）。

## 常见实现

| 实现                | 说明                                                  |
| ----------------- | --------------------------------------------------- |
| Reference LAPACK  | 官方参考实现（Fortran），保证正确，性能依赖所链接的 BLAS                  |
| OpenBLAS          | 自带 LAPACK 的优化版本（部分例程自己优化）                           |
| oneMKL            | Intel，全部例程高度优化，多线程，见《[oneMKL](/0403_X_BLAS_oneMKL)》 |
| AOCL-libFLAME     | AMD 平台                                              |
| cuSOLVER / MAGMA  | GPU 上的 LAPACK 类求解器                                  |
| ScaLAPACK         | 分布式内存并行（MPI），大规模集群                                  |
| Eigen、NumPy、SciPy | 上层库，内部调用 LAPACK（NumPy/SciPy 的 `linalg` 模块）          |

表中两列：「实现」是名称，「说明」是特点。Eigen 的使用见
[Eigen](https://junxnone.github.io/aiwiki/#/0303_Tools_Eigen)。

## 在 Python 中

``` python
import numpy as np
A = np.array([[2., 1., 1.], [1., 3., 2.], [1., 0., 0.]])
b = np.array([4., 5., 6.])
x = np.linalg.solve(A, b)            # 底层调用 LAPACK 的 dgesv
w, v = np.linalg.eig(A)              # geev
U, s, Vt = np.linalg.svd(A)          # gesdd
```

`numpy.show_config()` 可以查看当前链接的是 MKL 还是 OpenBLAS。

## UseCase

  - 求解线性方程组、最小二乘拟合
  - PCA、降维（SVD / 特征分解）
  - 有限元、物理仿真中的稠密线性系统
  - 机器学习中的协方差、正态分布相关计算（Cholesky）
