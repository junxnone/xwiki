-----

| Title     | Hardware SIMD AMX                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:54:07Z`                               |
| Updated @ | `2026-11-29T11:54:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/384) |

-----

# AMX

**AMX（Advanced Matrix Extensions，高级矩阵扩展）** 是 Intel 从 Sapphire Rapids（第 4
代 Xeon Scalable）开始引入的 CPU 矩阵加速指令。SIMD 向量指令一次处理一行元素，**AMX
则一条指令处理整个小矩阵块的乘加**，专门加速深度学习中最耗时的矩阵乘法，让
CPU 在 INT8 / BF16 的推理与训练上获得数倍于 AVX-512
的吞吐。向量指令见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[VNNI](/0385_Hardware_SIMD_VNNI)》。

## 核心组成

| 组成                               | 说明                                                      |
| -------------------------------- | ------------------------------------------------------- |
| **Tile 寄存器**                     | 8 个二维寄存器 `TMM0~TMM7`，每个最多 **16 行 × 64 字节**（1 KB），共 8 KB |
| **TMUL（Tile Matrix Multiply）单元** | 专用的矩阵乘加硬件，作为一个独立的加速单元连接在核心上                             |
| **TILECFG**                      | 配置寄存器，设置每个 tile 实际使用的行数和每行字节数                           |
| 加载/存储指令                          | `TILELOADD`、`TILESTORED`、`TILEZERO`，在内存与 tile 之间搬运数据    |
| 计算指令                             | `TDPBSSD`、`TDPBF16PS` 等，对三个 tile 做矩阵乘加                  |

表中两列：「组成」是模块，「说明」是内容。AMX 是**独立于 AVX 的一套架构状态**，需要操作系统为它分配额外的上下文保存空间。

## 一条指令做什么

AMX 的核心运算是：

$$ C ;{+}{=}; A \\times B $$

其中：

  - $C$：累加结果 tile，保存在 tile 寄存器里，元素是 INT32 或 FP32
  - $A$：输入 tile，形状约为 $M \\times K$（行数 × 每行元素数），元素是 INT8 或 BF16 / FP16
  - $B$：输入 tile，按特殊的"按 4 字节（或 2 个 BF16）打包"布局存放，形状约为 $K/4 \\times N$
  - $M, N, K$：矩阵的行数、列数、累加维度；对 INT8，一个 tile 最大 $M = 16$，$N = 16$（输出 16 个
    INT32），$K = 64$

<!-- end list -->

``` mermaid
flowchart LR
    A["tile A<br/>16 行 × 64 字节<br/>INT8 / BF16 输入"] --> T["TMUL<br/>矩阵乘加单元"]
    B["tile B<br/>按 4 字节打包<br/>INT8 / BF16 输入"] --> T
    C["tile C<br/>16 行 × 64 字节<br/>INT32 / FP32 累加"] --> T
    T --> C2["tile C（更新后）"]
```

图中：

  - 三个 tile 分别是左矩阵 A、右矩阵 B 和累加矩阵 C，都存放在 tile 寄存器中。
  - TMUL 单元一次完成 $C \\mathrel{+}= A \\times B$，结果写回累加 tile。
  - **数据在 tile 里被反复重用**：A、B 载入后可以和多个其他 tile 相乘，减少从缓存读取的次数，这是 AMX 高效的关键。

## 支持的数据类型

| 指令                                      | 输入类型            | 累加类型  | 引入时间                      |
| --------------------------------------- | --------------- | ----- | ------------------------- |
| `TDPBSSD`、`TDPBSUD`、`TDPBUSD`、`TDPBUUD` | INT8（有符号/无符号组合） | INT32 | Sapphire Rapids（AMX-INT8） |
| `TDPBF16PS`                             | BF16            | FP32  | Sapphire Rapids（AMX-BF16） |
| `TDPFP16PS`                             | FP16            | FP32  | Granite Rapids（AMX-FP16）  |
| 复数 FP16 等                               | FP16 复数         | FP32  | 后续产品（如 AMX-COMPLEX）       |

表中四列：「指令」是助记符，「输入类型」是元素格式，「累加类型」是结果精度，「引入时间」是首批支持的处理器。INT8 指令名里的两个字母表示
A、B 两个输入分别是有符号（S）还是无符号（U）。这些数据格式的含义见《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》《[INT8
与量化](/0353_Hardware_Precision_INT8)》。

## 峰值性能

一个核心的 AMX 峰值（Intel 公布的数据）：

| 数据类型 | 每核每周期运算数           |
| ---- | ------------------ |
| INT8 | 2048 次（即 1024 个乘加） |
| BF16 | 1024 次（即 512 个乘加）  |

表中两列：「数据类型」「每核每周期运算数」，运算数中乘加算 2 次运算。可以对比 AVX-512 的 INT8 VNNI：约每周期 256
次运算，**AMX 的 INT8 峰值约为其 8 倍**。峰值 TOPS 的计算：

