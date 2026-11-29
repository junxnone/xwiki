-----

| Title     | Hardware SIMD SSE                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:53:54Z`                               |
| Updated @ | `2026-11-29T11:53:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/380) |

-----

# SSE

**SSE（Streaming SIMD Extensions，流式 SIMD 扩展）** 是 Intel 在 1999 年随 Pentium
III 引入的 128 位 SIMD 指令集扩展，是 x86 向量化的起点。**在 x86-64 平台上，SSE2 是浮点运算的基础**：64
位程序默认用 SSE/SSE2 指令做标量浮点计算，这就是为什么任何 x86-64 CPU 都支持 SSE2。SIMD
的基本原理见《[SIMD 概览](/0007_Hardware_SIMD)》《[SIMD
原理](/0008_Hardware_SIMD_原理)》。

## 基本思想

SSE 引入了 **128 位的 XMM 寄存器**，一个寄存器可以同时装多个数据，一条指令对所有元素同时运算：

``` mermaid
flowchart LR
    subgraph A["XMM0 (a)"]
        a0["a0"] --- a1["a1"] --- a2["a2"] --- a3["a3"]
    end
    subgraph B["XMM1 (b)"]
        b0["b0"] --- b1["b1"] --- b2["b2"] --- b3["b3"]
    end
    subgraph C["ADDPS XMM0, XMM1 → XMM0"]
        c0["a0+b0"] --- c1["a1+b1"] --- c2["a2+b2"] --- c3["a3+b3"]
    end
    A --> C
    B --> C
```

图中：

  - 上方两行分别是装有 4 个单精度浮点数（每个 32 位，共 128 位）的寄存器 `XMM0` 和 `XMM1`。
  - `ADDPS`（Add Packed Single）一条指令同时完成 4 个加法，结果放回 `XMM0`，下方的 4
    个格子是对应位置的和。
  - 同样的 128 位寄存器也可以装 2 个 `double`、4 个 `int32`、8 个 `int16` 或 16 个
    `int8`，对应不同的指令后缀。

## 寄存器与数据类型

| 寄存器           | 位宽  | 数量 | 说明                                 |
| ------------- | --- | -- | ---------------------------------- |
| XMM0 \~ XMM7  | 128 | 8  | 32 位模式可用                           |
| XMM0 \~ XMM15 | 128 | 16 | x86-64 模式可用                        |
| MXCSR         | 32  | 1  | SSE 控制/状态寄存器，包含舍入模式、异常掩码、FTZ/DAZ 位 |

表中各列：「寄存器」是名称，「位宽」「数量」是规格，「说明」是用途。MXCSR 里的 FTZ/DAZ
控制非规格化数的处理，见《[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding)》。

128 位寄存器可以装的元素：

| 元素类型                         | 每寄存器元素数        | C 类型      | 后缀                                   |
| ---------------------------- | -------------- | --------- | ------------------------------------ |
| float（32 位）                  | 4              | `__m128`  | `ps`（packed）/ `ss`（scalar）           |
| double（64 位）                 | 2              | `__m128d` | `pd` / `sd`                          |
| int8 / int16 / int32 / int64 | 16 / 8 / 4 / 2 | `__m128i` | `epi8` / `epi16` / `epi32` / `epi64` |

表中四列：「元素类型」是数据，「每寄存器元素数」是 $128 \\div$ 位宽，「C 类型」是编译器内建类型，「后缀」是 intrinsic
名称里的类型标记，命名规则见《[AVX](/0009_Hardware_SIMD_AVX)》。

## SSE 家族的演进

| 扩展     | 年份（首次出现）          | 主要内容                                |
| ------ | ----------------- | ----------------------------------- |
| MMX    | 1996              | 64 位整数 SIMD，复用浮点寄存器，现已被取代           |
| SSE    | 1999（Pentium III） | 128 位**单精度浮点**向量                    |
| SSE2   | 2001（Pentium 4）   | **双精度浮点**与全部整数类型；x86-64 的浮点基础       |
| SSE3   | 2004              | 水平加减、`LDDQU` 等                      |
| SSSE3  | 2006              | 字节洗牌 `PSHUFB`、绝对值、水平加               |
| SSE4.1 | 2007              | 点积 `DPPS`、混合 `BLEND`、整数最小最大、`ROUND` |
| SSE4.2 | 2008              | 字符串比较、`CRC32`、`POPCNT`              |

