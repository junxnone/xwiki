-----

| Title     | Hardware SIMD AutoVec                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:18Z`                               |
| Updated @ | `2026-11-29T11:54:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/387) |

-----

# 自动向量化

**自动向量化（Auto-Vectorization）** 是编译器把标量循环自动改写成 SIMD 指令的优化，不需要程序员手写
intrinsics。**写出容易被向量化的代码，加上正确的编译选项和必要的提示，往往能以很小的成本得到接近手写的性能。** SIMD
基础见《[SIMD
概览](/0007_Hardware_SIMD)》，手写方式见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》。

## 编译器做了什么

``` mermaid
flowchart LR
    A["标量循环<br/>for i: c[i] = a[i] + b[i]"] --> B["依赖分析<br/>相邻迭代是否独立？"]
    B -->|独立| C["成本模型<br/>向量化是否划算？"]
    C -->|划算| D["向量化<br/>每次处理 4/8/16 个元素"]
    D --> E["生成尾部循环<br/>处理余下的元素"]
    B -->|有依赖| X["保持标量"]
    C -->|不划算| X
```

图中：

  - 编译器先做**依赖分析**：判断循环的不同迭代之间是否互相依赖（读写同一内存）；有依赖就不能随意并行。
  - 通过后用**成本模型**估算向量化后的收益（考虑向量宽度、对齐、额外的数据重排、尾部开销）。
  - 划算则生成向量循环，并自动生成一个**尾部（epilogue）循环**处理不足一个向量的剩余元素。
  - 任何一步不满足，保持标量版本。

## 启用与查看

``` bash
# GCC
gcc -O3 -march=native -fopt-info-vec-optimized -fopt-info-vec-missed foo.c
#   -O3                          开启自动向量化（GCC 12 起 -O2 也部分开启）
#   -march=native                允许使用本机支持的最宽指令集
#   -fopt-info-vec-optimized     报告成功向量化的循环
#   -fopt-info-vec-missed        报告未能向量化的循环与原因

# Clang
clang -O3 -march=native -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize foo.c

# Intel oneAPI 编译器
icx -O3 -xHost -qopt-report=3 foo.c
```

| 选项                                           | 作用                                                                               |
| -------------------------------------------- | -------------------------------------------------------------------------------- |
| `-O2` / `-O3`                                | 优化级别；向量化通常需要 `-O3`（或较新编译器的 `-O2`）                                                |
| `-march=native` / `-mavx2`                   | 允许使用的指令集；**不设置时只用基线（x86-64 为 SSE2）**                                             |
| `-fopt-info-vec-*` / `-Rpass=loop-vectorize` | 输出向量化报告                                                                          |
| `-mprefer-vector-width=512`                  | 在支持 AVX-512 的机器上偏向 512 位，默认常选 256 位，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》 |
| `-ffast-math`                                | 放宽浮点语义，允许重排浮点运算（见下节），同时风险较大                                                      |

表中两列：「选项」是编译选项，「作用」是功能。**不加 `-march` 的话，编译器只会使用 SSE2，即使机器支持 AVX2 也不会用**。

## 容易被向量化的循环

``` c
// 1. 简单的元素级运算，迭代之间独立
for (int i = 0; i < n; i++)
    c[i] = a[i] + b[i];

// 2. 简单的归约（需要允许浮点重排才能向量化浮点求和）
for (int i = 0; i < n; i++)
    sum += a[i];

// 3. 带简单条件的循环（编译器用掩码/blend 实现）
for (int i = 0; i < n; i++)
    c[i] = (a[i] > 0) ? a[i] : 0;
```

特征：**循环次数在进入循环时已知**、**迭代之间互不依赖**、**内存访问连续（步长为 1）**、**循环体内没有复杂控制流与函数调用**。

## 阻碍向量化的常见原因

| 原因                 | 例子                                                      | 对策                                                                                              |
| ------------------ | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **指针别名（aliasing）** | `void f(float* a, float* b, int n)`：编译器不知道 `a`、`b` 是否重叠 | 加 `restrict`（C）/ `__restrict`（C++），告诉编译器不重叠                                                     |
| **循环携带依赖**         | `a[i] = a[i-1] + 1`：每次迭代依赖上一次的结果                        | 改写算法，或使用并行前缀等方法                                                                                 |
| **浮点归约**           | `sum += a[i]`（float）                                    | 加 `-fassociative-math`（或 `-ffast-math`），或手工使用多累加器，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》 |
| **循环次数不可知**        | `while (p->next)` 类的链表遍历                                | 改成数组，使用已知上界的 `for`                                                                              |
| **函数调用**           | 循环里调用未内联的函数                                             | 内联函数；或使用有向量版本的数学函数（`-ffast-math`、`-mveclibabi`、SVML、libmvec）                                    |
| **复杂控制流 / 提前退出**   | 循环中途 `break`、`return`                                   | 拆分循环；用掩码方式表达                                                                                    |
| **非连续访问（步长不为 1）**  | `a[2*i]`、AoS 结构体字段                                      | 改用 SoA 布局，使访问连续，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》                                  |
| **间接寻址**           | `a[idx[i]]`                                             | 可用 gather 指令，但收益有限，见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》                             |
| **数据类型混合**         | `int` 与 `double` 混用，位宽不同                                | 统一类型，避免频繁转换                                                                                     |

