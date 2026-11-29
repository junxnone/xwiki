-----

| Title     | Hardware GPU Metrics                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-07-13T16:13:55Z`                               |
| Updated @ | `2026-11-29T12:03:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/280) |

-----

# GPU Metrics

衡量 GPU 性能时，常用的指标有**算力（FLOPS /
TOPS）、显存带宽、延迟、利用率、能效**。这些指标有**理论峰值**和**实际可达值**之分，两者之间的差距，就是性能优化的空间。

  - 理论峰值 = CPU 芯片数量 \* CPU Boost 主频 \* 核心数量 \* 单个时钟周期内能处理的相关计算次数

上面是通用的峰值计算方法，下面具体展开。

## FLOPS

  - `Floating-Point Operations Per Second` - 每秒浮点运算次数
  - MFLOPS - `megaFLOPS` - $10^6$
  - GFLOPS - `gigaFLOPS` - $10^9$
  - TFLOPS - `teraFLOPS` - $10^{12}$
  - PFLOPS - `petaFLOPS` - $10^{15}$
  - EFLOPS - `exaFLOPS` - $10^{18}$

## OPS

  - `Operations Per Second` - 每秒运算次数
  - MOPS - `megaOPS` - $10^6$
  - GOPS - `gigaOPS`- $10^9$
  - TOPS - `teraOPS` - $10^{12}$

**FLOPS 用于浮点运算，OPS / TOPS 通常用于整数运算（如 INT8）或混合统计**，AI 芯片宣传的 "TOPS" 多数指
INT8 的峰值。

## 理论峰值算力

$$ \\text{Peak FLOPS} = N\_{\\text{lane}} \\times f \\times 2 $$

