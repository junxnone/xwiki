-----

| Title     | Hardware GPU Interconnect                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:34Z`                               |
| Updated @ | `2026-11-29T13:32:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/421) |

-----

# 多 GPU 互联与通信

训练大模型一块 GPU 装不下、算不完，必须用**多块甚至数万块 GPU 协同工作**。此时**GPU
之间交换数据的速度**往往比单卡算力更决定整体效率：梯度要同步、张量要切分、激活要传递。多
GPU 互联涉及三层：**卡内带宽 → 机内互联（NVLink / PCIe）→ 机间网络（InfiniBand /
以太网）**，再加上集合通信库（NCCL）把它们组织起来。本文说明这几层的带宽量级、通信模式和排查方法。拓扑查看见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》，PCIe
见《[PCIe 基础](/0342_Hardware_PCIe)》。

## 互联的层次与带宽

``` mermaid
flowchart TB
    L0["显存（HBM）<br/>卡内 · 约 2~8 TB/s"] --> L1["NVLink / NVSwitch<br/>机内 GPU 间 · 数百 GB/s ~ 约 1.8 TB/s（每 GPU 总带宽）"]
    L1 --> L2["PCIe<br/>GPU 与 CPU、机内备选路径 · 约 32~64 GB/s 单向（Gen4/5 x16）"]
    L2 --> L3["网卡 + InfiniBand / RoCE<br/>机间 · 每卡 100~400 Gb/s ≈ 12.5~50 GB/s"]
```

图中：

  - **越往下，带宽越低，差距是数量级的**：显存带宽比 NVLink 高几倍，NVLink 比 PCIe 高一个数量级，PCIe
    又比机间网络高几倍。
  - 因此多 GPU 训练的并行策略要**把通信最密集的部分放在带宽最高的层级**：张量并行在 NVLink 域内，数据并行 /
    流水线并行可以跨机。

| 互联                       | 范围           | 单向带宽（量级）                                                                 | 说明                                                              |
| ------------------------ | ------------ | ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| HBM                      | 卡内           | 2\~8 TB/s                                                                | 见《[HBM](/0376_Hardware_Memory_HBM)》                             |
| **NVLink**（第 3\~5 代）     | 机内 GPU ↔ GPU | A100：约 300 GB/s 单向；H100：约 450 GB/s；Blackwell：约 900 GB/s（每 GPU 总带宽，随代际翻倍） | NVIDIA 专有，点对点高速链路                                               |
| **NVSwitch**             | 机内 / 机柜内全互联  | 让 8 个、甚至几十个 GPU **全带宽两两互通**                                              | 交换芯片，类似网络交换机                                                    |
| PCIe Gen4 x16            | 机内通用         | 约 32 GB/s 单向（实测 25\~28）                                                  | 所有 GPU 都有；经 CPU 根复合体或 PCIe 交换芯片                                 |
| PCIe Gen5 x16            | 机内通用         | 约 64 GB/s 单向                                                             | 见《[PCIe 基础](/0342_Hardware_PCIe)》                               |
| **InfiniBand**（NDR 400G） | 机间           | 每端口约 50 GB/s                                                             | 低延迟、支持 RDMA，见《[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)》 |
| 以太网 / RoCE（100\~400 GbE） | 机间           | 12.5\~50 GB/s                                                            | 成本较低，RoCE 提供 RDMA                                               |

表中四列：「互联」是名称，「范围」是应用层级，「单向带宽」是数量级（公开资料，随代际和型号变化），「说明」是特点。

## 机内拓扑：为什么要看 `topo -m`