$$ \\text{TOPS} = \\frac{N\_{\\text{core}} \\times f \\times
\\text{ops/cycle}}{10^{12}} $$

其中：

  - $N\_{\\text{core}}$：核心数
  - $f$：AMX 工作时的频率（Hz），受 AMX 负载下的功耗与频率限制，见《[主频
    睿频与功耗](/0358_Hardware_CPU_Frequency)》
  - $\\text{ops/cycle}$：每核每周期运算次数（INT8 为 2048）

例如 56 核、2.0 GHz：$56 \\times 2.0 \\times 10^9 \\times 2048 / 10^{12}
\\approx 229$ TOPS（INT8 理论峰值）。实际程序因访存和数据重排达不到峰值。

## 使用条件

AMX 的使用需要**硬件、操作系统、软件**三方配合：

| 层面   | 要求                                                                             |
| ---- | ------------------------------------------------------------------------------ |
| 硬件   | Sapphire Rapids / Emerald Rapids / Granite Rapids 等 Xeon；客户端 CPU 不提供           |
| 操作系统 | Linux 内核 5.16 及以上；Windows 较新版本。程序要**向内核申请使用 tile 数据的权限**                       |
| 软件   | 使用 oneDNN、OpenVINO、PyTorch（经 oneDNN）、TensorFlow 等已集成 AMX 的库，或自己写 intrinsics/汇编 |

表中三列：「层面」是条件类别，「要求」是具体条件。

``` bash
# 检查 CPU 是否支持
lscpu | grep -o -w -E 'amx_tile|amx_int8|amx_bf16|amx_fp16' | sort -u
```

``` c
// Linux 下，程序先申请 AMX tile 数据权限（x86 arch_prctl）
#include <asm/prctl.h>
#include <sys/syscall.h>
#include <unistd.h>
#define ARCH_REQ_XCOMP_PERM 0x1023
#define XFEATURE_XTILEDATA  18
syscall(SYS_arch_prctl, ARCH_REQ_XCOMP_PERM, XFEATURE_XTILEDATA);
```

没有申请权限直接使用 AMX 指令会触发异常，这是自己写 AMX 代码时的常见坑。使用现成的框架则无需关心。检测 CPU
特性的完整方法见《[CPU 特性检测 cpuid](/0388_Hardware_SIMD_CPUID)》。

## 在 AI 框架中的使用

``` bash
# oneDNN：打开详细日志，确认是否使用了 AMX
ONEDNN_VERBOSE=1 python infer.py 2>&1 | grep -i amx

# PyTorch：BF16 推理，由 oneDNN 自动使用 AMX
python - <<'PY'
import torch
m = torch.nn.Linear(1024, 1024).eval()
x = torch.randn(64, 1024)
with torch.autocast("cpu", dtype=torch.bfloat16):
    y = m(x)
PY
```

  - 日志里出现 `avx512_core_amx` 之类的实现名，说明走了 AMX 路径。
  - OpenVINO 在支持的 Xeon 上编译到 `CPU` 设备时，对 INT8/BF16 模型会自动使用 AMX，参见
    [OpenVINO](https://junxnone.github.io/aiwiki/#/0185_Tools_OV)。

## 适用场景与限制

| 适合                                       | 不适合                         |
| ---------------------------------------- | --------------------------- |
| 大批量矩阵乘、卷积、Transformer 的线性层（推理与训练）        | 小矩阵、不规则或稀疏计算（tile 利用率低）     |
| INT8 / BF16 / FP16 的 AI 推理，Batch 较大时收益明显 | FP32 为主的计算（AMX 不支持 FP32 输入） |
| 与 GPU 相比，**希望在现有 CPU 服务器上部署**，避免额外硬件     | 需要极高吞吐的大规模训练，GPU/专用加速器仍更强   |

表中两列：「适合」「不适合」是使用场景。AMX
提高的是**计算吞吐**，当模型很大、权重读取成为瓶颈时，仍然受内存带宽限制，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》《[HBM](/0376_Hardware_Memory_HBM)》。

## 相关文章

  - 点积指令见《[VNNI](/0385_Hardware_SIMD_VNNI)》。
  - 与 NPU、GPU 的分工见《[NPU](/0367_Hardware_CPU_Intel_NPU)》。
  - Xeon 的特性见《[Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》。

## Reference

  - [Advanced Matrix Extensions -
    Wikipedia](https://en.wikipedia.org/wiki/Advanced_Matrix_Extensions)
  - [Intel AMX -
    Intel](https://www.intel.com/content/www/us/en/products/docs/accelerator-engines/advanced-matrix-extensions/overview.html)
  - [Linux kernel: x86 AMX
    support](https://docs.kernel.org/arch/x86/xstate.html)
  - [oneDNN - GitHub](https://github.com/oneapi-src/oneDNN)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    1, Chapter 19 (AMX)
