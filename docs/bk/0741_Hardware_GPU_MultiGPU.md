-----

| Title     | Hardware GPU MultiGPU                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:49:42Z`                               |
| Updated @ | `2026-12-09T10:57:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/741) |

-----

# 多 GPU：统一内存 NVSwitch 拓扑与 MIG MPS

一块 GPU 不够用，就要多卡协作；一块 GPU 太强，又要切给多个用户。本文讲三件事：**统一内存**让 CPU 与 GPU
共享地址空间，**NVSwitch 与多 GPU 拓扑**决定卡间带宽，**MIG 与 MPS**
让一张卡被多个任务共享。基础见《[GPU 互连 NVLink 与
PCIe](/0421_Hardware_GPU_Interconnect)》《[GPU
虚拟化与分区](/0439_Hardware_GPU_Virtualization)》《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》。

## 统一内存与页迁移

**统一内存（Unified/Managed Memory）**：`cudaMallocManaged` 分配的内存在 CPU 与 GPU
看来是**同一个指针**，系统按需迁移页。

| 机制             | 说明                                                                                                         |
| -------------- | ---------------------------------------------------------------------------------------------------------- |
| **按需缺页迁移**     | GPU 访问不在显存中的页，触发缺页，驱动把页从主存迁到显存（Pascal 起硬件支持缺页）；CPU 访问显存中的页则反向迁移                                            |
| 超额订阅           | 显存放不下的工作集，页被换出到主存，**使程序在显存不足时仍可运行**（性能下降）                                                                  |
| **提示**         | `cudaMemAdvise`（`SetPreferredLocation`、`SetAccessedBy`、`SetReadMostly`）、`cudaMemPrefetchAsync` 提前迁移，避免缺页延迟 |
| **系统分配内存直接访问** | 在支持 **HMM/ATS** 的平台（Linux HMM，Grace Hopper 的 NVLink-C2C），GPU 可直接访问 `malloc` 的内存，无需特殊分配                     |
| 一致性            | NVLink-C2C 的 Grace Hopper 提供**硬件缓存一致**的 CPU-GPU 内存；PCIe 平台上通过页迁移保持一致                                       |
| Apple、AMD APU  | 物理上共享同一内存，见《[Apple GPU 与统一内存](/0438_Hardware_GPU_Apple)》                                                   |

表中两列：「机制」「说明」。**性能要点**：缺页迁移的粒度与延迟让**首次访问很慢**；对已知访问模式必须 **prefetch**；多个
GPU 同时访问同一页会产生**页抖动**，用 `ReadMostly`
复制；**与显式拷贝相比**，统一内存简化编程但最优性能通常仍需调优，用
`nsys` 观察 `Unified Memory` 事件。

## NVSwitch 与多 GPU 拓扑

多 GPU 的卡间带宽取决于**拓扑**：

| 拓扑                       | 说明                                                 | 带宽特征                                                                                                     |
| ------------------------ | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 仅 PCIe                   | 卡经 CPU 根复合体或 PCIe 交换芯片互连                           | 受 PCIe 带宽与 CPU 拓扑限制；跨 CPU 插槽的路径更慢                                                                        |
| **NVLink 点对点**（桥接）       | 相邻的卡成对直连                                           | 成对高带宽，其余走 PCIe                                                                                           |
| **NVSwitch**             | 专用交换芯片，所有 GPU 与交换芯片相连，**任意两卡全带宽通信（全互连）**           | DGX 与 HGX 平台，见《[参考服务器 HGX DGX 形态](/0746_Hardware_GPU_LLM_Platform)》；第三代起 NVSwitch 支持**在交换芯片内做归约**（SHARP） |
| **NVLink Switch 系统**     | 跨节点用 NVLink 交换机连接多个节点（如 GB200 NVL72 的机柜级 NVLink 域） | 机柜内 72 卡全互连                                                                                              |
| AMD Infinity Fabric 环/网格 | 卡间 xGMI 连接                                         | 拓扑依平台                                                                                                    |

表中三列：「拓扑」「说明」「带宽特征」。**查看拓扑**：`nvidia-smi topo -m` 输出矩阵：`NV#`（经 \# 条
NVLink）、`PIX`（同一 PCIe 交换芯片）、`PXB`（跨多个 PCIe 桥）、`PHB`（经 CPU 主桥）、`NODE`（同
NUMA 节点内跨主桥）、`SYS`（跨 NUMA/QPI）。**用法**：通信密集任务（张量并行）应放在 **NV 互连组**内；用
`NCCL_DEBUG=INFO` 看实际选择的通信路径，用 `nccl-tests`（`all_reduce_perf`）测带宽；绑定 CPU
与 NIC 的亲和（GPU 与 NIC 在同一 PCIe 交换芯片下可用 GPUDirect RDMA）；NUMA
对齐见《[NUMA](/0158_Hardware_NUMA)》。集合通信模型见《[集合通信 AllReduce
与带宽模型](/0763_Hardware_AI_Training_Parallel)》。

## MIG 与 MPS

| 技术                             | 层次                    | 隔离性                        | 说明                                                                                                                                                                  |
| ------------------------------ | --------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MIG（Multi-Instance GPU）**    | **硬件分区**（A100、H100 等） | **强**：独立的 SM、L2 与显存带宽、故障隔离 | 把一张 GPU 切成最多 7 个**实例**（GPU Instance），每个有专用的计算与内存资源，对用户像一张小 GPU；配置如 `1g.5gb`、`2g.10gb`、`7g.40gb`；切换需要空闲 GPU，用 `nvidia-smi mig` 管理；容器与 Kubernetes（device plugin）按实例调度 |
| **MPS（Multi-Process Service）** | **软件层**               | 弱：共享同一上下文的资源               | 让多个进程的 kernel **同时在 GPU 上并发**（默认多进程时间片轮转，内核不并发）；可设置每个客户端可用的 SM 比例（`CUDA_MPS_ACTIVE_THREAD_PERCENTAGE`）；一个进程崩溃可能影响其他                                                 |
| **时间片（time-slicing）**          | 驱动                    | 无资源隔离                      | 多个上下文轮流使用 GPU，吞吐可能降                                                                                                                                                 |
| **vGPU**                       | 虚拟化层                  | 依配置                        | 见《[GPU 虚拟化与分区](/0439_Hardware_GPU_Virtualization)》                                                                                                                  |

表中四列：「技术」「层次」「隔离性」「说明」。**选型**：多租户与服务质量（SLA）要求用 MIG；同一用户的多个小进程想提高利用率用
MPS（如多个推理进程共享一张卡）；两者可叠加使用。**限制**：MIG 实例**之间无 NVLink**，实例的大小固定，**碎片**（如
7 个 1g 实例用不完 3g 的需求）；MIG 实例上不能做多 GPU 通信。**监控**：DCGM 对 MIG
实例有独立指标，见《[DCGM 与 GPU
集群监控](/0747_Hardware_Tools_Observability)》。

## 相关文章

  - GPU 微架构见《[GPU 微架构](/0740_Hardware_GPU_Microarch)》；软件优化见《[GPU
    软件](/0742_Hardware_GPU_Software)》。

## Reference

  - [CUDA Unified
    Memory](https://developer.nvidia.com/blog/unified-memory-cuda-beginners/)
  - [NVIDIA Multi-Instance GPU User
    Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)
  - [NVIDIA MPS
    Documentation](https://docs.nvidia.com/deploy/mps/index.html)
  - [NCCL Documentation](https://docs.nvidia.com/deeplearning/nccl/)