``` mermaid
flowchart TB
    subgraph NODE["一台 8 卡服务器"]
        direction TB
        subgraph SW["NVSwitch 全互联（HGX / DGX）"]
            G0["GPU0"] --- NVS(("NVSwitch")) --- G1["GPU1"]
            G2["GPU2"] --- NVS --- G3["GPU3"]
            G4["GPU4"] --- NVS --- G5["GPU5"]
            G6["GPU6"] --- NVS --- G7["GPU7"]
        end
        CPU0["CPU 0"] -.PCIe.- G0
        CPU1["CPU 1"] -.PCIe.- G4
        NIC["网卡 × 8（每 GPU 一块，GPUDirect RDMA）"] -.PCIe.- G0
    end
```

图中：

  - **有 NVSwitch 的机器**（如 DGX / HGX）：8 块 GPU **全互联**，任意两卡通信带宽相同。
  - **没有 NVSwitch 的机器**（如普通 PCIe 服务器）：GPU 之间只能通过 **PCIe**，经过 CPU 或 PCIe
    交换芯片，**跨 CPU 的两块 GPU 还要经过 UPI / Infinity
    Fabric**，带宽低、延迟高，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》。
  - 每块 GPU 配一块网卡并使用 **GPUDirect RDMA**，数据**不经过 CPU** 就能从显存直接发往网络。

`nvidia-smi topo -m`
输出的矩阵（`NV#`、`PIX`、`PXB`、`PHB`、`NODE`、`SYS`）就是在描述这种拓扑，**连接越靠前越快**，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》。

## 集合通信

多 GPU 训练里**最常见的通信是"集合通信（Collective Communication）"**——所有 GPU 一起参与的数据交换：

| 操作                | 含义                                        | 典型用途                  |
| ----------------- | ----------------------------------------- | --------------------- |
| **AllReduce**     | 每个 GPU 有一份数据，**求和（或其他归约）后每个 GPU 都得到完整结果** | 数据并行的**梯度同步**         |
| **Broadcast**     | 一个 GPU 把数据发给所有 GPU                        | 分发初始权重                |
| **AllGather**     | 每个 GPU 有一块数据，**所有 GPU 得到拼起来的完整数据**        | 张量并行、ZeRO / FSDP 收集权重 |
| **ReduceScatter** | 先归约，再把结果**分片**给各个 GPU                     | ZeRO / FSDP 分片梯度      |
| **All-to-All**    | 每个 GPU 向每个其他 GPU 发送不同的数据                  | MoE（专家并行）的 token 路由   |
| **Send / Recv**   | 点对点传输                                     | 流水线并行传递激活             |

表中三列：「操作」是名称，「含义」是语义，「典型用途」是场景。其中 **AllReduce = ReduceScatter +
AllGather**。

### Ring AllReduce：带宽最优的算法

$N$ 个 GPU 排成环，数据切成 $N$ 份，分两阶段完成：

``` mermaid
flowchart LR
    G0["GPU 0"] --> G1["GPU 1"] --> G2["GPU 2"] --> G3["GPU 3"] --> G0
```

图中：

  - **阶段 1：ReduceScatter（$N-1$ 步）**：每步每个 GPU
    把一份数据发给下一个邻居，并与收到的数据累加，**$N-1$
    步后每个 GPU 持有一份已完全归约的数据**。
  - **阶段 2：AllGather（$N-1$ 步）**：再沿着环传递这些归约后的分片，**$N-1$ 步后每个 GPU
    都有完整结果**。
  - 每个 GPU **只与相邻的两个 GPU 通信**，通信量均匀分布。

通信时间（忽略延迟）：

$$ T\_{\\text{ring}} = 2,\\frac{N-1}{N},\\frac{S}{B} $$

其中：

  - $T\_{\\text{ring}}$：Ring AllReduce 的通信时间
  - $N$：GPU 数量
  - $S$：每个 GPU 要归约的数据量（字节），如梯度大小
  - $B$：**单个 GPU 的链路带宽**（单向）
  - $2(N-1)/N$：每个 GPU 发送的数据总量相对 $S$ 的倍数，**当 $N$ 很大时趋近于 2，几乎与 $N$ 无关**