其中：

  - $N\_{\\text{lane}}$：能同时执行 FMA 的计算通道数（NVIDIA 的 CUDA Core 数，或 Intel
    的向量引擎数 × 每引擎的并行元素数）
  - $f$：运行频率（Boost 频率，Hz）
  - $2$：一次融合乘加（FMA）算作 2 次浮点运算，见《[AVX2 与
    FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》

**例子**：RTX 4090 有 16384 个 CUDA Core，Boost 频率约 2.52 GHz：

$$ 16384 \\times 2.52 \\times 10^{9} \\times 2 \\approx 82.6 \\
\\text{TFLOPS (FP32)} $$

这与官方标称的约 82.6 TFLOPS 一致。Intel Arc A770 的计算见《[Xe 核与
XMX](/0394_Hardware_GPU_iGPU_Xe)》。

### 不同精度与专用单元

| 单元 / 精度                         | 峰值（相对 FP32 CUDA Core 的大致倍数） | 说明                                                                                         |
| ------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------ |
| FP64                            | 消费级卡通常很低（如 1/64），数据中心卡约 1/2 | 科学计算看重                                                                                     |
| FP32（CUDA Core）                 | 1 倍                         | 通用                                                                                         |
| TF32 / FP16 / BF16（Tensor Core） | 数倍到十余倍                      | 深度学习训练                                                                                     |
| FP8 / INT8（Tensor Core）         | 再翻倍                         | 推理、低精度训练，见《[FP8](/0352_Hardware_Precision_FP8)》《[INT8 与量化](/0353_Hardware_Precision_INT8)》 |
| 稀疏加速                            | 在支持的结构化稀疏下最多再翻倍             | 厂商宣传值常带"稀疏"字样                                                                              |

表中三列：「单元 /
精度」是类型，「峰值」是相对倍数的大致范围，「说明」是应用场景。**对比算力时必须看清楚精度，以及数值是否含稀疏加速**，否则会误导。

## 显存带宽

$$ BW = \\frac{W\_{\\text{bus}} \\times R}{8} $$

其中：

  - $BW$：显存带宽，GB/s
  - $W\_{\\text{bus}}$：显存总线位宽（bit）
  - $R$：每引脚速率（Gb/s）

例如 384 位、21 Gb/s 的 GDDR6X：$384 \\times 21 / 8 = 1008$
GB/s，详见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 算术强度与 Roofline

程序实际能达到的性能受**算力**和**带宽**两条线的限制：

$$ P\_{\\text{attain}} = \\min\\bigl(P\_{\\text{peak}},; I \\times
BW\\bigr), \\qquad I = \\frac{\\text{FLOPs}}{\\text{Bytes}} $$

其中：

  - $P\_{\\text{attain}}$：程序实际可达到的性能（FLOPS）
  - $P\_{\\text{peak}}$：硬件峰值算力
  - $I$：算术强度（FLOP/Byte），即每传输 1 字节所做的运算量
  - $BW$：显存带宽

当 $I \\times BW \< P\_{\\text{peak}}$
时，程序**受带宽限制**，提高算力无用；否则**受算力限制**。这是
**Roofline 模型**的核心，用来判断优化方向。

## 利用率类指标

| 指标                           | 含义                   | 注意                                                                     |
| ---------------------------- | -------------------- | ---------------------------------------------------------------------- |
| GPU-Util（nvidia-smi）         | 采样周期内**有内核在运行**的时间占比 | 不代表算力用满，只要有内核跑就可能是 100%，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| SM 活跃度 / 占用率（Occupancy）      | SM 上驻留的 Warp 数占上限的比例 | 低则难以隐藏延迟，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》                       |
| 算力利用率（FLOPS utilization）     | 实际 FLOPS ÷ 峰值 FLOPS  | **最能反映效率的指标**                                                          |
| 显存带宽利用率                      | 实际带宽 ÷ 峰值带宽          | 带宽受限程序应接近 80%\~90%                                                     |
| MFU（Model FLOPs Utilization） | 模型有效 FLOPs ÷ 硬件峰值    | 训练大模型的常用效率指标，好的实现可达 40%\~60%                                           |

表中三列：「指标」是名称，「含义」是定义，「注意」是解读时要小心的地方。

## AI 场景常见指标

| 场景     | 指标                                                     | 说明                                  |
| ------ | ------------------------------------------------------ | ----------------------------------- |
| 训练     | 吞吐（samples/s 或 tokens/s）、MFU                           | 单个 token 的训练约需 $6N$ FLOPs（$N$ 为参数量） |
| 推理（延迟） | TTFT（首 token 时间）、每 token 延迟                            | 交互式应用关注                             |
| 推理（吞吐） | tokens/s、QPS                                           | 批处理、服务端关注                           |
| 解码阶段   | 受显存带宽限制，$\\text{tokens/s} \\approx BW / \\text{模型字节数}$ | 见《[HBM](/0376_Hardware_Memory_HBM)》 |

表中三列：「场景」是任务，「指标」是衡量项，「说明」是估算方法或含义。

$$ \\text{FLOPs}*{\\text{train/token}} \\approx 6N, \\qquad
\\text{FLOPs}*{\\text{infer/token}} \\approx 2N $$

其中：

  - $N$：模型参数量
  - 6 = 前向（约 2N）+ 反向（约 4N）；推理只有前向，约 $2N$ FLOPs/token（忽略注意力长度相关项）

## 能效指标

| 指标   | 公式                                  | 说明                                                         |
| ---- | ----------------------------------- | ---------------------------------------------------------- |
| 每瓦性能 | $\\text{FLOPS} \\div \\text{功耗(W)}$ | 数据中心关注，评估总拥有成本                                             |
| 每瓦带宽 | $BW \\div \\text{功耗(W)}$            | 访存受限程序的能效                                                  |
| TDP  | 热设计功耗                               | 散热设计目标，不等于实际功耗，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》 |

表中三列：「指标」是名称，「公式」是计算方式，「说明」是用途。

## 如何测量

``` bash
nvidia-smi dmon -s pucvmet                   # NVIDIA：功耗、利用率、时钟、显存、温度
dcgmi dmon -e 1002,1003,1004,1005            # DCGM：SM 活跃度、Tensor Core 活跃度、DRAM 活跃度等
sudo intel_gpu_top                           # Intel GPU：各引擎利用率
```

  - 内核级细节用 Nsight Compute（NVIDIA）、VTune GPU 分析（Intel）。
  - 基准测试：矩阵乘（GEMM）测算力，STREAM
    类测试测带宽，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - 工具介绍见《[GPU 工具概览](/0153_Hardware_GPU_iGPU_Tools)》。

## Reference

  - [聊聊 GPU 峰值计算能力](https://zhuanlan.zhihu.com/p/231302709)
  - [Roofline model -
    Wikipedia](https://en.wikipedia.org/wiki/Roofline_model)
  - [FLOPS - Wikipedia](https://en.wikipedia.org/wiki/FLOPS)
  - [Scaling Laws for Neural Language Models (Kaplan et
    al., 2020)](https://arxiv.org/abs/2001.08361)
