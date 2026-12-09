-----

| Title     | Hardware AI Training Parallel                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:52:20Z`                               |
| Updated @ | `2026-12-09T10:59:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/763) |

-----

# 训练并行：数据 张量 流水并行 集合通信与稳定性

单卡装不下、算不完，训练就要在成百上千张 GPU
上**并行**。并行方式决定**通信量**，通信量决定对**互连带宽**的需求。本文讲三件事：数据并行、张量并行、流水并行及其互连需求；集合通信（AllReduce）与带宽模型；大规模训练的稳定性（掉卡、慢节点、检查点）。显存见《[训练显存](/0762_Hardware_AI_Training_Memory)》，互连见《[多
GPU](/0741_Hardware_GPU_MultiGPU)》《[GPU
互连](/0421_Hardware_GPU_Interconnect)》。

## 数据并行 张量并行 流水并行 与互连需求

| 并行方式                    | 切分对象                                          | 通信                                                                  | 互连需求                                                                    |
| ----------------------- | --------------------------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **数据并行（DP）**            | 每卡持有**完整模型**，处理不同数据                           | 每步**对梯度做 AllReduce**（参数量 × 梯度字节）                                    | 中；可与反向计算**重叠**；跨节点用 IB/以太网即可                                            |
| **ZeRO / FSDP（分片数据并行）** | 把优化器状态（ZeRO-1）、梯度（ZeRO-2）、参数（ZeRO-3）**分片**到各卡 | ZeRO-3：前向与反向时**AllGather 参数**、梯度 **ReduceScatter**，通信量约为 DP 的 1.5 倍 | 较高；显存省很多                                                                |
| **张量并行（TP）**            | 把**每层的矩阵**切到多卡（Megatron：MLP 列切分后行切分，注意力按头切分）  | **每层前向与反向各 2 次 AllReduce**（激活张量大小：$b \\cdot s \\cdot h$）            | **极高**，要求节点内 **NVLink/NVSwitch**；一般 TP ≤ 8 卡（单节点），跨节点会严重拖慢              |
| **流水并行（PP）**            | 把**层分成多个阶段**放在不同卡                             | 阶段间点对点传激活与梯度（量小）                                                    | 低；可跨节点；有**气泡（bubble）**：空闲比例约 $(p-1)/m$（$p$ 为阶段数，$m$ 为微批数）；1F1B、交错调度减小气泡 |
| **序列并行 / 上下文并行（SP/CP）** | 沿**序列维度**切                                    | 注意力的 KV 环形交换（Ring Attention）                                        | 长上下文训练                                                                  |
| **专家并行（EP，MoE）**        | 不同**专家**放不同卡                                  | **All-to-All**（token 路由）                                            | 对带宽与延迟都敏感，All-to-All 难优化                                                |

表中四列：「并行方式」「切分对象」「通信」「互连需求」。**3D 并行的典型配置**：**节点内 TP（NVLink）× 节点间 PP × 全局
DP（或 FSDP）**，让**通信量最大的放在带宽最高的互连上**，见《[网络性能
数据中心拓扑](/0752_Hardware_Network_Stack)》。**示例**：1024 卡 = TP 8
× PP 16 × DP 8。**选择依据**：模型能否装进单卡（决定要不要 TP/PP）、**全局批量**（DP
度受限于批量与收敛性）、**互连拓扑**、**气泡与利用率**。性能指标 **MFU（Model
FLOPs Utilization）**：实际模型 FLOPs / 硬件峰值，大规模训练常见 **35% 到 55%**
量级，是衡量并行与系统效率的核心指标。

## 集合通信 AllReduce 与带宽模型

**集合通信原语**：Broadcast、Reduce、**AllReduce**（归约并分发给所有）、**AllGather**、**ReduceScatter**、**All-to-All**。**AllReduce
= ReduceScatter + AllGather**。

**环形 AllReduce**（NCCL 常用）：$N$ 个节点，数据量 $S$ 字节，切成 $N$ 份，两个阶段各 $N-1$
步；每个节点发送与接收的总量：

$$ T\_{\\text{ring}} = 2,\\frac{N-1}{N},\\frac{S}{B} + 2(N-1),\\alpha $$

其中：$B$ 为单向链路带宽，$\\alpha$ 为每步的启动延迟。当 $N$ 很大，带宽项趋近
$2S/B$，**与节点数无关**（环形算法的带宽最优性），但**延迟项随 $N$
线性增长**。**算法选择**：

| 算法                             | 特点                                                              |
| ------------------------------ | --------------------------------------------------------------- |
| **Ring**                       | 带宽最优，延迟 $O(N)$，大消息                                              |
| **Tree / Double Binary Tree**  | 延迟 $O(\\log N)$，小消息与大规模                                         |
| **Recursive Halving/Doubling** | 小到中等消息                                                          |
| **层次化（节点内先归约，再跨节点）**           | 利用 NVLink 带宽高于 IB，NCCL 自动                                       |
| **SHARP（网内归约）**                | 交换机做归约，降低数据量，见《[网络性能 InfiniBand](/0752_Hardware_Network_Stack)》 |