结论：**Ring AllReduce 的通信时间几乎不随 GPU 数增加而变长，只取决于数据量和链路带宽**，所以它是带宽最优的。例如 10
GB 的梯度、链路 100 GB/s：$T \\approx 2 \\times 10 / 100 = 0.2$ s（$N$ 很大时）。

### 其他算法

| 算法                     | 特点                            | 适用            |
| ---------------------- | ----------------------------- | ------------- |
| **Ring**               | 带宽最优，延迟随 $N$ 线性增长（$2(N-1)$ 步） | 大消息、中小规模      |
| **Tree（双二叉树）**         | 延迟 $O(\\log N)$，带宽略逊          | 大规模、小消息       |
| **NVLS（NVLink SHARP）** | 在 NVSwitch 内完成归约              | 新一代 NVLink 系统 |
| **分层 / 多级**            | 机内先用 NVLink 归约，再跨机用网络，减少跨机流量  | **多机训练的标准做法** |

表中三列：「算法」是名称，「特点」是性能特性，「适用」是场景。NCCL 会根据拓扑和消息大小**自动选择**。

## NCCL 与通信库

| 库                                                  | 说明                                                                                                  |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **NCCL（NVIDIA Collective Communications Library）** | **事实标准**，PyTorch / TensorFlow 的 GPU 多卡通信默认后端；自动探测拓扑，选择 NVLink / PCIe / IB                           |
| RCCL                                               | AMD ROCm 上的对应实现，API 兼容 NCCL                                                                         |
| oneCCL                                             | Intel 的集合通信库，用于 CPU / Intel GPU                                                                     |
| MPI（OpenMPI、MVAPICH2 等）                            | 通用的消息传递，CUDA-aware MPI 可以直接传 GPU 显存，见 [OpenMPI](https://junxnone.github.io/opt/#/0035_PARA_OpenMPI) |
| Gloo                                               | PyTorch 的 CPU 后端                                                                                    |

表中两列：「库」是名称，「说明」是特点。

``` bash
# 查看 NCCL 使用了什么传输、拓扑
NCCL_DEBUG=INFO python -m torch.distributed.run --nproc_per_node=8 train.py
# 输出里能看到 "via NVLink"、"via P2P/IPC"、"via NET/IB"、"via SHM" 等

# 官方基准：测 AllReduce 的带宽
git clone https://github.com/NVIDIA/nccl-tests && cd nccl-tests && make
./build/all_reduce_perf -b 8 -e 1G -f 2 -g 8
```

`all_reduce_perf` 输出的 **`busbw`（总线带宽）** 是衡量互联质量的指标，应当接近链路的理论带宽。

## 并行策略与通信

| 并行方式               | 通信内容                                 | 通信量与频率          | 适合的互联             |
| ------------------ | ------------------------------------ | --------------- | ----------------- |
| **数据并行（DP / DDP）** | 梯度 AllReduce                         | 每步一次，量大（= 模型大小） | 机间也可，需要与计算重叠      |
| **张量并行（TP）**       | 每层前向 / 反向都要 AllReduce / AllGather 激活 | **每层多次**，延迟敏感   | **必须在 NVLink 域内** |
| **流水线并行（PP）**      | 相邻阶段传递激活                             | 点对点，量较小         | 可跨机，对带宽要求低        |
| **ZeRO / FSDP**    | AllGather 权重、ReduceScatter 梯度        | 每层，量大           | NVLink 或高速网络      |
| **专家并行（MoE）**      | All-to-All 路由 token                  | 每个 MoE 层，难以重叠   | 需要高带宽、低延迟的互联      |

表中四列：「并行方式」是策略，「通信内容」是数据，「通信量与频率」是特征，「适合的互联」是建议。框架实现见 [多 GPU
训练](https://junxnone.github.io/aiwiki/#/0338_Tools_Pytorch_mGPUs)、[DDP](https://junxnone.github.io/aiwiki/#/0597_Tools_Pytorch_mGPUs_DDP)、[FSDP2](https://junxnone.github.io/aiwiki/#/0598_Tools_Pytorch_mGPUs_FSDP)、[张量并行
/
流水线并行](https://junxnone.github.io/aiwiki/#/0599_Tools_Pytorch_mGPUs_Parallelism)。

## 计算与通信重叠

通信时间不应暴露在关键路径上：

  - **梯度分桶（bucketing）**：反向传播时，一层的梯度一算出来就立刻发起
    AllReduce，**与后续层的反向计算同时进行**。PyTorch
    DDP 默认这样做。
  - **使用独立的 CUDA stream** 执行通信，与计算内核并发，见《[GPU
    优化实战](/0413_Hardware_GPU_Optimize)》中的传输与计算重叠。
  - **通信压缩**：使用 FP16 / BF16 梯度，甚至 FP8、量化通信，减半通信量，见《[FP16 与
    BF16](/0351_Hardware_Precision_FP16BF16)》。

**扩展效率**衡量多卡的收益：

$$ \\eta = \\frac{T\_1}{N \\times T\_N} $$

其中 $T\_1$ 是单卡完成固定工作的时间，$T\_N$ 是 $N$ 卡完成**同样总工作量**的时间（强扩展）；$\\eta$ 越接近
1，说明通信开销越小。

## GPUDirect 技术

| 技术                    | 作用                                                                                 |
| --------------------- | ---------------------------------------------------------------------------------- |
| **GPUDirect P2P**     | 同一台机器内 GPU 之间**直接**读写对方显存，不经过主机内存                                                  |
| **GPUDirect RDMA**    | 网卡**直接**访问 GPU 显存，跨机传输不经过 CPU 与主机内存                                                |
| **GPUDirect Storage** | NVMe 存储**直接**与 GPU 显存之间传输数据，绕过 CPU 与页缓存，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |

表中两列：「技术」是名称，「作用」是功能。

## 排查多卡性能问题

| 现象           | 可能原因                                            | 检查                                                                                        |
| ------------ | ----------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 多卡加速比很差      | 通信占比高；拓扑不佳；没有重叠                                 | `nvidia-smi topo -m`；`nccl-tests` 实测带宽；Nsight Systems 看通信与计算是否重叠                          |
| NCCL 回退到较慢路径 | 没有 P2P 支持（BIOS / IOMMU / ACS 设置）；跨 CPU          | `NCCL_DEBUG=INFO` 查看传输方式；检查 PCIe ACS、VT-d，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》 |
| 机间带宽低        | 网卡与 GPU 不在同一 PCIe 交换芯片下；网络拥塞；未启用 GPUDirect RDMA | `NCCL_IB_*` 配置；`ib_write_bw` 测试，见《[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)》       |
| 性能随机抖动       | 慢卡（降频、温度）拖慢全组；网络拥塞                              | `nvidia-smi dmon` 对比各卡时钟与温度，见《[功耗与散热预算](/0452_Hardware_Practice_PowerThermal)》            |
| 某一张卡掉队       | PCIe 降速降宽；ECC 错误                                | `lspci -vv` 对比 `LnkSta`，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》                     |

表中三列：「现象」是症状，「可能原因」是根源，「检查」是方法。

## Reference

  - [NCCL - NVIDIA Collective Communications
    Library](https://developer.nvidia.com/nccl)
  - [NVLink and NVSwitch -
    NVIDIA](https://www.nvidia.com/en-us/data-center/nvlink/)
  - [Bringing HPC Techniques to Deep Learning (Baidu Ring
    Allreduce)](https://andrew.gibiansky.com/blog/machine-learning/baidu-allreduce/)
  - [Megatron-LM: Training Multi-Billion Parameter Language Models Using
    Model Parallelism](https://arxiv.org/abs/1909.08053)
  - [nccl-tests - GitHub](https://github.com/NVIDIA/nccl-tests)
