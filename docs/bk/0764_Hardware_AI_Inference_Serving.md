-----

| Title     | Hardware AI Inference Serving                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:52:27Z`                               |
| Updated @ | `2026-12-09T10:59:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/764) |

-----

# 推理服务：Prefill Decode KV Cache 与连续批处理

LLM 推理有两个阶段，硬件特征截然不同：**Prefill**（处理提示词，计算受限）与 **Decode**（逐 token
生成，带宽受限）。围绕它们发展出 **KV Cache
管理（PagedAttention）**与**连续批处理**。本文讲这三点。基准指标见《[LLM
推理基准](/0449_Hardware_Perf_LLMBench)》，优化底层见《[FlashAttention](/0742_Hardware_GPU_Software)》。

## Prefill 与 Decode 的硬件特征

| 阶段               | 做什么                                     | 计算形态                   | 瓶颈                       | 指标                         |
| ---------------- | --------------------------------------- | ---------------------- | ------------------------ | -------------------------- |
| **Prefill（预填充）** | 并行处理整段输入 $L$ 个 token，生成首个输出并建立 KV Cache | **大矩阵乘**（序列维度大，算术强度高）  | **算力**（Tensor Core 利用率高） | **TTFT**（首 token 时间）       |
| **Decode（解码）**   | 每步只处理**一个新 token**，读取全部权重与 KV Cache     | **矩阵 × 向量**（批量小时算术强度低） | **显存带宽**                 | **TPOT / ITL**（每 token 时间） |

表中五列：「阶段」「做什么」「计算形态」「瓶颈」「指标」。**Decode 为何受带宽限制**：每生成一个
token，需要**读入全部模型权重**（约 $2\\Psi$ 字节，FP16）与该请求的 KV
Cache，只做约 $2\\Psi$ 次浮点运算，算术强度约 1 FLOP/字节，远低于 GPU 的**机器平衡点**（如 H100 约
300+ FLOP/字节），所以靠**显存带宽**决定：

$$ \\text{每 token 最短时间} \\approx \\frac{\\text{权重字节} + \\text{KV
字节}}{\\text{显存带宽}} $$

其中：权重字节为模型参数总字节（受量化影响），KV 字节为本步读取的缓存量。例：70B 模型 FP16 权重 140 GB，8 卡张量并行每卡约
17.5 GB，带宽 3 TB/s 时每步下限约 6 ms，即**单请求约 170 token/s 的理论上限**。**批处理提高吞吐**：批量
$B$ 的请求共享**同一次权重读取**，每步仍约 6 ms 却产出 $B$ 个 token，所以 **Decode
吞吐近似随批量线性增长**，直到进入**计算受限**或**KV Cache
带宽/容量受限**。见《[Roofline
模型](/0406_Hardware_Perf_Roofline)》。**含义**：

| 优化对象 | Prefill                                        | Decode                                                                                              |
| ---- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 提升   | 算力、FP8 与 FP4 Tensor Core、注意力优化（FlashAttention） | **显存带宽**（HBM3e、更多通道）、**量化权重**（INT4/FP8）、增大批量、投机解码（《[投机解码](/0765_Hardware_AI_Inference_Efficiency)》） |
| 瓶颈位置 | 算力                                             | 带宽与 KV Cache 容量                                                                                     |
| 解耦部署 | 专用 Prefill 节点                                  | 专用 Decode 节点（**PD 分离**）                                                                             |

表中三列：「优化对象」「Prefill」「Decode」。**Prefill 与 Decode 混跑相互干扰**：长 prompt 的
Prefill 会**阻塞**同批的 Decode，造成**延迟尖峰**；解决：\*\*分块预填充（chunked prefill）\*\*把长
prompt 切成块与 decode 混批；\*\*Prefill/Decode
分离（Splitwise、DistServe、Mooncake）\*\*用不同硬件池，通过高速互连传 KV
Cache，见《[多 GPU](/0741_Hardware_GPU_MultiGPU)》。

## KV Cache 管理 PagedAttention

**KV Cache**：自回归生成时，已处理 token 的 Key 和 Value 不重复计算而被缓存。**大小**：

$$ \\text{KV 字节} = 2 \\times n\_{\\text{layers}} \\times
n\_{\\text{kv\_heads}} \\times d\_{\\text{head}} \\times L \\times
\\text{字节每元素} \\times B $$

其中：2 表示 K 与 V，$n\_{\\text{layers}}$ 为层数，$n\_{\\text{kv\_heads}}$ 为 KV
头数（**GQA/MQA** 使其小于注意力头数），$d\_{\\text{head}}$ 为头维度，$L$ 为序列长度，$B$
为并发序列数。例：Llama-2-70B（80 层、8 个 KV 头、头维度 128，FP16）每 token 约 $2 \\times
80 \\times 8 \\times 128 \\times 2 = 327{,}680$ 字节（约 320 KB），一个 4096
长度的请求约 1.3 GB；并发 100 个就是 130 GB——**KV Cache 常是并发度的限制**。

