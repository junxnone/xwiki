-----

| Title     | Hardware Perf LLMBench                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:36:56Z`                               |
| Updated @ | `2026-11-29T15:36:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/449) |

-----

# LLM 推理基准

大语言模型（LLM）推理与传统 AI 推理的性能特征不同：**生成过程分为两个差异很大的阶段，指标也不再只是"每秒多少张图"**。本文说明
LLM 推理的两个阶段（Prefill 与 Decode）、关键指标（TTFT、TPOT、吞吐）、**为什么 Decode
受内存带宽限制并能用公式估算上限**、KV Cache
的显存占用，以及常用基准工具和测试方法。硬件背景见《[GPU
显存](/0391_Hardware_GPU_Memory)》《[内存带宽](/0373_Hardware_Memory_Bandwidth)》，通用基准见《[标准基准套件](/0448_Hardware_Perf_Suites)》。

## 两个阶段

``` mermaid
flowchart LR
    P["输入提示词 (N 个 token)"] --> PF["Prefill 预填充<br/>并行处理全部输入<br/>→ 生成 KV Cache + 第 1 个 token"]
    PF --> D1["Decode 解码<br/>每步生成 1 个 token<br/>读取权重 + KV Cache"]
    D1 --> D2["…重复直到结束"]
```

图中：

  - **Prefill**：一次性并行处理所有输入 token，**矩阵乘规模大，计算受限**（GPU 算力决定速度），产生第一个输出
    token 和 **KV Cache**；
  - **Decode**：之后**逐个 token 自回归生成**，每步只处理 1 个新 token，但要**读取全部模型权重和累计的 KV
    Cache**，**访存受限**（显存/内存带宽决定速度）；
  - 这种差异使得两个阶段的优化方向完全不同：Prefill 看算力，Decode 看带宽。

## 关键指标

| 指标                                                          | 含义                                                        | 主要受限于           |
| ----------------------------------------------------------- | --------------------------------------------------------- | --------------- |
| **TTFT（Time To First Token）**                               | 从提交请求到收到第一个 token 的时间                                     | Prefill 算力、排队   |
| **TPOT / ITL（Time Per Output Token / Inter-Token Latency）** | 后续每个 token 的平均间隔                                          | Decode 带宽       |
| **端到端延迟**                                                   | $\\text{TTFT} + (n\_{\\text{out}}-1)\\times \\text{TPOT}$ | 两者之和            |
| **吞吐（tokens/s）**                                            | 整个系统每秒生成的 token 总数（所有并发请求之和）                              | 批大小、显存容量        |
| **单请求速度**                                                   | $1/\\text{TPOT}$，用户体验的"打字速度"                              | Decode 带宽       |
| **并发数 / QPS**                                               | 满足延迟目标（SLO）下支持的并发请求                                       | 显存（KV Cache）、调度 |

表中三列：「指标」，「含义」，「主要受限于」。**吞吐与延迟存在权衡**：增大批大小提高总吞吐，但每个请求变慢，所以要在**满足延迟目标的前提下比较吞吐**。

## Decode 速度的上限估算

Decode 阶段每生成一个 token（批大小为 1），需要把**全部权重读一遍**，因此速度上限由显存带宽决定：

$$ \\text{tokens/s} \\le \\frac{B\_{\\text{mem}}}{S\_{\\text{weights}}}
$$

其中：

  - $B\_{\\text{mem}}$：内存/显存**有效**带宽，单位
    GB/s（见《[STREAM](/0407_Hardware_Perf_STREAM)》实测，通常只有理论值的
    70–90%）；
  - $S\_{\\text{weights}}$：每步需要读取的权重字节数，约为**参数量 × 每参数字节数**（FP16 为 2
    字节，INT8 为 1，4 bit 约 0.5）；
  - 不计 KV Cache 与其他开销，实际会略低于此上限。

例：7B 参数模型，FP16 权重约 14 GB；带宽 1000 GB/s 的 GPU 上限约 $1000/14\\approx 71$
tokens/s；同一模型量化为 4 bit（约 3.5–4 GB，含量化参数略高）时上限约翻 3–4 倍。**这就是量化显著提升 Decode
速度的原因**——减少的是读取字节数，见《[INT8](/0353_Hardware_Precision_INT8)》《[FP8](/0352_Hardware_Precision_FP8)》。

对于 MoE（混合专家）模型，每步只激活部分专家，$S\_{\\text{weights}}$
取**被激活的参数字节数**，但**批大小较大时会激活更多专家**，上限估计要相应修正。

