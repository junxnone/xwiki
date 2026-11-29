-----

| Title     | Hardware SIMD AVX AVX2FMA                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:53:57Z`                               |
| Updated @ | `2026-11-29T11:53:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/381) |

-----

# AVX2 与 FMA

**AVX（Advanced Vector Extensions）** 把 SIMD 寄存器从 128 位扩展到 **256
位**；**AVX2** 把整数运算也扩展到 256 位并增加了 gather、排列等指令；**FMA（Fused
Multiply-Add，融合乘加）** 则让一条指令同时完成乘法和加法。这三者合在一起，是目前**几乎所有现代 x86 桌面和服务器 CPU
都支持的"主力"向量指令集**（2013 年的 Haswell 之后的 Intel CPU、2015 年之后的 AMD CPU 起）。AVX
的 intrinsics
函数分类见《[AVX](/0009_Hardware_SIMD_AVX)》，更宽的版本见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

## 三者的关系

| 扩展   | 首次出现               | 带来的主要能力                                   |
| ---- | ------------------ | ----------------------------------------- |
| AVX  | 2011（Sandy Bridge） | 256 位**浮点**向量（`YMM`），三操作数 VEX 编码          |
| AVX2 | 2013（Haswell）      | 256 位**整数**向量；`gather`（离散加载）；更多洗牌与排列；可变移位 |
| FMA3 | 2013（Haswell）      | 融合乘加 `a*b+c`，一条指令两次浮点运算，**单次舍入**          |

表中三列：「扩展」是名称，「首次出现」是第一代支持的 CPU，「主要能力」是新增特性。FMA 和 AVX2 通常一起出现，使用时用
`-mavx2 -mfma` 两个选项。

## 256 位寄存器

``` mermaid
flowchart TB
    subgraph YMM0["YMM0（256 位）"]
        direction LR
        subgraph H["高 128 位"]
            h["YMM0[255:128]"]
        end
        subgraph L["低 128 位 = XMM0"]
            l["XMM0 = YMM0[127:0]"]
        end
    end
```

图中：

  - `YMM0` 是 256 位寄存器，**它的低 128 位就是原来的 `XMM0`**，高 128 位是 AVX 新增的部分。
  - 因此用 AVX 编码的 128 位指令（如 `vaddps xmm0, xmm1, xmm2`）会把结果的高 128
    位**清零**，避免与旧 SSE 指令混用时的状态依赖。

每个 256 位寄存器可以装的元素：

| 元素类型                         | 元素数             | C 类型      | 后缀                                   |
| ---------------------------- | --------------- | --------- | ------------------------------------ |
| float（32 位）                  | 8               | `__m256`  | `ps`                                 |
| double（64 位）                 | 4               | `__m256d` | `pd`                                 |
| int8 / int16 / int32 / int64 | 32 / 16 / 8 / 4 | `__m256i` | `epi8` / `epi16` / `epi32` / `epi64` |

表中四列：「元素类型」是数据类型，「元素数」是 $256 \\div$ 位宽，「C 类型」「后缀」用于
intrinsics，见《[AVX](/0009_Hardware_SIMD_AVX)》。

## VEX 编码与三操作数

SSE 指令是**两操作数**形式，`addps xmm0, xmm1` 表示 `xmm0 = xmm0 +
xmm1`，**结果覆盖源**，需要保留原值时要多一条 `movaps` 复制。AVX 的 VEX
编码引入**三操作数**形式：

``` asm
; SSE：需要保留 xmm0 的原值就要先复制
movaps  xmm2, xmm0
addps   xmm2, xmm1        ; xmm2 = xmm0 + xmm1

; AVX：一条指令，不破坏源操作数
vaddps  ymm2, ymm0, ymm1  ; ymm2 = ymm0 + ymm1
```

这减少了寄存器复制指令，使代码更紧凑、执行更快。

## FMA：融合乘加

FMA 计算 $a \\times b + c$，**中间乘积不舍入，只在最终结果舍入一次**：

$$ \\text{fma}(a, b, c) = \\text{round}\\bigl(a \\times b + c\\bigr) $$

其中：

  - $a, b$：两个乘数
  - $c$：加数
  - $\\text{round}(\\cdot)$：IEEE 754 舍入到目标精度；FMA 只舍入一次，而 "先乘再加"
    要舍入两次：$\\text{round}\\bigl(\\text{round}(a \\times b) +
    c\\bigr)$

FMA 带来两个好处：

| 好处 | 说明                                                                        |
| -- | ------------------------------------------------------------------------- |
| 性能 | 一条指令完成**两次**浮点运算（一次乘、一次加），峰值 FLOPS 翻倍，见《[执行端口](/0362_Hardware_CPU_Ports)》 |
| 精度 | 少一次舍入，结果通常更准确；也是实现 `fma()`、高精度累加的基础                                       |

表中两列：「好处」是方面，「说明」是内容。**注意**：启用 FMA 后同一段代码的数值结果可能与不用 FMA
时有细微差异，因为舍入次数变了，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。

FMA3 有三种变体，区别在于哪个操作数被结果覆盖：

