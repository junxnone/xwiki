-----

| Title     | Hardware CPU ISA                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:22Z`                               |
| Updated @ | `2026-11-29T11:36:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/355) |

-----

# 指令集 x86 与 ARM

**指令集架构（ISA，Instruction Set Architecture）是软件与硬件之间的"合同"**：它规定 CPU
有哪些指令、寄存器、数据类型和寻址方式。同一个 ISA 的程序可以运行在不同厂商、不同代际的 CPU 上，而这些
CPU 内部的实现（微架构）可以完全不同。

## ISA 与微架构

``` mermaid
flowchart TB
    SW[软件<br/>应用 · 操作系统 · 编译器] --> ISA[指令集架构 ISA<br/>x86-64 · ARMv8/v9 · RISC-V]
    ISA --> UA[微架构 Microarchitecture<br/>流水线 · 缓存 · 乱序执行 · 分支预测]
    UA --> CIR[电路与工艺]
```

图中：

  - **ISA** 是可见的"接口"：程序员、编译器和操作系统直接面对的指令、寄存器和内存模型。
  - **微架构**是 ISA 的"实现"：同一个 ISA 可以有 Intel Golden Cove、AMD Zen 4
    等不同微架构，性能、功耗各不相同。
  - 阅读顺序自上而下：软件只依赖 ISA，因此换 CPU 通常不需要重新编译；换 ISA（如 x86 →
    ARM）则必须重新编译或使用二进制翻译。

## CISC 与 RISC

| 对比项  | CISC（复杂指令集）              | RISC（精简指令集）                     |
| ---- | ------------------------ | ------------------------------- |
| 代表   | x86                      | ARM、RISC-V、MIPS、PowerPC         |
| 指令长度 | 变长（x86 为 1\~15 字节）       | 定长为主（ARM A64 为 4 字节）            |
| 指令功能 | 一条指令可以完成"读内存 + 运算 + 写内存" | 运算只在寄存器间进行，访存用专门的 load/store 指令 |
| 寻址方式 | 多样、复杂                    | 少而规整                            |
| 译码难度 | 复杂，需要把指令翻译成内部微操作         | 简单                              |
| 代码密度 | 通常较高                     | 通常较低，但现代 RISC 有压缩扩展             |

表中三列：「对比项」是特征，后两列分别是 CISC 与 RISC 的典型表现。**现代高性能 x86 CPU 内部会把复杂指令拆成类似 RISC
的微操作（uop）再执行**，所以两者在微架构层面的差距已经大大缩小，更多是生态和授权模式的差别。

## x86 与 x86-64

  - **x86**：Intel 8086（1978）起的指令集系列，向后兼容极其严格，30 多年前的程序仍可在新 CPU 上运行。
  - **x86-64（AMD64 / Intel 64）**：AMD 在 2000 年提出、2003 年随 Opteron 首次量产的 64
    位扩展，把通用寄存器扩展到 64 位、数量增加到 16 个，现在是桌面和服务器的主流。
  - **主要扩展**：随代际持续增加，例如：

| 扩展                | 作用                                                 |
| ----------------- | -------------------------------------------------- |
| SSE / SSE2 / SSE4 | 128 位 SIMD 向量指令，见《[SIMD 概览](/0007_Hardware_SIMD)》  |
| AVX / AVX2 / FMA  | 256 位 SIMD 与融合乘加，见《[AVX](/0009_Hardware_SIMD_AVX)》 |
| AVX-512           | 512 位 SIMD 与掩码寄存器                                  |
| AMX               | 矩阵乘加速（面向 AI）                                       |
| VT-x / VT-d       | 硬件虚拟化                                              |
| AES-NI、SHA        | 加密加速                                               |

表中两列：「扩展」是指令集扩展名，「作用」是它提供的能力。程序运行时可以用 `cpuid` 检测 CPU 支持哪些扩展。

