---
Title | Hardware CPU Ports
-- | --
Created @ | `2026-11-29T11:36:43Z`
Updated @| `2026-11-29T11:36:43Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/362)

---
# 执行端口

调度器把准备好的微操作（uop）发射到**执行端口（Execution Port）**，每个端口后面连着一组执行单元。**不同类型的指令只能走特定的端口**，所以一个核心每周期能执行多少条某类指令，取决于有多少个端口能处理它。理解端口，才能算出核心的理论吞吐，并解释"为什么某段代码卡在某类指令上"。

## 端口与执行单元

```mermaid
flowchart TB
    SCH[调度器 / 保留站] --> P0[端口 0]
    SCH --> P1[端口 1]
    SCH --> P5[端口 5]
    SCH --> P6[端口 6]
    SCH --> P2[端口 2]
    SCH --> P3[端口 3]
    SCH --> P4[端口 4]
    SCH --> P7[端口 7]
    P0 --> U0["整数 ALU · 向量 ALU/FMA · 除法 · 分支(预测为跳转)"]
    P1 --> U1["整数 ALU · 向量 ALU/FMA · 整数乘法"]
    P5 --> U5["整数 ALU · 向量 ALU · 向量 shuffle"]
    P6 --> U6["整数 ALU · 分支"]
    P2 --> U2["加载 + 地址生成 AGU"]
    P3 --> U3["加载 + 地址生成 AGU"]
    P4 --> U4["存储数据"]
    P7 --> U7["存储地址生成 AGU"]
```

图中是 Intel Skylake 一类核心的端口布局（8 个端口），读图要点：

- **端口 0、1、5、6** 主要做计算：整数算术逻辑、向量运算、浮点融合乘加（FMA，仅端口 0 和 1）、分支等。
- **端口 2、3** 负责加载（load）和地址生成；**端口 4** 存放存储数据（store data）；**端口 7** 为存储生成地址。
- 一个周期内，每个端口最多接收 1 个 uop，所以这个核心每周期最多发射 8 个 uop，但**分配宽度只有 4**，所以平均不会同时用满。
- 较新的核心端口更多，例如 Golden Cove 有约 12 个端口，更宽的加载（3 个）和存储（2 个）通道，具体布局不同代际差异较大。

## 常见指令的端口与吞吐

| 指令类型 | 可用端口（Skylake 示例） | 每周期吞吐（约） |
| -- | -- | -- |
| 整数加减、逻辑 | 0、1、5、6 | 4 |
| 整数乘法 | 1 | 1 |
| 整数除法 | 0（慢，多周期） | 远小于 1 |
| 浮点/向量 FMA（256 位） | 0、1 | 2 |
| 向量 shuffle / 排列 | 5 | 1 |
| 加载（load） | 2、3 | 2 |
| 存储（store） | 4（数据）+ 2/3/7（地址） | 1 |
| 分支 | 0、6 | 2（跳转分支多为 1） |

表中三列：「指令类型」是类别，「可用端口」是能执行它的端口号，「每周期吞吐」是稳定状态下每周期可完成的该类指令数的约数。具体数字因微架构而异，查询见本文"查表工具"一节。

## 理论峰值计算性能

以向量浮点 FMA 为例，一个核心的峰值性能为：

$$
\text{FLOPS}_{\text{peak}} = N_{\text{core}} \times f \times N_{\text{FMA}} \times L \times 2
$$

其中：

- $\text{FLOPS}_{\text{peak}}$：理论峰值浮点运算次数每秒
- $N_{\text{core}}$：核心数
- $f$：运行频率（Hz），向量负载下的实际频率，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》
- $N_{\text{FMA}}$：每周期可以启动的 FMA 指令数，即支持 FMA 的端口数（Skylake 客户端为 2）
- $L$：每条向量指令处理的元素数（lanes），如 256 位向量、FP32 时 $L = 8$
- $2$：一次 FMA 做了一次乘法和一次加法，算 2 次浮点运算

例如 Skylake 客户端一个核心、AVX2、FP32：$1 \times f \times 2 \times 8 \times 2 = 32\,f$ FLOPs，在 3 GHz 时约为 96 GFLOPS。**实际程序很难达到峰值**，因为还受访存、依赖、端口竞争限制，见后续的 Roofline 模型相关文章。

## 端口压力

当某类指令密度高、挤到少数端口上时，就会出现**端口压力（Port Pressure）**：

| 现象 | 原因 | 例子 |
| -- | -- | -- |
| 某端口 100% 利用，其他端口空闲 | 指令类型过于集中 | 大量 shuffle 只能走端口 5 |
| IPC 低于预期，但没有缓存缺失 | 指令间的端口竞争，或依赖链 | 只有端口 1 能做的整数乘法堆在一起 |
| 向量代码达不到理论峰值 | 一部分指令只能在一个端口执行，成为瓶颈 | AVX-512 指令能用的端口数少于 AVX2（如 Skylake-X 上 512 位 FMA 只有 1~2 个单元可用） |

表中三列：「现象」是观察到的情况，「原因」是根源，「例子」是典型场景。

缓解办法：

- 用**功能等价但走不同端口**的指令混合使用，让多个端口同时工作。
- 减少 shuffle 等"稀缺端口"指令，改变数据布局。
- 把指令分散到多个独立依赖链，参见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

## 查表工具

| 工具 / 资料 | 用途 |
| -- | -- |
| [uops.info](https://uops.info/) | 各微架构上每条指令的延迟、吞吐、端口占用，由实测得到 |
| [Agner Fog 的指令表](https://www.agner.org/optimize/) | x86 指令的延迟、吞吐、端口，以及微架构分析 |
| `llvm-mca` | LLVM 的静态分析器，模拟指令在流水线上的执行并报告端口压力 |
| [uiCA](https://uica.uops.info/) | 在线微架构分析，预测循环的吞吐瓶颈 |
| Intel Intrinsics Guide | 查询 intrinsic 对应的指令、延迟和吞吐 |
| `perf` 性能计数器 | 查看实际端口利用率（如 `uops_dispatched_port.port_0`，事件名随微架构变化） |

表中两列：「工具/资料」是名称，「用途」是用法。使用计数器的方法见《[PMU](/0243_Hardware_PMUs)》。

```bash
# 用 llvm-mca 分析一段汇编的吞吐瓶颈
llvm-mca -mcpu=skylake -iterations=100 kernel.s
```

## 与前后端的关系

- 端口属于**后端**，前端供应不足时端口会空闲，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。
- TMA 把后端受限再细分为**核心受限**（端口、执行单元不足）与**内存受限**，其中核心受限就对应本文说的端口压力。

## 相关文章

- 总览见《[CPU 概览](/0002_Hardware_CPU)》。
- 向量指令与吞吐见《[SIMD 概览](/0007_Hardware_SIMD)》。

## Reference

- [uops.info](https://uops.info/)
- [Agner Fog: Optimization manuals](https://www.agner.org/optimize/)
- [WikiChip: Skylake microarchitecture](https://en.wikichip.org/wiki/intel/microarchitectures/skylake_(client))
- [LLVM Machine Code Analyzer](https://llvm.org/docs/CommandGuides/llvm-mca.html)

