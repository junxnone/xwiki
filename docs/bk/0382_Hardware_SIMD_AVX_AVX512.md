-----

| Title     | Hardware SIMD AVX AVX512                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:00Z`                               |
| Updated @ | `2026-11-29T11:54:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/382) |

-----

# AVX-512

**AVX-512** 把 SIMD 位宽扩展到 **512 位**，同时带来了 **32 个向量寄存器、8 个掩码寄存器、新的 EVEX
编码**，以及大量新指令。它不只是"更宽"，**掩码和更灵活的数据操作使很多原本难以向量化的循环可以向量化**。从 AVX2
过来的基础见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》，函数分类与
intrinsics
命名见《[AVX](/0009_Hardware_SIMD_AVX)》，后续的融合方案见《[AVX10](/0383_Hardware_SIMD_AVX_AVX10)》。

## 相对 AVX2 的主要变化

| 变化                   | AVX2       | AVX-512                              |
| -------------------- | ---------- | ------------------------------------ |
| 向量位宽                 | 256 位（YMM） | 512 位（**ZMM**）                       |
| 向量寄存器数量              | 16 个       | **32 个**（`ZMM0~31`）                  |
| 掩码寄存器                | 无          | **8 个**（`K0~K7`，`K0` 有特殊含义）          |
| 编码前缀                 | VEX        | **EVEX**（4 字节，支持更多寄存器与掩码）            |
| 每向量 float / double 数 | 8 / 4      | **16 / 8**                           |
| 新功能                  | \-         | 掩码、广播、嵌入舍入控制、压缩/展开、scatter、更多整数/浮点指令 |

表中三列：「变化」是项目，后两列是 AVX2 与 AVX-512 的对比。**AVX-512 的 128/256 位版本也可用上新增的 32
个寄存器和掩码**，称为 AVX-512VL。

## 掩码：向量化条件语句

AVX-512 的**掩码寄存器**让每个元素可以独立地"生效或不生效"，用来实现条件、尾部处理：

``` c
// 标量版本：只对大于 0 的元素加上 b
for (int i = 0; i < 16; i++)
    if (a[i] > 0) c[i] = a[i] + b[i];
```

``` c
#include <immintrin.h>

__m512 va = _mm512_loadu_ps(a);
__m512 vb = _mm512_loadu_ps(b);
__mmask16 m = _mm512_cmp_ps_mask(va, _mm512_setzero_ps(), _CMP_GT_OQ);   // 生成 16 位掩码
__m512 vc = _mm512_mask_add_ps(_mm512_loadu_ps(c), m, va, vb);           // 掩码为 1 的位置才写入
_mm512_storeu_ps(c, vc);
```

两种掩码语义：

| 模式              | 掩码为 0 的元素   | intrinsics 写法    |
| --------------- | ----------- | ---------------- |
| **合并（merge）**   | 保留目的寄存器原来的值 | `_mm512_mask_*`  |
| **清零（zeroing）** | 结果置 0       | `_mm512_maskz_*` |

表中三列：「模式」是语义，「掩码为 0 的元素」是行为，「intrinsics 写法」是函数前缀。掩码还可以用来处理**数组尾部**：对剩下的
$r \< 16$ 个元素，使用 `(1 << r) - 1` 的掩码一次完成，不需要单独的标量尾循环。

## 其他新能力

| 功能                         | 说明                                      |
| -------------------------- | --------------------------------------- |
| 嵌入广播                       | 一个内存操作数可以自动广播到整个向量，省一条加载指令              |
| 嵌入舍入控制                     | 指令内指定舍入模式，不需要修改全局状态                     |
| 压缩 / 展开（compress / expand） | 按掩码把元素紧凑地写出，或把连续元素散布到掩码位置，用于过滤、稀疏数据     |
| scatter                    | 按索引离散写入，与 gather 相对                     |
| 冲突检测（CD）                   | 检测索引中的重复，辅助直方图等的向量化                     |
| 更多整数 / 浮点操作                | 64 位整数乘、三输入逻辑运算 `vpternlog`、浮点规约/范围/提取等 |

表中两列：「功能」是类别，「说明」是作用。

## AVX-512 是一个"家族"

AVX-512 是多个子集的总称，**不同处理器支持的子集不同**：

