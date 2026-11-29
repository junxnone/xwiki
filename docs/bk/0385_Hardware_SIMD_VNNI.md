-----

| Title     | Hardware SIMD VNNI                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:11Z`                               |
| Updated @ | `2026-11-29T11:54:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/385) |

-----

# VNNI

**VNNI（Vector Neural Network Instructions，向量神经网络指令）** 是针对 **INT8 / INT16
点积累加**设计的 SIMD 指令。深度学习量化推理的核心运算是"8 位整数相乘、累加到 32 位整数"，VNNI 把原来需要 **3
条指令**的序列压缩成 **1 条**，显著提高 INT8 推理的吞吐。量化的原理见《[INT8
与量化](/0353_Hardware_Precision_INT8)》，更强的矩阵版本见《[AMX](/0384_Hardware_SIMD_AMX)》。

## 核心运算

VNNI 的基本动作是：把每个 32 位通道里的 **4 个 8 位乘积**加起来，再累加到 32 位累加器中：

$$ \\text{acc}*i ;\\leftarrow; \\text{acc}*i + \\sum*{k=0}^{3} a*{4i+k}
\\times b\_{4i+k} $$

其中：

  - $\\text{acc}\_i$：第 $i$ 个 32 位通道的累加器（INT32）
  - $a\_{4i+k}$：第一个输入向量里的 8 位元素（`VPDPBUSD` 中为**无符号**数 `u8`）
  - $b\_{4i+k}$：第二个输入向量里的 8 位元素（`VPDPBUSD` 中为**有符号**数 `s8`）
  - $k$：同一个 32 位通道内 4 个字节的编号，所以每个通道一次做 4 个乘加
  - 乘积先扩展到 16/32 位，再累加，**不会在 8 位或 16 位上溢出**

<!-- end list -->

``` mermaid
flowchart LR
    subgraph LANE["一个 32 位通道（共 4 字节）"]
        direction TB
        a["a0 a1 a2 a3 (u8)"]
        b["b0 b1 b2 b3 (s8)"]
        a --- P["×4 乘积"]
        b --- P
        P --> S["求和 Σ"]
    end
    S --> ADD["+ acc (INT32)"]
    ADD --> R["acc' (INT32)"]
```

图中：

  - 一个 32 位通道包含 4 个 `u8` 和 4 个 `s8`，对应相乘得到 4 个乘积，求和得到一个值。
  - 求和结果与 INT32 累加器相加，写回累加器。
  - 一条 512 位的 `VPDPBUSD` 有 16 个这样的通道，**一次做 64 个乘加（128 次运算）**；256 位版本做 32
    个乘加。

## 为什么需要 VNNI：没有它时怎么做

在 AVX2 / AVX-512（无 VNNI）中，INT8 点积需要三步：

| 步骤 | 指令           | 作用                                          |
| -- | ------------ | ------------------------------------------- |
| 1  | `VPMADDUBSW` | `u8 × s8` 相乘，相邻两个乘积相加，得到 **INT16**（会**饱和**） |
| 2  | `VPMADDWD`   | 与全 1 的向量做 `s16 × s16`，相邻两项相加，扩展成 **INT32**  |
| 3  | `VPADDD`     | 累加到 INT32 累加器                               |

表中三列：「步骤」是顺序，「指令」是助记符，「作用」是该步所做的事。VNNI 的 `VPDPBUSD` 一条指令完成这三步。

这带来两点好处：

  - **指令数减少约 3 倍**，吞吐提升明显。
  - **避免饱和**：旧序列中间一步用 16 位，`u8 × s8` 两个乘积之和可能超过 16 位范围，被**饱和截断**，造成 INT8
    推理的精度问题；VNNI 的非饱和版本 `VPDPBUSD` 直接累加到 32 位，不会发生这个问题。VNNI 还提供饱和版本
    `VPDPBUSDS`，需要时使用。

## 指令一览

| 指令                       | 输入                | 累加    | 说明                         |
| ------------------------ | ----------------- | ----- | -------------------------- |
| `VPDPBUSD` / `VPDPBUSDS` | `u8` × `s8`       | INT32 | 每通道 4 个 8 位乘加（`S` 后缀是饱和版本） |
| `VPDPWSSD` / `VPDPWSSDS` | `s16` × `s16`     | INT32 | 每通道 2 个 16 位乘加             |
| `VPDPBSSD`、`VPDPBUUD` 等  | `s8×s8`、`u8×u8` 等 | INT32 | 更多符号组合，来自 AVX-VNNI-INT8 扩展 |

表中四列：「指令」是名称，「输入」是两个输入的类型（`u` 无符号、`s` 有符号），「累加」是累加器类型，「说明」是行为。

