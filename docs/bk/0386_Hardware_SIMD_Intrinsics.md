-----

| Title     | Hardware SIMD Intrinsics                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:15Z`                               |
| Updated @ | `2026-11-29T11:54:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/386) |

-----

# intrinsics

**Intrinsics（内建函数）** 是编译器提供的、**与 SIMD 指令一一对应的 C/C++
函数**。用它们可以不写汇编就精确控制使用哪条向量指令，同时仍由编译器负责寄存器分配、指令调度和优化。当自动向量化（见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》）不够理想时，intrinsics
是最常用的手工向量化方式。函数命名规则与完整的函数分类见《[AVX](/0009_Hardware_SIMD_AVX)》，本文是**入门使用指南**。

## 基本使用流程

``` mermaid
flowchart LR
    A["1 包含头文件<br/>immintrin.h"] --> B["2 选择向量类型<br/>__m128 / __m256 / __m512"]
    B --> C["3 加载数据<br/>_mm*_loadu_*"]
    C --> D["4 向量运算<br/>_mm*_add_* / _fmadd_*"]
    D --> E["5 存回数据<br/>_mm*_storeu_*"]
    E --> F["6 处理尾部元素"]
    F --> G["7 编译时打开对应指令集<br/>-mavx2 -mfma 等"]
```

图中：

  - 步骤 1\~5 是典型的向量化循环骨架：**加载 → 运算 → 存储**。
  - 步骤 6：元素个数通常不是向量宽度的整数倍，**尾部要单独处理**（标量循环或掩码）。
  - 步骤 7：编译器默认只用基线指令集，**必须用选项告诉它可以使用哪些扩展**，否则 intrinsics 无法编译或被拒绝。

## 头文件与类型

| 头文件                               | 包含内容                                                                  |
| --------------------------------- | --------------------------------------------------------------------- |
| `<immintrin.h>`                   | **推荐**，包含所有 x86 SIMD 扩展（SSE \~ AVX-512、AMX 等）                         |
| `<xmmintrin.h>` / `<emmintrin.h>` | 仅 SSE / SSE2                                                          |
| `<arm_neon.h>`                    | Arm NEON intrinsics（另一套体系，见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》） |

| 类型                               | 位宽    | 内容                                                       |
| -------------------------------- | ----- | -------------------------------------------------------- |
| `__m128` / `__m128d` / `__m128i` | 128   | 4 个 float / 2 个 double / 整数                              |
| `__m256` / `__m256d` / `__m256i` | 256   | 8 个 float / 4 个 double / 整数                              |
| `__m512` / `__m512d` / `__m512i` | 512   | 16 个 float / 8 个 double / 整数                             |
| `__mmask16` 等                    | 8\~64 | AVX-512 的掩码，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》 |

两张表分别列出头文件和向量类型。**整数向量统一用
`__m*i`，元素宽度由具体函数（`epi8`/`epi16`/`epi32`/`epi64`）决定**，不是类型的一部分。

## 一个完整例子：向量求和

``` c
#include <immintrin.h>
#include <stddef.h>

float sum_avx2(const float* a, size_t n) {
    __m256 acc0 = _mm256_setzero_ps();                // 两个累加器，隐藏加法延迟
    __m256 acc1 = _mm256_setzero_ps();
    size_t i = 0;
    for (; i + 16 <= n; i += 16) {                    // 每次循环 16 个 float
        acc0 = _mm256_add_ps(acc0, _mm256_loadu_ps(a + i));
        acc1 = _mm256_add_ps(acc1, _mm256_loadu_ps(a + i + 8));
    }
    acc0 = _mm256_add_ps(acc0, acc1);                 // 合并两个累加器

    // 水平求和：把 8 个 float 加成 1 个
    __m128 lo  = _mm256_castps256_ps128(acc0);
    __m128 hi  = _mm256_extractf128_ps(acc0, 1);
    __m128 s   = _mm_add_ps(lo, hi);                  // 8 → 4
    s = _mm_hadd_ps(s, s);                            // 4 → 2
    s = _mm_hadd_ps(s, s);                            // 2 → 1
    float r = _mm_cvtss_f32(s);

    for (; i < n; i++) r += a[i];                     // 尾部标量处理
    return r;
}
```

分析：

  - **两个累加器**：每条 `_mm256_add_ps` 有约 4
    周期延迟，只有一个累加器会被依赖链卡住，使用多个独立累加器才能让乱序核心并行执行，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。
  - **水平求和**（把向量内的元素加起来）开销相对大，应该放在循环**外面**，每个向量只在最后做一次。
  - **浮点加法的顺序改变了**，结果与顺序累加会有微小差异，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。

## 对齐与加载

| 函数                                                       | 要求                | 说明                                                                           |
| -------------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------- |
| `_mm256_loadu_ps`                                        | 无对齐要求             | **默认首选**；地址恰好对齐时在现代 CPU 上没有额外开销                                              |
| `_mm256_load_ps`                                         | 地址必须 32 字节对齐，否则崩溃 | 确定对齐时使用                                                                      |
| `_mm256_maskload_ps` / AVX-512 的 `_mm512_maskz_loadu_ps` | 按掩码只加载部分元素        | 处理尾部，避免越界读                                                                   |
| `_mm256_stream_ps`                                       | 对齐                | 非临时写，绕过缓存，适合不再读取的大块输出，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |

表中三列：「函数」是名称，「要求」是对齐条件，「说明」是用途。对齐分配可以用
`_mm_malloc(size, 32)`、`aligned_alloc` 或 C++ 的
`alignas(32)`，还要考虑缓存行边界，见《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》。

## 处理尾部元素

| 方法                | 说明                              |
| ----------------- | ------------------------------- |
| 标量循环              | 最简单，最后不足一个向量的元素逐个处理             |
| 掩码（AVX-512 / SVE） | 用掩码一次处理剩余元素，**无需单独的标量循环**       |
| 填充数组              | 把数组长度向上填充到向量宽度的倍数，直接处理          |
| 重叠处理              | 最后一个向量与前一个向量重叠，适合"结果可重复计算"的幂等操作 |

表中两列：「方法」是策略，「说明」是做法。

## 编译选项

``` bash
gcc -O2 -msse4.2 foo.c            # SSE4.2
gcc -O2 -mavx2 -mfma foo.c        # AVX2 + FMA
gcc -O2 -mavx512f -mavx512bw foo.c
gcc -O2 -march=native foo.c       # 本机支持的所有扩展（可执行文件将不能在更老的 CPU 上运行）
```

## 可移植性与运行时分发

直接使用 `-mavx2` 编译的程序在不支持 AVX2 的 CPU 上会崩溃（非法指令）。常见的处理方式：

| 方式      | 说明                                                                                                  |
| ------- | --------------------------------------------------------------------------------------------------- |
| 函数级目标属性 | `__attribute__((target("avx2,fma")))` 只让某个函数使用该指令集                                                  |
| 函数多版本   | `__attribute__((target_clones("avx2","default")))` 由编译器生成多个版本，运行时自动选择                               |
| 手工分发    | 用 `__builtin_cpu_supports("avx2")` 或 cpuid 判断后调用不同实现，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》 |
| 动态库     | 为不同指令集各编一个库，运行时按 CPU 加载                                                                             |

表中两列：「方式」是手段，「说明」是做法。

``` c
__attribute__((target("avx2,fma")))
static void saxpy_avx2(float a, const float* x, float* y, int n) { /* ... */ }

static void saxpy_scalar(float a, const float* x, float* y, int n) { /* ... */ }

void saxpy(float a, const float* x, float* y, int n) {
    if (__builtin_cpu_supports("avx2") && __builtin_cpu_supports("fma"))
        saxpy_avx2(a, x, y, n);
    else
        saxpy_scalar(a, x, y, n);
}
```

## 跨平台的 SIMD 封装库

手写 intrinsics 只适用于特定指令集。希望一份代码在 x86 和 Arm 上都能高效运行，可以使用封装库：

| 库                                             | 特点                                                                                                 |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| Google Highway                                | 可移植、运行时自动分发，支持 x86、Arm、RISC-V 等                                                                    |
| xsimd                                         | C++ 模板封装，常用于数值库                                                                                    |
| SIMDe                                         | 把 x86 intrinsics 在其他平台上实现                                                                          |
| `std::simd`（C++26）/ `std::experimental::simd` | 标准库的 SIMD 抽象                                                                                       |
| OpenMP SIMD                                   | 用 `#pragma omp simd` 提示编译器，见 [OpenMP SIMD](https://junxnone.github.io/opt/#/0025_PARA_OpenMP_SIMD) |

表中两列：「库」是名称，「特点」是定位。

## 常见陷阱

| 陷阱                  | 说明                                                                      |
| ------------------- | ----------------------------------------------------------------------- |
| 未对齐地址用了对齐加载         | 运行时崩溃，改用 `loadu` 或保证对齐                                                  |
| 越界读写                | 向量加载/存储一次读写整块，尾部可能越界，需用掩码或尾循环                                           |
| SSE 与 AVX 混用        | 可能产生状态切换的性能惩罚，见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》          |
| 假设编译器会优化 intrinsics | 编译器可能重排、合并，但也可能生成次优代码，**要看汇编确认**，见《[汇编入门](/0357_Hardware_CPU_Assembly)》 |
| 忘记打开编译选项            | 编译报错 "target specific option mismatch"                                  |
| 浮点结果与标量不完全一致        | 求和顺序、FMA 都会改变舍入                                                         |

表中两列：「陷阱」是问题，「说明」是原因与对策。

## 查询与调试工具

  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)：按指令集、类别搜索函数，给出对应指令、延迟和吞吐。
  - [Compiler
    Explorer](/0253_Tools_CompilerExplorer)：查看编译后的汇编，确认生成了预期的指令。
  - 性能分析时看端口和吞吐：见《[执行端口](/0362_Hardware_CPU_Ports)》。

## Reference

  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - [Google Highway](https://github.com/google/highway)
  - [xsimd - GitHub](https://github.com/xtensor-stack/xsimd)
  - [GCC: x86 Built-in
    Functions](https://gcc.gnu.org/onlinedocs/gcc/x86-Built-in-Functions.html)