| 指令后缀          | 计算                                                              | 结果存放位置            |
| ------------- | --------------------------------------------------------------- | ----------------- |
| `vfmadd132ps` | $\\text{dst} = \\text{dst} \\times \\text{src3} + \\text{src2}$ | 第一个操作数            |
| `vfmadd213ps` | $\\text{dst} = \\text{src2} \\times \\text{dst} + \\text{src3}$ | 第一个操作数            |
| `vfmadd231ps` | $\\text{dst} = \\text{src2} \\times \\text{src3} + \\text{dst}$ | 第一个操作数，**最适合做累加** |

表中三列：「指令后缀」是数字顺序，「计算」是语义，「结果存放位置」都是第一个操作数。写 intrinsics 时用
`_mm256_fmadd_ps(a, b, c)` 即可，编译器会选择合适的变体。

## 峰值性能

一个核心的单精度峰值 FLOPS：

$$ \\text{FLOPS}*{\\text{peak}} = f \\times N*{\\text{FMA}} \\times L
\\times 2 $$

其中：

  - $f$：运行频率
  - $N\_{\\text{FMA}}$：每周期可以发射的 FMA 指令数（现代核心通常为 2）
  - $L$：每个向量寄存器的元素数（256 位 float 为 8）
  - $2$：每次 FMA 算 2 次运算（乘 + 加）

例如 3.5 GHz、2 个 FMA 端口、AVX2 FP32：$3.5 \\times 2 \\times 8 \\times 2 =
112$ GFLOPS/核心。**要打满峰值，需要同时有足够多的独立 FMA 在途**：延迟约 4 周期、每周期 2 条，所以至少需要 8
个独立的累加器，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

## AVX2 新增的整数与数据搬运能力

| 能力        | 指令示例                            | 作用                     |
| --------- | ------------------------------- | ---------------------- |
| 256 位整数运算 | `vpaddd`、`vpmulld`、`vpmaddwd`   | 整数加减乘                  |
| gather    | `vpgatherdd`、`vgatherdps`       | 按一组索引从内存离散加载，实现"查表"向量化 |
| 跨通道排列     | `vpermd`、`vpermps`、`vperm2i128` | 在 256 位范围内任意排列元素       |
| 可变移位      | `vpsllvd`、`vpsrlvd`             | 每个元素按各自的位数移位           |
| 宽广播       | `vpbroadcastd`                  | 把一个元素复制到整个寄存器          |

表中三列：「能力」是类别，「指令示例」是代表指令，「作用」是用途。

**gather 注意**：`gather`
虽然方便，但在不少核心上**性能不及连续加载**，每个元素仍可能是一次独立的访存，不规则访问的瓶颈在内存系统，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## 一个例子：SAXPY

计算 $y\_i = a x\_i + y\_i$：

``` c
#include <immintrin.h>

void saxpy_avx2(float a, const float* x, float* y, int n) {
    __m256 va = _mm256_set1_ps(a);                    // 把 a 复制到 8 个元素
    int i = 0;
    for (; i + 8 <= n; i += 8) {                      // 每次 8 个 float
        __m256 vx = _mm256_loadu_ps(x + i);
        __m256 vy = _mm256_loadu_ps(y + i);
        vy = _mm256_fmadd_ps(va, vx, vy);             // y = a*x + y，一条 FMA
        _mm256_storeu_ps(y + i, vy);
    }
    for (; i < n; i++) y[i] = a * x[i] + y[i];        // 尾部
}
```

编译：

``` bash
gcc -O3 -mavx2 -mfma saxpy.c -o saxpy
# 或使用 -march=haswell / -march=native
```

SAXPY 每个元素读 2 个、写 1 个、做 2 次运算，**算术强度很低，大数组时会受内存带宽限制**，不会跑到 FMA
的峰值，这是向量化的常见现象。

## SSE 与 AVX 混用的性能陷阱

在部分 Intel 微架构上，**混用非 VEX 编码的 SSE 指令和 AVX 的 256 位指令**，会因为 `YMM` 高 128
位的状态保存导致额外的转换开销（SSE/AVX transition penalty）。解决办法：

  - 在 AVX 代码执行完、调用可能使用 SSE 的外部代码之前，执行 **`_mm256_zeroupper()`**（对应指令
    `vzeroupper`），清空 `YMM` 的高 128 位。编译器通常会自动插入。
  - 统一用 VEX 编码编译整个程序（`-mavx` 或 `-mavx2` 会让编译器为所有 SSE 操作也使用 VEX 编码）。

## 频率与功耗

256 位 AVX2 重指令密度高、功耗大，在部分处理器上可能触发较低的**AVX 频率**（比普通指令的睿频低），详见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》。较新的架构这一影响已明显减小。

## 判断是否支持与编译

``` bash
grep -o -w -E 'avx|avx2|fma' /proc/cpuinfo | sort -u     # 检查 CPU 是否支持
gcc -mavx2 -mfma ...                                      # 编译选项
```

  - 运行时检测与分发见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。
  - 编译器自动向量化见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》。
  - 完整的编译选项与例子见《[AVX 编译](/0150_Hardware_SIMD_AVX_CodeCompile)》。

## Reference

  - [Advanced Vector Extensions -
    Wikipedia](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions)
  - [FMA instruction set -
    Wikipedia](https://en.wikipedia.org/wiki/FMA_instruction_set)
  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - Intel 64 and IA-32 Architectures Optimization Reference Manual