**传统分配的浪费**：为每个请求按**最大长度预留连续显存**，造成**内部碎片**（实际长度短）与**外部碎片**，实测浪费可达 60% 到
80%。\*\*PagedAttention（vLLM）\*\*借鉴操作系统分页：

| 机制                                        | 说明                                                          |
| ----------------------------------------- | ----------------------------------------------------------- |
| **块（block）**                              | KV Cache 切成固定大小的块（如 16 个 token），**物理上不连续**                  |
| **块表（block table）**                       | 每个序列维护「逻辑块 → 物理块」映射，注意力 kernel 按块表间接访问                      |
| **按需分配**                                  | 随生成增长一块一块分配，**碎片只发生在最后一块**                                  |
| **共享与写时复制**                               | 并行采样、beam search、**共享前缀（system prompt）**的请求**共享物理块**，修改时才复制 |
| **抢占与换出**                                 | 显存不足时把低优先级请求的块**换出到 CPU**或丢弃后重算                             |
| **前缀缓存（prefix caching / RadixAttention）** | 缓存常见前缀的 KV，新请求命中则**跳过这部分 Prefill**（多轮对话、RAG、agent）          |

表中两列：「机制」「说明」。**效果**：显存利用率接近 100%，吞吐提升数倍。**其他 KV 优化**：**KV
量化**（FP8/INT8/INT4，容量与带宽减半，需验证精度）、**GQA/MQA/MLA**（模型结构层面减少 KV，如
DeepSeek 的 MLA）、**滑动窗口与稀疏注意力**、**KV 压缩与驱逐（H2O、StreamingLLM）**、**KV
卸载分层**（HBM → CPU 内存 →
NVMe，见《[CXL](/0422_Hardware_Memory_CXL)》《[统一内存](/0741_Hardware_GPU_MultiGPU)》）、**跨节点
KV 传输**（RDMA，见《[RDMA](/0443_Hardware_Network_RDMA)》）。

## Continuous Batching 与调度

**静态批处理**：凑齐一批请求一起开始，**等最长的结束**才处理下一批，短请求先完成后只能空等，GPU
利用率低。**连续批处理（continuous / in-flight batching，Orca
提出）**：**以迭代（单步 decode）为粒度调度**：每一步结束后，**完成的请求立刻退出、新请求立刻加入**，批保持满载。

| 调度要素                    | 说明                                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------- |
| **准入控制**                | 根据剩余 KV 块数决定能接收多少新请求；预留策略避免中途 OOM                                                             |
| **优先级与公平**              | FCFS、按优先级、SLO 感知（TTFT/TPOT 目标）、抢占                                                             |
| **Prefill 与 Decode 混合** | **分块预填充**设置每步的 **token 预算**（如 2048 token/步），让长 prompt 不饿死 decode                              |
| **批内形状**                | 变长序列用 **Ragged/连续拼接**（无填充），注意力用变长 kernel（FlashAttention varlen）                               |
| **CUDA Graph**          | decode 步形状固定时用图减少启动开销，见《[CUDA Stream 与 Graph](/0742_Hardware_GPU_Software)》                   |
| **多 LoRA 与多模型**         | 批内混合不同适配器（S-LoRA、Punica）                                                                      |
| **负载均衡**                | 多副本之间按 KV 占用与队列长度路由；**前缀亲和**路由提高缓存命中                                                          |
| **指标**                  | **吞吐（tokens/s）**、TTFT、TPOT、**P99 延迟**、**goodput（满足 SLO 的吞吐）**；吞吐与延迟存在折中，批量越大吞吐越高但每 token 延迟变大 |

表中两列：「调度要素」「说明」。**主流引擎**：**vLLM**、**SGLang**、**TensorRT-LLM**、**TGI**、**LMDeploy**、**llama.cpp
的 server**，见《[编译器与推理引擎](/0750_Hardware_Lib_Compiler)》。**硬件选型联系**：Decode
看**带宽与容量**（HBM 容量决定模型加 KV 能容纳多大并发），Prefill
看算力；见《[典型模型的算力与带宽需求估算](/0766_Hardware_AI_Reference)》。

## 相关文章

  - 效率优化见《[推理效率](/0765_Hardware_AI_Inference_Efficiency)》；新架构见《[Hopper 与
    Blackwell](/0745_Hardware_GPU_LLM_Architecture)》。

## Reference

  - Kwon et al., *Efficient Memory Management for Large Language Model
    Serving with PagedAttention*, SOSP 2023
  - Yu et al., *Orca: A Distributed Serving System for Transformer-Based
    Generative Models*, OSDI 2022
  - Zhong et al., *DistServe*, OSDI 2024；Patel et al., *Splitwise*, ISCA
    2024
  - [vLLM](https://docs.vllm.ai/)
