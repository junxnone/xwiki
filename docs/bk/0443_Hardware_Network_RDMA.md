-----

| Title     | Hardware Network RDMA                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:41Z`                               |
| Updated @ | `2026-11-29T15:32:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/443) |

-----

# RDMA 与 InfiniBand

**RDMA（Remote Direct Memory Access，远程直接内存访问）**
允许一台机器的网卡**直接读写另一台机器的内存**，不经过对端
CPU，也绕过本机内核协议栈。它是大规模 AI 训练集群、分布式存储和 HPC 的基础网络技术。本文介绍 RDMA 相比 TCP
的优势、三种实现（InfiniBand / RoCE / iWARP）、核心编程概念、GPUDirect
RDMA、拥塞控制与常用测试工具。普通网卡基础见《[网卡 NIC](/0442_Hardware_Network_NIC)》，GPU
互连见《[GPU 互连](/0421_Hardware_GPU_Interconnect)》。

## 为什么需要 RDMA

``` mermaid
flowchart LR
    subgraph TCP["TCP/IP 路径"]
        A1["应用缓冲区"] --> A2["内核 socket 缓冲区<br/>(拷贝)"] --> A3["协议栈 + 中断"] --> A4["网卡"]
    end
    subgraph RD["RDMA 路径"]
        B1["应用缓冲区<br/>(已注册)"] -->|零拷贝| B4["RDMA 网卡<br/>协议由硬件实现"]
    end
```

图中：

  - 左侧 TCP 路径：数据要从应用缓冲区**拷贝到内核**，经协议栈处理并伴随中断，**消耗 CPU 并增加延迟**；
  - 右侧 RDMA 路径：应用缓冲区事先**注册（pin）** 给网卡，网卡通过 DMA 直接读写，**协议由网卡硬件完成**；
  - 结果：**延迟降到微秒级（约 1–3 μs），CPU 占用接近零，带宽可跑满线速**。

| 对比项    | TCP/IP（内核） | RDMA              |
| ------ | ---------- | ----------------- |
| 端到端延迟  | 十几到几十 μs   | **约 1–3 μs**      |
| 数据拷贝   | 多次         | **零拷贝**           |
| CPU 参与 | 每包参与       | **几乎不参与数据路径**     |
| 编程模型   | socket     | verbs（队列对 + 完成队列） |

表中三列：「对比项」是维度，另两列为两种技术的典型表现（具体数值因网卡/拓扑而异）。

## 三种实现

| 实现                                        | 链路层          | 特点                                          |
| ----------------------------------------- | ------------ | ------------------------------------------- |
| **InfiniBand（IB）**                        | 专用 IB 网络与交换机 | 原生无损、低延迟、自带拥塞控制与 Subnet Manager，HPC/AI 集群常用 |
| **RoCE v2（RDMA over Converged Ethernet）** | 以太网 + UDP/IP | 用普通以太网交换机，**需要配置无损（PFC）与 ECN**；可路由，数据中心最常用  |
| **iWARP**                                 | 以太网 + TCP    | 基于 TCP，拥塞/丢包处理成熟，但支持面较窄                     |

表中三列：「实现」是名称，「链路层」是底层承载网络，「特点」是主要取舍。当下 AI 训练集群主要是 **InfiniBand（NVIDIA
Quantum 系列）** 与 **RoCE v2（以太网）** 两条路线。

## 核心概念（verbs 编程模型）

| 概念                        | 含义                                              |
| ------------------------- | ----------------------------------------------- |
| **PD（Protection Domain）** | 保护域，资源隔离单位                                      |
| **MR（Memory Region）**     | 注册的内存区域；注册时被锁定（pin）并得到 **lkey/rkey** 供本地/远端访问   |
| **QP（Queue Pair）**        | 队列对 = 发送队列 + 接收队列，通信端点；常见类型 RC（可靠连接）、UD（不可靠数据报） |
| **CQ（Completion Queue）**  | 完成队列，操作完成后网卡在此投递完成事件，软件**轮询**获取                 |
| **WR / WQE**              | 工作请求，应用提交给 QP 的一次操作                             |

表中两列：「概念」是 verbs 对象，「含义」是作用。

操作语义分两类：

  - **双边操作（Send/Recv）**：发送方发送，接收方必须预先投递接收缓冲；
  - **单边操作（RDMA Read/Write）**：**发起方直接读写对端已注册内存，对端 CPU 完全不参与**，这是 RDMA
    最有特色的能力。