表中三列：「原因」是阻碍因素，「例子」是代码形态，「对策」是改写方式。用向量化报告可以直接看到编译器给出的具体原因。

### 指针别名示例

``` c
// 编译器必须假设 a 与 b 可能重叠，向量化不安全
void add(float* a, const float* b, int n) {
    for (int i = 0; i < n; i++) a[i] += b[i];
}

// 告诉编译器不重叠，可以向量化
void add(float* __restrict a, const float* __restrict b, int n) {
    for (int i = 0; i < n; i++) a[i] += b[i];
}
```

## 为什么浮点求和默认不向量化

向量化求和等于**改变了加法的顺序**（先分别累加 8 个通道，再合并），而浮点加法不满足结合律：

$$ (a + b) + c ;\\ne; a + (b + c) \\quad (\\text{浮点}) $$

其中 $a, b, c$
是浮点数；由于每步都会舍入，不同加法顺序会得到略有差别的结果，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。编译器默认遵守
C 标准的顺序语义，所以**不会自动向量化浮点归约**，除非你允许它重排：

| 方式                                                        | 说明                                           |
| --------------------------------------------------------- | -------------------------------------------- |
| `-ffast-math`                                             | 放开很多 IEEE 限制（包括结合律、忽略 NaN/Inf 等），**影响面广，慎用** |
| `-fassociative-math -fno-signed-zeros -fno-trapping-math` | 只放开必要的几项                                     |
| `#pragma omp simd reduction(+:sum)`                       | 局部声明这个循环允许重排，其他代码不受影响                        |

表中两列：「方式」是手段，「说明」是影响范围。

## 用指令提示编译器

``` c
// OpenMP SIMD：声明这个循环可以安全向量化
#pragma omp simd
for (int i = 0; i < n; i++) c[i] = a[i] + b[i];

// 带归约
#pragma omp simd reduction(+:sum)
for (int i = 0; i < n; i++) sum += a[i];

// 指定对齐，帮助生成对齐访问
#pragma omp simd aligned(a, b, c : 32)
for (int i = 0; i < n; i++) c[i] = a[i] + b[i];
```

``` c
// GCC 专用：声明没有循环携带依赖
#pragma GCC ivdep
for (int i = 0; i < n; i++) a[idx[i]] = b[i];
```

  - 编译时需要加 `-fopenmp-simd`（只启用 SIMD 指令，不引入线程运行库）或 `-fopenmp`。
  - `#pragma omp simd` 是**对编译器的承诺**，如果循环其实有依赖，结果会出错，编译器不会检查。
  - 并行计算方面的更多内容见 [OpenMP
    SIMD](https://junxnone.github.io/opt/#/0025_PARA_OpenMP_SIMD)。

## 数据布局的影响

自动向量化高度依赖**内存布局**。**结构体数组（AoS）** 会让同一字段在内存中不连续：

``` c
struct P { float x, y, z; };
P pts[N];
for (int i = 0; i < N; i++) sum += pts[i].x;      // 步长 12 字节，难以向量化

struct Ps { float x[N], y[N], z[N]; };            // 数组结构体（SoA）
Ps pts;
for (int i = 0; i < N; i++) sum += pts.x[i];      // 连续访问，易于向量化
```

改成 **SoA** 后，同一字段连续存放，既方便向量加载，也提高缓存行利用率，见《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》。

## 如何确认真的向量化了

1.  看**编译报告**（`-fopt-info-vec-optimized` / `-Rpass=loop-vectorize`）。
2.  看**汇编**：热点循环里出现 `vaddps`、`vfmadd231ps`、`ymm`/`zmm` 寄存器，说明向量化；只有
    `addss` 的是标量，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。可以用 [Compiler
    Explorer](/0253_Tools_CompilerExplorer) 对比不同选项的结果。
3.  看**性能计数器**：向量指令占比、IPC、内存带宽，见《[PMU](/0243_Hardware_PMUs)》。
4.  **对比测量**：加 `-fno-tree-vectorize` 关闭向量化，比较运行时间。

## 自动向量化的局限

  - 只能处理**规整的模式**；复杂算法（压缩、字符串解析、位操作技巧）往往需要手写
    intrinsics，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》。
  - 不同编译器、不同版本的行为差异大，**升级编译器可能让某个循环突然不再向量化**，关键热点最好有性能回归测试。
  - 访存受限的循环（如
    SAXPY）向量化后收益有限，瓶颈在内存带宽，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## Reference

  - [Automatic vectorization -
    Wikipedia](https://en.wikipedia.org/wiki/Automatic_vectorization)
  - [GCC
    Auto-vectorization](https://gcc.gnu.org/projects/tree-ssa/vectorization.html)
  - [LLVM Auto-Vectorization](https://llvm.org/docs/Vectorizers.html)
  - [Compiler Explorer](https://godbolt.org/)