## 几个版本

| 名称                      | 向量宽度            | 编码   | 首次出现                             | 说明                                              |
| ----------------------- | --------------- | ---- | -------------------------------- | ----------------------------------------------- |
| AVX512\_VNNI            | 128 / 256 / 512 | EVEX | Cascade Lake（2019）               | 最早的 VNNI，依赖 AVX-512                             |
| AVX\_VNNI               | 128 / 256       | VEX  | Alder Lake（2021）、Sapphire Rapids | **不依赖 AVX-512**，E-Core 也支持，适合客户端                |
| AVX\_VNNI\_INT8 / INT16 | 128 / 256       | VEX  | 之后的客户端和服务器核心                     | 增加有符号/无符号的更多组合                                  |
| AMX-INT8                | 矩阵 tile         | \-   | Sapphire Rapids                  | 矩阵级别的 INT8 乘加，见《[AMX](/0384_Hardware_SIMD_AMX)》 |

表中各列：「名称」是扩展名，「向量宽度」「编码」是技术规格，「首次出现」是第一代支持的处理器，「说明」是定位。**VEX 编码的
AVX\_VNNI 让没有 AVX-512 的处理器也能享受 INT8 加速**，见《[AVX2 与
FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

## 吞吐估算

每个核心 INT8 的峰值（以 AVX-512 VNNI 为例）：

$$ \\text{OPS}*{\\text{peak}} = f \\times N*{\\text{port}} \\times
\\frac{W}{8} \\times 2 $$

其中：

  - $f$：频率
  - $N\_{\\text{port}}$：每周期能执行的 VNNI 指令数（受端口数限制，如
    2），见《[执行端口](/0362_Hardware_CPU_Ports)》
  - $W$：向量宽度（位），$W/8$ 是向量中的字节数，即乘加元素个数（512 位为 64）
  - $2$：一次乘加算 2 次运算

对每周期 2 条、512 位：每周期 $2 \\times 64 \\times 2 = 256$ 次 INT8 运算，这就是前面提到的与
AMX（2048 次）对比的基准。

## 一个例子

用 AVX-512 VNNI 计算 `u8` 向量与 `s8` 向量的点积：

``` c
#include <immintrin.h>

// a: u8 数组（激活），b: s8 数组（权重），n 为 64 的倍数
int dot_u8s8(const uint8_t* a, const int8_t* b, int n) {
    __m512i acc = _mm512_setzero_si512();
    for (int i = 0; i < n; i += 64) {
        __m512i va = _mm512_loadu_si512(a + i);
        __m512i vb = _mm512_loadu_si512(b + i);
        acc = _mm512_dpbusd_epi32(acc, va, vb);      // 一条指令：16 个通道 × 4 个乘加
    }
    return _mm512_reduce_add_epi32(acc);              // 把 16 个 INT32 累加器相加
}
```

``` bash
gcc -O3 -mavx512f -mavx512vnni dot.c      # AVX512_VNNI
gcc -O3 -mavxvnni dot.c                    # AVX_VNNI（256 位）
```

注意：激活为 **无符号**、权重为 **有符号** 的约定来自指令本身的符号组合。如果两边都是有符号数，需要对其中一边加偏移（如
+128）转成无符号，再在结果里扣除偏移的影响，这是量化推理库里的常见实现细节。

## 如何确认支持

``` bash
lscpu | grep -o -w -E 'avx512_vnni|avx_vnni|avx_vnni_int8' | sort -u
grep -o -w -E 'avx512_vnni|avx_vnni' /proc/cpuinfo | sort -u
```

  - 程序里的运行时检测见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。
  - 推理框架（OpenVINO、oneDNN、ONNX Runtime、PyTorch）会自动选择可用的 VNNI / AMX
    路径，不需要手写，参见
    [OpenVINO](https://junxnone.github.io/aiwiki/#/0185_Tools_OV)。

## 相关文章

  - 量化的原理与流程见《[INT8 与量化](/0353_Hardware_Precision_INT8)》。
  - 更宽的指令见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》，矩阵版本见《[AMX](/0384_Hardware_SIMD_AMX)》。

## Reference

  - [AVX-512 VNNI -
    Wikipedia](https://en.wikipedia.org/wiki/AVX-512#VNNI)
  - [Intel Intrinsics Guide -
    VNNI](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#techs=AVX512_VNNI)
  - [Lower Numerical Precision Deep Learning Inference and Training
    (Intel)](https://www.intel.com/content/www/us/en/developer/articles/technical/lower-numerical-precision-deep-learning-inference-and-training.html)
  - [oneDNN - GitHub](https://github.com/oneapi-src/oneDNN)