表中三列：「扩展」是名称，「年份」是首次出现的 CPU，「主要内容」是新增能力。后续的 AVX 将位宽扩展到 256 位，见《[AVX2 与
FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》。

## 标量指令与向量指令

SSE 同时提供**标量**（`ss`/`sd`，只处理最低的一个元素）和**打包**（`ps`/`pd`，处理所有元素）两种形式：

| 指令                 | 含义                          |
| ------------------ | --------------------------- |
| `addss xmm0, xmm1` | 只计算最低 32 位的 float 加法，高位保持不变 |
| `addps xmm0, xmm1` | 4 个 float 同时相加              |
| `addsd` / `addpd`  | double 的标量 / 打包版本           |

表中两列：「指令」是写法，「含义」是行为。**x86-64 的 C/C++ 代码即使不做向量化，`float`/`double` 运算也是用
`addss`/`addsd` 等 SSE
标量指令**，这也是《[汇编入门](/0357_Hardware_CPU_Assembly)》中看到汇编里出现
`xmm` 寄存器的原因。

## 一个例子：数组相加

``` c
#include <xmmintrin.h>     // SSE
#include <emmintrin.h>     // SSE2

void add_arrays(const float* a, const float* b, float* c, int n) {
    int i = 0;
    for (; i + 4 <= n; i += 4) {                  // 每次处理 4 个 float
        __m128 va = _mm_loadu_ps(a + i);          // 加载 4 个 float（不要求对齐）
        __m128 vb = _mm_loadu_ps(b + i);
        __m128 vc = _mm_add_ps(va, vb);           // 4 个加法一条指令
        _mm_storeu_ps(c + i, vc);                 // 存回内存
    }
    for (; i < n; i++) c[i] = a[i] + b[i];        // 处理剩余的尾部元素
}
```

要点：

  - `_mm_loadu_ps` 是**不要求对齐**的加载；`_mm_load_ps` 要求地址 16 字节对齐，否则触发异常。
  - **尾部处理**：元素个数不是 4 的倍数时，剩余部分需要用标量循环或掩码处理。
  - 理想情况下，这个循环的计算部分比标量版本快 4
    倍，但实际受内存带宽影响，大数组时可能受限于带宽，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - 更完整的写法与注意事项见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》。

## 对齐

  - SSE 的 128 位访存，指令分**对齐版（`movaps`）**和**不对齐版（`movups`）**。
  - 对齐版地址必须是 16 的倍数，否则 `#GP` 异常；不对齐版没有此要求。
  - 较新的 CPU
    上，**不对齐加载在地址恰好对齐时没有额外开销**，所以现代代码常直接用不对齐版；但跨缓存行的访问仍有代价，见《[Cache
    Line](/0369_Hardware_CPU_Cache_Line)》。

<!-- end list -->

``` c
alignas(16) float buf[1024];                 // C++11 / C11
float* p = (float*)_mm_malloc(4096, 16);     // 按 16 字节对齐分配
_mm_free(p);
```

## 使用 SSE 的方式

| 方式         | 说明                                                                           |
| ---------- | ---------------------------------------------------------------------------- |
| 编译器自动向量化   | x86-64 默认已启用 SSE2，`-O3` 会自动生成 SSE 指令，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》 |
| Intrinsics | 用 `_mm_*` 函数手工编写，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》             |
| 汇编         | 直接写 `addps` 等指令，很少使用                                                         |
| 库          | 使用 BLAS、oneDNN、SIMD 封装库等，见 [BLAS](/0179_X_BLAS)                              |

表中两列：「方式」是手段，「说明」是做法。

编译选项：

``` bash
gcc -O2 -msse4.2 foo.c        # 允许使用 SSE4.2 指令（x86-64 默认已含 SSE2）
gcc -O2 -march=native foo.c   # 允许使用本机支持的全部扩展
```

## 与 Arm NEON 的对应

Arm 的 128 位 SIMD 扩展叫 **NEON**，与 SSE 定位相同：128
位寄存器（`V0~V31`），同样支持整数和浮点的打包运算，在手机和
Apple Silicon 上广泛使用。指令集的对比见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》。

## 在今天还需要关心 SSE 吗

  - **兼容性基线**：需要支持很老的机器，或者只想要"所有 x86-64 都能跑"的二进制，用 SSE2 作为基线。
  - **窄向量场景**：128 位的宽度对小数据、4 元素向量（如 RGBA 颜色、3D 坐标）正合适。
  - **更宽的扩展**：对大数组计算，应使用 AVX2/AVX-512，见《[AVX2 与
    FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

## Reference

  - [Streaming SIMD Extensions -
    Wikipedia](https://en.wikipedia.org/wiki/Streaming_SIMD_Extensions)
  - [Intel Intrinsics
    Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)
  - [SSE2 - Wikipedia](https://en.wikipedia.org/wiki/SSE2)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    1