**批处理（Batching）** 使一次权重读取服务多个请求，所以**批越大，单位 token
的带宽成本越低**，吞吐上升，直到变为计算受限或显存装不下为止。

## KV Cache 显存

自注意力需要保存每层所有历史 token 的键（K）和值（V），避免重复计算：

$$ M\_{\\text{KV}} = 2 \\cdot L \\cdot n\_{kv} \\cdot d\_{h} \\cdot T
\\cdot b \\cdot s $$

其中：

  - $M\_{\\text{KV}}$：KV Cache 总字节数；
  - $2$：K 和 V 两份；
  - $L$：Transformer 层数；
  - $n\_{kv}$：KV 头数（使用 GQA/MQA 时远小于注意力头数，**显著节省显存**）；
  - $d\_h$：每个头的维度；
  - $T$：序列总 token 数（输入 + 输出）；
  - $b$：并发请求（批）数；
  - $s$：每个元素的字节数（FP16 为 2，KV 量化为 FP8 则为 1）。

例（以 32 层、8 个 KV 头、头维度 128、FP16 的模型为例）：每 token 的 KV 为
$2\\times32\\times8\\times128\\times2 = 131072$ 字节，约 128 KB；4096 个 token
约 0.5 GB；并发 32 个请求就需要约 16 GB。**长上下文与高并发下，KV Cache
往往比权重还大，是显存容量的主要瓶颈**，这也是
PagedAttention（vLLM）等技术的出发点。

## 常用工具

| 工具                                           | 说明                                                               |
| -------------------------------------------- | ---------------------------------------------------------------- |
| **llama.cpp `llama-bench`**                  | 测 CPU/GPU/Apple Silicon 上 GGUF 模型的 Prefill（`pp`）与 Decode（`tg`）速度 |
| **vLLM `benchmark_serving`**（或 `vllm bench`） | 对服务端发送并发请求，输出 TTFT、TPOT、吞吐                                       |
| **TensorRT-LLM / OpenVINO GenAI 的基准脚本**      | 各自推理栈的基准                                                         |
| **GenAI-Perf / genai-bench / LLMPerf**       | 面向兼容 OpenAI 接口的服务端的通用压测工具                                        |
| **MLPerf Inference（LLM 任务）**                 | 标准化、可对比的系统级结果                                                    |

表中两列：「工具」，「说明」。

``` bash
# llama.cpp：pp512 为 Prefill 512 token 的速度，tg128 为 Decode 128 token 的速度
./llama-bench -m model.gguf -p 512 -n 128 -ngl 99 -t 8
# 观察输出中的 t/s（token/秒）列
```

## 测试方法与常见陷阱

1.  **分别报告 Prefill 与 Decode**，并说明输入/输出长度（如 512/128），否则数字不可比；
2.  **固定模型、精度、上下文长度与批大小**，记录框架版本、驱动、功耗模式；
3.  **服务端测试要给定并发数或请求速率**，并报告 **P50/P95/P99 的 TTFT 与 TPOT**，而不只是平均值；
4.  **预热**：首次请求包含加载、编译（如 CUDA Graph、图编译）开销；
5.  **输出长度要固定或统计实际生成的 token 数**，否则提前结束会让吞吐虚高；
6.  **CPU/iGPU 上要确认内存通道与频率**：单通道和双通道内存的 Decode
    速度可能相差一倍，见《[DDR](/0372_Hardware_Memory_DDR)》；
7.  与理论上限对比：**Decode 实测远低于 $B\_{\\text{mem}}/S\_{\\text{weights}}$
    时**，多半是软件栈未做融合、批过小、数据未对齐或线程/NUMA
    配置不当，见《[性能分析总览](/0405_Hardware_Perf)》。

## 小结

  - LLM 推理分 **Prefill（算力受限）** 与 **Decode（带宽受限）**，指标是 **TTFT、TPOT、吞吐**；
  - Decode 速度上限 $\\approx
    B\_{\\text{mem}}/S\_{\\text{weights}}$，**量化与批处理**是提升的主要手段；
  - **KV Cache** 随序列与并发线性增长，常是显存瓶颈；
  - 基准要**分阶段、固定长度、报告分位数、记录配置**。

## Reference

  - [llama.cpp](https://github.com/ggml-org/llama.cpp)
  - [vLLM](https://github.com/vllm-project/vllm)
  - [MLPerf
    Inference](https://mlcommons.org/benchmarks/inference-datacenter/)