| 子集           | 全称                                 | 内容                                                             |
| ------------ | ---------------------------------- | -------------------------------------------------------------- |
| F            | Foundation                         | 基础，所有支持 AVX-512 的 CPU 都有                                       |
| CD           | Conflict Detection                 | 冲突检测                                                           |
| BW           | Byte and Word                      | 8/16 位整数运算                                                     |
| DQ           | Doubleword and Quadword            | 32/64 位整数与浮点增强                                                 |
| VL           | Vector Length                      | 让上述指令能用于 128/256 位向量                                           |
| VNNI         | Vector Neural Network Instructions | INT8/INT16 点积累加，见《[VNNI](/0385_Hardware_SIMD_VNNI)》            |
| BF16         | BFloat16                           | BF16 转换与点积，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| FP16         | FP16                               | 原生半精度运算                                                        |
| VBMI / VBMI2 | Vector Byte Manipulation           | 字节级排列、压缩                                                       |
| IFMA         | Integer FMA                        | 52 位整数乘加，用于大数运算                                                |

表中三列：「子集」是缩写，「全称」是英文名，「内容」是能力。因此\*\*"支持 AVX-512" 不够具体，必须说明支持哪些子集\*\*，用
`lscpu` 或 `cpuid` 查询，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。

## 谁支持 AVX-512

| 平台                                             | 情况                                                               |
| ---------------------------------------------- | ---------------------------------------------------------------- |
| Intel Xeon Scalable（Skylake-SP 及以后）            | 支持，服务器长期提供                                                       |
| Intel 客户端（Ice Lake / Tiger Lake / Rocket Lake） | 部分型号支持                                                           |
| Intel 12 代及以后客户端（Hybrid）                       | **默认禁用**，因为 E-Core 不支持，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》 |
| AMD Zen 4                                      | 支持，512 位操作在内部分成两个 256 位半宽执行                                      |
| AMD Zen 5                                      | 支持，扩展到更完整的 512 位数据通路                                             |

表中两列：「平台」是处理器，「情况」是支持程度。以实际型号规格为准。

## 频率与功耗的权衡

AVX-512 有两大代价：

  - **功耗与发热**：512 位运算单元翻倍，持续满载时功耗大幅上升。
  - **降频**：早期（如 Skylake-SP）执行重型 AVX-512 指令时处理器会自动降低频率（称为 AVX 频率偏移 /
    license），**可能拖慢同时运行的其他非向量代码**。较新的 Ice Lake / Sapphire Rapids
    及之后这一问题已大为缓解。

因此**不一定"越宽越快"**：

| 情形                    | 建议          |
| --------------------- | ----------- |
| 大批量、规整的浮点/整数计算        | 通常受益明显，值得使用 |
| 只用少量 512 位指令，穿插大量标量代码 | 可能因降频得不偿失   |
| 程序与其他任务共享核心           | 评估对邻居的影响    |

表中两列：「情形」是使用场景，「建议」是是否值得。需要**实测对比**，频率知识见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## 实际使用

``` bash
gcc -O3 -mavx512f -mavx512bw -mavx512vl -mavx512dq foo.c    # 指定子集
gcc -O3 -march=skylake-avx512 foo.c                          # 针对 Skylake-SP
gcc -O3 -march=native foo.c                                  # 本机支持的所有扩展
gcc -O3 -mprefer-vector-width=512 -march=native foo.c        # 让编译器偏向使用 512 位
```

  - GCC/Clang 默认为了避免降频，在支持 AVX-512 的机器上**自动向量化时仍倾向使用 256 位**，需要
    `-mprefer-vector-width=512` 才会使用 512 位。
  - 运行时检测并分发不同实现，见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。

## 调试与确认

  - 在汇编里看到 `zmm` 寄存器、`vfmadd231ps zmm...`，说明使用了 512
    位指令，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。
  - 用性能计数器查看指令类型和端口利用，见《[执行端口](/0362_Hardware_CPU_Ports)》《[PMU](/0243_Hardware_PMUs)》。

## Reference

  - [AVX-512 - Wikipedia](https://en.wikipedia.org/wiki/AVX-512)
  - [Intel Intrinsics Guide -
    AVX-512](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#techs=AVX_512)
  - [Accelerating Compute-Intensive Workloads with Intel AVX-512
    (Microsoft C++ Team
    Blog)](https://devblogs.microsoft.com/cppblog/accelerating-compute-intensive-workloads-with-intel-avx-512/)
  - Intel 64 and IA-32 Architectures Software Developer's Manual