## GPUDirect RDMA

默认情况下，GPU 数据要先拷贝到主机内存，再由网卡发送。**GPUDirect RDMA** 让网卡通过 PCIe **直接读写 GPU
显存**：

``` mermaid
flowchart LR
    G1["GPU 显存 (节点 A)"] -->|PCIe P2P| N1["网卡 A"] -->|IB/RoCE 网络| N2["网卡 B"] -->|PCIe P2P| G2["GPU 显存 (节点 B)"]
```

图中：

  - 数据从节点 A 的 GPU 显存出发，经 PCIe 点对点（P2P）到网卡，经网络到节点 B 的网卡，再直接写入节点 B 的 GPU
    显存；
  - **全程不经过主机内存和 CPU 拷贝**，是多机多卡训练（NCCL）高效通信的基础；
  - 有效的前提是**网卡与 GPU 在 PCIe 拓扑上足够近**（最好挂在同一 PCIe 交换机/根复合体下），可用
    `nvidia-smi topo -m` 查看，PCIe
    拓扑见《[板级互连](/0444_Hardware_Board_Interconnect)》。

## 集合通信带宽估算

分布式训练中最常用的 **AllReduce** 在 $N$ 个节点上用环形算法时，每个节点总共收发的数据量约为：

$$ V = 2,\\frac{N-1}{N},S $$

其中：

  - $V$：每个节点在一次 AllReduce 中需要发送（和接收）的数据量，单位字节；
  - $S$：参与规约的数据总大小（如梯度字节数）；
  - $N$：参与的节点（或 GPU）数；当 $N$ 很大时 $V\\to 2S$，**与节点数几乎无关**，这是环形算法扩展性好的原因。

据此，通信时间下限约为 $V/B$（$B$ 为每节点网络带宽），可以估计网络是否成为训练瓶颈。

## 无损网络与拥塞控制（RoCE）

RDMA 的 RC 传输对丢包很敏感（丢包会触发昂贵的重传），所以 RoCE 网络通常需要：

  - **PFC（Priority Flow
    Control）**：基于优先级的链路层暂停，避免交换机缓冲溢出丢包；但配置不当可能引起**死锁或队头阻塞（PFC
    storm）**；
  - **ECN + DCQCN**：交换机在拥塞时标记报文，发送端据此降速，**在拥塞前主动限速**；
  - 合理的 **MTU（常用 4096）**、**流量分类（DSCP/TC）** 与 ECMP 负载均衡。

## 常用工具

``` bash
ibv_devices                  # 列出 RDMA 设备
ibv_devinfo                  # 设备/端口状态、速率、MTU
ibstat                       # IB 端口状态（需 infiniband-diags）
rdma link show               # 新版 iproute2：RDMA 链路
ib_write_bw -d mlx5_0 -a     # 服务端：RDMA Write 带宽测试（perftest）
ib_write_bw -d mlx5_0 <服务端IP> -a   # 客户端
ib_send_lat -d mlx5_0        # 延迟测试
./all_reduce_perf -b 8 -e 1G -f 2 -g 8   # nccl-tests：集合通信测试
```

使用方式：

  - **perftest（`ib_write_bw`、`ib_read_lat` 等）** 先验证**裸 RDMA
    性能**是否达到线速，再看上层框架；
  - **nccl-tests** 验证多机多卡的集合通信带宽；
  - 带宽偏低时先查**网卡与 GPU 的 PCIe/NUMA 拓扑、线缆与光模块、PFC/ECN 配置、MTU**。

## 小结

  - RDMA = **零拷贝 + 内核旁路 + 硬件协议**，延迟微秒级、CPU 几乎不参与；
  - 路线：**InfiniBand** 最原生，**RoCE v2** 复用以太网但需无损配置；
  - **GPUDirect RDMA** 让网卡直读 GPU 显存，是多机训练基础；
  - 先用 perftest 看裸性能，再用 nccl-tests 看集合通信，最后看框架。

## Reference

  - [NVIDIA: GPUDirect
    RDMA](https://docs.nvidia.com/cuda/gpudirect-rdma/)
  - [linux-rdma/perftest](https://github.com/linux-rdma/perftest)
  - [NVIDIA/nccl-tests](https://github.com/NVIDIA/nccl-tests)