表中两列：「算法」「特点」。**总线带宽（bus bandwidth）**：`nccl-tests` 报告的 busbw = 算法带宽 ×
修正因子（AllReduce 为 $2(N-1)/N$），**可与硬件链路峰值直接比较**，达到 80% 到 95%
是正常的。**对训练时间的估计**：DP 的 AllReduce 时间 ≈ $2 \\times
\\text{梯度字节} / B\_{\\text{有效}}$；若梯度 14 GB（70 亿参数 BF16）、有效带宽 50
GB/s，约 0.56
秒，要**与反向计算重叠**才不拖累。**优化**：**梯度分桶**（bucket）按到达顺序异步通信；**压缩**（低精度通信，FP8/INT8
梯度）；**拓扑感知的进程放置**（TP 组在同节点，DP 组跨节点同 rail）；**减少同步**（本地
SGD、异步，较少用）；**通信与计算重叠**，见《[GPU
软件优化](/0742_Hardware_GPU_Software)》。调试：`NCCL_DEBUG=INFO`、`NCCL_ALGO`、`NCCL_IB_HCA`、`nccl-tests`。

## 训练稳定性 掉卡 慢节点与检查点

**大规模的现实**：数千卡训练数周，**故障是常态**（公开报告：数千卡规模平均几小时到几天就有一次硬件或软件故障；常见原因 GPU
与显存错误、NVLink/IB 链路抖动、主机与电源问题、软件缺陷）。

| 问题                     | 表现                                   | 应对                                                                                                                        |
| ---------------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **掉卡 / GPU 故障**        | Xid 错误、`fallen off the bus`、ECC 不可纠错 | 监控与告警，见《[DCGM](/0747_Hardware_Tools_Observability)》《[GPU 调试](/0743_Hardware_GPU_DebugTools)》；**自动摘除节点**，替换备用节点并**从检查点恢复** |
| **慢节点（straggler）**     | 个别卡降频、PCIe/NVLink/网卡降速、热降频           | 同步训练的速度由**最慢者**决定；对每卡**计时与基线对比**，自动检测异常并隔离，见《[GPU 功耗 DVFS 与降频原因](/0746_Hardware_GPU_LLM_Platform)》                        |
| **网络故障**               | 超时、挂起                                | NCCL 超时设置、重试；拓扑与光模块问题，见《[光模块与线缆](/0753_Hardware_Network_Advanced)》                                                        |
| **数值不稳定（loss 尖峰、NaN）** | 突然发散                                 | **回退到更早的检查点**并跳过问题数据批次、降低学习率、调整初始化；梯度裁剪；监控梯度范数；排除**硬件静默错误**（见《[静默数据错误](/0760_Hardware_Datacenter_Reliability)》）           |
| **数据加载瓶颈**             | GPU 利用率低                             | 预取、并行解码、**存储吞吐**，见《[存储进阶](/0734_Hardware_Storage_Advanced)》                                                               |
| **软件版本漂移**             | 节点间驱动与库不一致                           | 统一镜像与基线                                                                                                                   |

表中三列：「问题」「表现」「应对」。**检查点（checkpoint）**：周期性保存模型、优化器状态、数据加载器位置、随机数状态。

| 策略        | 说明                                                                                                                                           |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **频率权衡**  | 太频繁耗时（写入数百 GB 到 TB），太稀疏则故障时损失大；最优间隔约 $\\sqrt{2 \\cdot T\_{\\text{ckpt}} \\cdot \\text{MTBF}}$（Young/Daly 公式），其中 $T\_{\\text{ckpt}}$ 为一次检查点耗时 |
| **异步检查点** | 先把状态**拷贝到 CPU 内存**（快），后台再写存储，训练不被阻塞（PyTorch Distributed Checkpoint、Megatron、DeepSpeed、**Check-N-Run** 一类）                                    |
| **分片并行写** | 每个 rank 写自己的分片，聚合带宽高；\*\*可重新分片（resharding）\*\*以便更换并行配置后恢复                                                                                    |
| **多级存储**  | 本地 NVMe / 内存快速层 + 远端并行文件系统或对象存储                                                                                                              |
| **验证**    | 恢复后 loss 曲线应连续；定期做**恢复演练**                                                                                                                   |
| **弹性训练**  | **torchrun/elastic**、节点故障后缩小规模继续；热备节点                                                                                                        |

表中两列：「策略」「说明」。**评价指标**：**有效训练时间占比（goodput）** = 有效推进的时间 /
总时间，扣除故障、回滚、重启、检查点开销；工程目标是把 goodput 提高到
90%
以上。**预防**：上线前**压力测试每节点与每链路**，见《[机队管理与固件合规](/0759_Hardware_Datacenter_Infra)》；预测性维护，见《[预测性维护](/0760_Hardware_Datacenter_Reliability)》。

## 相关文章

  - 显存见《[训练显存](/0762_Hardware_AI_Training_Memory)》；推理侧见《[推理服务](/0764_Hardware_AI_Inference_Serving)》。

## Reference

  - Shoeybi et al., *Megatron-LM: Training Multi-Billion Parameter
    Language Models Using Model Parallelism*, 2019
  - Narayanan et al., *Efficient Large-Scale Language Model Training on
    GPU Clusters Using Megatron-LM*, SC 2021
  - [NCCL](https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/index.html)；[nccl-tests](https://github.com/NVIDIA/nccl-tests)
  - Meta, *The Llama 3 Herd of Models*（训练基础设施与故障统计章节）
