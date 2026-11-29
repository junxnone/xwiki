-----

| Title     | Hardware SIMD ARM                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:17Z`                               |
| Updated @ | `2026-11-29T13:32:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/416) |

-----

# Arm NEON SVE 与 RISC-V 向量

前面的 SIMD 文章讲的是 x86 的 SSE / AVX。**Arm 和 RISC-V 有自己的向量指令集**，设计思路也不同：x86
的向量宽度固定（128 / 256 / 512 位），**Arm SVE 与 RISC-V RVV
则采用"向量长度无关（Vector-Length
Agnostic）"的设计**，同一份代码可以在不同向量宽度的硬件上运行。随着
Arm 服务器（AWS Graviton、Ampere）、Apple Silicon 和 RISC-V
的普及，理解它们对写跨平台高性能代码很重要。x86
版本见《[SSE](/0380_Hardware_SIMD_SSE)》《[AVX2 与
FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》，指令集背景见《[指令集
x86 与 ARM](/0355_Hardware_CPU_ISA)》。

## 三种设计思路

| 设计                                | 向量宽度            | 代表                                | 特点                                           |
| --------------------------------- | --------------- | --------------------------------- | -------------------------------------------- |
| **固定宽度 SIMD**                     | 编译时固定           | x86 SSE/AVX、Arm NEON              | 简单直观；换更宽的硬件要重写代码                             |
| **可伸缩向量（Vector-Length Agnostic）** | **由硬件决定**，代码不写死 | Arm **SVE / SVE2**、RISC-V **RVV** | 一份二进制适配 128\~2048 位的不同硬件；用**谓词 / `vl`** 处理尾部 |
| **矩阵扩展**                          | 二维 tile         | Arm **SME**、Intel AMX、Apple AMX   | 外积 / 矩阵乘加，见《[AMX](/0384_Hardware_SIMD_AMX)》  |

表中三列：「设计」是类型，「向量宽度」是宽度策略，「代表」是具体指令集，「特点」是优缺点。

## Arm NEON

**NEON（Advanced SIMD）** 是 Arm 的固定 128 位 SIMD，几乎所有 ARMv8-A
处理器都有，在手机、Apple Silicon、服务器上广泛使用。

| 项目   | 说明                                                                       |
| ---- | ------------------------------------------------------------------------ |
| 寄存器  | `V0~V31`，每个 128 位（AArch64）                                               |
| 元素类型 | 16 × int8、8 × int16、4 × int32 / float32、2 × int64 / float64，以及 FP16、BF16 |
| C 类型 | `float32x4_t`、`int8x16_t`、`uint16x8_t` 等                                 |
| 头文件  | `<arm_neon.h>`                                                           |
| 函数命名 | `v` + 操作 + `q`（128 位）+ `_` + 类型，如 `vaddq_f32`、`vld1q_f32`、`vfmaq_f32`    |

表中两列：「项目」是方面，「说明」是内容。与 x86 的 `_mm_add_ps` 对应的是 `vaddq_f32`。

``` c
#include <arm_neon.h>

void saxpy_neon(float a, const float* x, float* y, int n) {
    float32x4_t va = vdupq_n_f32(a);                       // 把 a 复制到 4 个元素
    int i = 0;
    for (; i + 4 <= n; i += 4) {
        float32x4_t vx = vld1q_f32(x + i);                 // 加载 4 个 float
        float32x4_t vy = vld1q_f32(y + i);
        vy = vfmaq_f32(vy, va, vx);                        // vy = vy + va * vx（融合乘加）
        vst1q_f32(y + i, vy);
    }
    for (; i < n; i++) y[i] += a * x[i];                   // 尾部
}
```

### NEON 的扩展

| 扩展                                      | 作用                                                                                                 |
| --------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **FP16**（`+fp16`）                       | 原生半精度向量运算                                                                                          |
| **DOTPROD**（`+dotprod`，`SDOT` / `UDOT`） | 把每个 32 位通道里的 **4 对 8 位整数做点积**并累加，**相当于 x86 的 VNNI**，见《[VNNI](/0385_Hardware_SIMD_VNNI)》，加速 INT8 推理 |
| **I8MM**（`+i8mm`）                       | 8 位整数矩阵乘累加（`SMMLA`、`UMMLA`），进一步提高 INT8 吞吐                                                          |
| **BF16**（`+bf16`）                       | BF16 点积 / 矩阵乘，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》                                  |
| **加密**（AES、SHA）                         | 加密加速指令                                                                                             |

表中两列：「扩展」是名称，「作用」是功能。使用时通过 `-march=armv8.2-a+fp16+dotprod` 等启用。

## Arm SVE 与 SVE2：向量长度无关

**SVE（Scalable Vector Extension）** 允许硬件实现\*\*128 位到 2048 位（以 128
位为步长）\*\*的任意向量长度，**代码不需要知道具体长度**，由硬件在运行时决定。

``` mermaid
flowchart TB
    CODE["同一份 SVE 二进制"] --> H1["硬件 A：向量 128 位<br/>每次处理 4 个 float"]
    CODE --> H2["硬件 B：向量 256 位<br/>每次处理 8 个 float"]
    CODE --> H3["硬件 C：向量 512 位<br/>每次处理 16 个 float"]
```

图中：

  - 同一个 SVE 程序在不同向量长度的处理器上都能正确运行，**自动利用更宽的硬件**，无需重新编译。
  - 这解决了 x86 上"为 SSE / AVX2 / AVX-512 各写一份、再做运行时分发"的麻烦，见《[CPU 特性检测
    cpuid](/0388_Hardware_SIMD_CPUID)》。

### SVE 的核心概念

| 概念                    | 说明                                         |
| --------------------- | ------------------------------------------ |
| **可伸缩向量寄存器** `Z0~Z31` | 宽度由硬件决定（VL），低 128 位与 NEON 的 V 寄存器重叠        |
| **谓词寄存器** `P0~P15`    | 每个元素一位，指示该元素是否参与运算，**用来处理分支和尾部**           |
| **向量长度查询**            | `svcntw()`（有多少个 32 位元素）、`svcntb()` 等，运行时取得 |
| **`whilelt` 循环**      | 生成"还没越界"的谓词，**一个循环自动覆盖所有元素和尾部，不需要单独的尾循环**  |
| **收集 / 散布、首次故障加载**    | 支持更复杂的循环（如 `strlen` 类）向量化                  |

``` c
#include <arm_sve.h>

void saxpy_sve(float a, const float* x, float* y, int64_t n) {
    for (int64_t i = 0; i < n; i += svcntw()) {              // 每次前进 svcntw() 个元素（取决于硬件宽度）
        svbool_t pg = svwhilelt_b32(i, n);                   // 谓词：i+j < n 的位置为真，天然处理尾部
        svfloat32_t vx = svld1(pg, x + i);                   // 带谓词的加载
        svfloat32_t vy = svld1(pg, y + i);
        vy = svmla_n_f32_x(pg, vy, vx, a);                   // vy += vx * a
        svst1(pg, y + i, vy);
    }
}
```

要点：

  - **没有写死的 4 或 8**：步长是 `svcntw()`，在 256 位硬件上为 8、512 位上为 16。
  - **谓词 `pg`** 同时承担"尾部处理"和"条件执行"，这与 AVX-512
    的掩码寄存器类似，见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》。

**SVE2** 在 SVE 基础上补充了 NEON 才有的整数 / 定点 / 加密等指令，使 SVE 可以**完全取代
NEON**，ARMv9 要求支持。

## Arm SME：矩阵扩展

**SME（Scalable Matrix Extension）** 提供**二维的 `ZA` 阵列**和**外积累加（`FMOPA`
等）指令**，用于加速矩阵乘，定位与 Intel AMX、NVIDIA Tensor Core
相同，见《[AMX](/0384_Hardware_SIMD_AMX)》《[Tensor Core
与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》。特点：

  - 进入**流式模式（Streaming Mode）** 才能使用，有独立的向量长度；
  - 以**外积**方式累加：每条指令把两个向量的外积加到一个 tile 上；
  - 已出现在较新的 Arm 处理器（如 Apple M4 等）。

## RISC-V 向量扩展（RVV）

**RVV（RISC-V Vector Extension）** 与 SVE 同样是向量长度无关，但机制不同：

| 概念             | 说明                                                     |
| -------------- | ------------------------------------------------------ |
| 向量寄存器 `v0~v31` | 宽度 `VLEN` 由实现决定（128 \~ 65536 位）                        |
| `vsetvli` 指令   | 声明想处理的元素数量和类型，**硬件返回本次实际能处理的数量 `vl`**，循环直接用它推进         |
| `LMUL`（寄存器分组）  | 把 2、4、8 个寄存器**合并成一个更宽的逻辑寄存器**，在需要时增加并行度，或把一个向量拆分成多个更小的 |
| 掩码寄存器 `v0`     | 条件执行与尾部处理                                              |
| 与其他扩展的关系       | `V` 扩展是标准的向量基础，另有 `Zvfh`（半精度）、`Zvbb`（位操作）等扩展           |

表中两列：「概念」是名称，「说明」是内容。

``` c
#include <riscv_vector.h>

void saxpy_rvv(float a, const float* x, float* y, size_t n) {
    while (n > 0) {
        size_t vl = __riscv_vsetvl_e32m1(n);                       // 本次能处理 vl 个 32 位元素
        vfloat32m1_t vx = __riscv_vle32_v_f32m1(x, vl);
        vfloat32m1_t vy = __riscv_vle32_v_f32m1(y, vl);
        vy = __riscv_vfmacc_vf_f32m1(vy, a, vx, vl);                // vy += a * vx
        __riscv_vse32_v_f32m1(y, vy, vl);
        x += vl; y += vl; n -= vl;                                  // 不需要尾循环：最后一轮 vl 自动变小
    }
}
```

要点：`vsetvl` 返回的 `vl` 在最后一轮自动变小，**天然处理尾部**。

## 对比

| 对比项       | x86 AVX2 / AVX-512 | Arm NEON     | Arm SVE / SVE2       | RISC-V RVV           |
| --------- | ------------------ | ------------ | -------------------- | -------------------- |
| 向量宽度      | 256 / 512 位固定      | 128 位固定      | **128\~2048 位，硬件决定** | **VLEN 由实现决定**       |
| 尾部处理      | 掩码（AVX-512）或标量尾循环  | 标量尾循环        | **谓词 `whilelt`**     | **`vsetvl` 返回 `vl`** |
| 条件 / 掩码   | 掩码寄存器（AVX-512）     | 比较 + 按位选择    | 谓词寄存器                | 掩码寄存器                |
| 跨硬件可移植    | 需运行时分发             | 128 位统一，较好   | **同一二进制**            | **同一二进制**            |
| 点积 / INT8 | VNNI               | DOTPROD、I8MM | SVE 的点积              | Zvdot 等扩展            |
| 矩阵扩展      | AMX                | \-           | SME                  | 在发展中（IME 等）          |

表中各列：「对比项」是维度，后四列是各指令集的特点。**向量长度无关的设计让软件更容易随硬件演进**，代价是编译器和库需要更复杂的代码生成。

## 哪些硬件有什么

| 平台                              | 向量能力（公开资料）                        |
| ------------------------------- | --------------------------------- |
| Apple Silicon（M 系列）             | NEON 128 位；较新的 M4 支持 SME          |
| AWS Graviton2                   | NEON 128 位                        |
| AWS Graviton3                   | **SVE 256 位**                     |
| AWS Graviton4 / Arm Neoverse V2 | SVE2 128 位                        |
| 富士通 A64FX                       | **SVE 512 位**（用于超算）               |
| 手机 SoC（Cortex-A7xx / X 系列）      | NEON；新一代支持 SVE2                   |
| RISC-V 开发板 / 服务器                | 多为 RVV 1.0，向量长度从 128 位到 256 位以上不等 |

表中两列：「平台」是硬件，「向量能力」是支持情况。具体型号请查官方规格。

## 编译、检测与可移植编程

``` bash
# 编译
gcc -O3 -march=armv8.2-a+fp16+dotprod saxpy.c              # NEON + 半精度 + DOTPROD
gcc -O3 -march=armv8.2-a+sve saxpy.c                       # SVE
gcc -O3 -march=rv64gcv saxpy.c                             # RISC-V 向量

# 检测
lscpu | grep -i -E "flags|features"                        # Arm 下是 Features：asimd、sve、sve2、asimddp、i8mm、bf16
grep -m1 Features /proc/cpuinfo
```

``` c
#include <sys/auxv.h>
// 运行时检测 Linux/AArch64 上的特性
unsigned long hwcap = getauxval(AT_HWCAP);
bool has_sve = hwcap & HWCAP_SVE;
```

跨平台的做法：

| 方式             | 说明                                                                                                                    |
| -------------- | --------------------------------------------------------------------------------------------------------------------- |
| **编译器自动向量化**   | 同一份 C/C++ 源码，编译器按目标架构生成 NEON / SVE / RVV / AVX，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》                                |
| **跨平台 SIMD 库** | Google Highway、xsimd、SIMDe、`std::simd`，见《[intrinsics](/0386_Hardware_SIMD_Intrinsics)》                                |
| **SIMDe**      | 在 Arm 上把 x86 intrinsics 翻译成 NEON，移植 x86 代码的捷径                                                                         |
| **使用库**        | 数学库 / 深度学习库已为各架构提供实现：Arm Performance Libraries、OpenBLAS、oneDNN（含 Arm 后端），见《[oneDNN](/0404_Programing_Library_oneDNN)》 |

表中两列：「方式」是手段，「说明」是做法。**弱内存模型**在 Arm 与 RISC-V
上同样需要注意，见《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》。

## Reference

  - [Arm Neon Intrinsics
    Reference](https://developer.arm.com/architectures/instruction-sets/intrinsics/)
  - [Introducing SVE - Arm
    Developer](https://developer.arm.com/documentation/102476/latest/)
  - [Scalable Matrix Extension (SME) - Arm
    Developer](https://developer.arm.com/documentation/109246/latest/)
  - [RISC-V Vector Extension
    Specification](https://github.com/riscvarchive/riscv-v-spec)
  - [RISC-V Vector Intrinsics
    Documentation](https://github.com/riscv-non-isa/rvv-intrinsic-doc)