## ARM

  - **ARM（Advanced RISC Machines）**
    只设计指令集和核心，**以授权方式把设计卖给芯片厂商**（高通、苹果、联发科、华为等），因此有大量不同实现。
  - **ARMv8-A** 引入 64 位 `AArch64`（指令集称 `A64`），所有指令为固定 4 字节，31
    个通用寄存器。**ARMv9** 在此基础上增强安全与向量能力。
  - **向量扩展**：`NEON`（128 位固定宽度）、`SVE/SVE2`（可伸缩向量，宽度由硬件决定，128–2048
    位）、`SME`（矩阵扩展）。
  - **big.LITTLE / DynamIQ** 是 ARM 的大小核架构，和 Intel 的 Hybrid
    思路类似，见《[Hybrid 架构](/0302_Hardware_CPU_Hybrid)》。

## x86 与 ARM 的对比

| 对比项   | x86-64                     | ARM64 (AArch64)                                       |
| ----- | -------------------------- | ----------------------------------------------------- |
| 授权模式  | Intel、AMD（以及少量授权厂商）自主设计并销售 | ARM 授权指令集或核心，厂商自行设计 SoC                               |
| 指令长度  | 1\~15 字节                   | 4 字节                                                  |
| 通用寄存器 | 16 个                       | 31 个                                                  |
| 典型场景  | PC、服务器、工作站                 | 手机、平板、嵌入式，近年扩展到笔记本和服务器                                |
| 向量扩展  | SSE / AVX / AVX-512 / AMX  | NEON / SVE / SME                                      |
| 生态    | Windows、Linux、几乎所有 PC 软件   | Android、iOS、macOS（Apple Silicon）、Linux、Windows on ARM |

表中三列：「对比项」是维度，后两列是 x86-64 和 ARM64
的情况。两者在不同市场各占优势，**没有绝对的"谁更快"**，取决于具体微架构、工艺和功耗预算。

## RISC-V

  - **RISC-V** 是开放的指令集标准，任何人都可以免费使用，采用**模块化设计**：基础整数指令 `RV32I/RV64I`
    加上可选扩展（M 乘除、A 原子、F/D 浮点、V 向量等）。
  - 目前主要用于嵌入式、物联网和研究，向服务器和 AI 加速器扩展。

## 对软件开发的影响

| 方面    | 说明                                                                     |
| ----- | ---------------------------------------------------------------------- |
| 可移植性  | 同一份 C/C++ 源码可以编译到不同 ISA，但**汇编、内联汇编、SIMD intrinsics 不可移植**              |
| 交叉编译  | 在 x86 主机上为 ARM 目标编译，需要对应的交叉编译器，见《[GCC](/0159_Programing_Compiler_GCC)》 |
| 二进制兼容 | x86 程序不能直接在 ARM 上运行，需要模拟器或翻译层（如 Rosetta 2、QEMU）                        |
| 内存模型  | x86 是较强的内存模型（TSO），ARM 是弱内存模型，**无锁代码在 ARM 上更容易暴露同步 bug**                |
| 编译选项  | `-march=native`、`-mavx2`、`-march=armv8-a+sve` 控制可使用的指令扩展               |

表中两列：「方面」是软件相关的议题，「说明」是要点。

## 查看 CPU 支持的指令集

``` bash
lscpu                              # Linux：架构、型号、flags
grep -o -w -E 'avx2|avx512f|amx_tile' /proc/cpuinfo | sort -u
uname -m                           # x86_64 / aarch64
```

`lscpu` 输出里的 `Flags` 列出 CPU 支持的所有扩展。**运行前用
`cpuid`（或操作系统接口）检测，再选择对应的代码路径**，是高性能库常用的做法。

## 相关文章

  - 寄存器是 ISA 的核心部分，见《[寄存器](/0356_Hardware_CPU_Registers)》。
  - 想直观看到指令长什么样，见《[汇编入门](/0357_Hardware_CPU_Assembly)》。
  - ISA
    之下的实现细节见《[流水线](/0359_Hardware_CPU_Pipeline)》《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。
  - 总览见《[CPU 概览](/0002_Hardware_CPU)》。

## Reference

  - [Instruction set architecture -
    Wikipedia](https://en.wikipedia.org/wiki/Instruction_set_architecture)
  - [x86-64 - Wikipedia](https://en.wikipedia.org/wiki/X86-64)
  - [Arm Architecture Reference
    Manual](https://developer.arm.com/documentation/ddi0487/latest)
  - [RISC-V Specifications](https://riscv.org/technical/specifications/)
  - Intel 64 and IA-32 Architectures Software Developer's Manual
