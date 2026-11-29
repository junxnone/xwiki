---
Title | Hardware Memory CXL
-- | --
Created @ | `2026-11-29T13:32:38Z`
Updated @| `2026-11-29T13:32:38Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/422)

---
# CXL 与内存扩展

服务器内存面临两个困境：**容量**（DRAM 插槽数有限，单条容量越大越贵）和**利用率**（每台机器都按峰值配内存，大量内存长期闲置，这叫"内存搁浅"）。**CXL（Compute Express Link）** 是一种基于 PCIe 物理层的新互联标准，让 CPU 可以**通过 PCIe 插槽访问额外的内存、并与加速器共享内存**，是继 DDR 之后内存扩展与池化的主要方向。内存基础见《[DDR 与通道](/0372_Hardware_Memory_DDR)》，PCIe 见《[PCIe 基础](/0342_Hardware_PCIe)》，缓存一致性见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》。

## CXL 是什么

**CXL 运行在 PCIe 的物理层和电气规范之上**（同样的插槽、同样的链路速率），但在上面定义了**三种协议**，其中关键是**缓存一致的内存访问**：

| 协议 | 作用 | 说明 |
| -- | -- | -- |
| **CXL.io** | 基础 I/O | 本质上就是 PCIe：设备发现、配置、DMA、中断 |
| **CXL.cache** | 设备访问**主机内存**并保持缓存一致 | 加速器可以缓存主机内存的数据，硬件自动维护一致性 |
| **CXL.mem** | 主机访问**设备上的内存** | **CPU 用普通的 load / store 指令访问**，如同访问本地 DRAM，且与缓存一致 |

表中三列：「协议」是名称，「作用」是功能，「说明」是细节。**设备通过哪几种协议组合，决定了它的类型**。

### 三类设备

```mermaid
flowchart TB
    subgraph T1["Type 1：加速器（CXL.io + CXL.cache）"]
        a["智能网卡等：<br/>访问并缓存主机内存，自己没有内存供主机使用"]
    end
    subgraph T2["Type 2：带内存的加速器（io + cache + mem）"]
        b["GPU / FPGA：<br/>有自己的内存，双向一致访问"]
    end
    subgraph T3["Type 3：内存扩展器（CXL.io + CXL.mem）"]
        c["CXL 内存条 / 内存池：<br/>给主机提供额外的内存容量"]
    end
```

图中：

- **Type 1**：加速器没有可供主机使用的内存，但可以**缓存主机内存**（如需要频繁访问主机数据的智能网卡）。
- **Type 2**：加速器带有自己的内存（如 GPU 显存），主机和设备**互相**一致地访问对方的内存。
- **Type 3**：**内存扩展器**，只提供内存给主机。这是目前最先落地、最重要的一类，也是后面"内存扩展与池化"的主角。

## CXL 内存在系统里的样子

- 操作系统把 CXL 内存当作**一个新的 NUMA 节点**，通常**没有 CPU**（仅有内存），见《[NUMA](/0158_Hardware_NUMA)》。
- 访问延迟比本地 DRAM 高，**大约相当于访问远端 CPU 插槽的内存**，但容量大、可热插拔。

| 内存层 | 访问延迟（量级） | 带宽 | 容量 |
| -- | -- | -- | -- |
| 本地 DDR | 约 80~100 ns | 高（多通道） | 受插槽限制 |
| 远端 NUMA 节点 DDR | 约 140~200 ns | 受互联限制 | 同上 |
| **CXL 内存（直连 Type 3）** | **约 200~400 ns**（视设备与版本） | 取决于 CXL 链路宽度（x8 / x16，Gen5 约 32~64 GB/s） | **大，可扩展到 TB 级** |
| **CXL 内存池（经交换机）** | 更高（额外一跳，数百 ns 以上） | 共享 | 机架级 |
| NVMe SSD | 约 10~100 μs | - | 更大、持久 |

表中四列：「内存层」是类别，「访问延迟」「带宽」是数量级（随硬件而变，仅作量级参考），「容量」是规模。**CXL 内存位于 DRAM 与 SSD 之间**，是新的一层。带宽由 PCIe / CXL 链路决定，计算方式见《[PCIe 基础](/0342_Hardware_PCIe)》。

## 要解决的问题

| 问题 | CXL 的方案 |
| -- | -- |
| **容量不足** | 通过 PCIe 插槽（E3.S、PCIe 卡、内存条等形态）增加内存，**突破 CPU DDR 通道数和插槽数的限制** |
| **带宽不足** | CXL 内存是**额外的链路**，与 DDR **带宽叠加**（把部分数据放到 CXL 上，相当于增加"通道"）；对带宽受限的负载有帮助，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》 |
| **内存利用率低（搁浅）** | **内存池化（Pooling）**：多台服务器共享一个 CXL 内存池，**按需分配**，而不是每台都配满 |
| **加速器与 CPU 数据共享** | CXL.cache / CXL.mem 让加速器直接、一致地访问主机内存，**减少拷贝**，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》 |
| **持久内存的替代** | Intel Optane 持久内存（PMem）已停产，CXL 内存是**大容量内存层**的接班方向 |

表中两列：「问题」是痛点，「CXL 的方案」是对策。

## CXL 版本

| 版本 | 基于 | 主要新增 |
| -- | -- | -- |
| CXL 1.0 / 1.1 | PCIe 5.0 | 基础协议、Type 1/2/3、**直连**的内存扩展 |
| **CXL 2.0** | PCIe 5.0 | **交换机**、**内存池化**、热插拔、内存加密（IDE） |
| **CXL 3.0 / 3.1** | PCIe 6.0 | 更高带宽；**多级交换、内存共享**（多个主机一致共享同一块内存）、对等直连、**可组合的机架级架构** |

表中三列：「版本」是规范，「基于」是底层 PCIe 代际，「主要新增」是特性。目前市场上主要是 CXL 1.1 / 2.0 的 Type 3 内存扩展；CXL 3.x 的大规模共享仍在发展中。

```mermaid
flowchart LR
    subgraph SERVERS["服务器"]
        H1["主机 1"] 
        H2["主机 2"]
        H3["主机 3"]
    end
    SW["CXL 交换机"]
    subgraph POOL["CXL 内存池（Type 3 设备）"]
        M1["内存设备 1"]
        M2["内存设备 2"]
    end
    H1 --- SW
    H2 --- SW
    H3 --- SW
    SW --- M1
    SW --- M2
```

图中：

- 多台服务器通过 **CXL 交换机**连接到共享的 **CXL 内存池**。
- 内存按需**分配给不同的主机**（CXL 2.0），或**一致地共享**（CXL 3.x），提高整体利用率，也避免为每台机器预留峰值容量。

## 软件如何使用 CXL 内存

CXL 内存对应用透明地呈现为一个**无 CPU 的 NUMA 节点**，有几种使用方式：

| 方式 | 说明 | 特点 |
| -- | -- | -- |
| **显式 NUMA 绑定** | 用 `numactl --membind` / `mbind` 把特定数据放到 CXL 节点 | 精确控制，需要应用感知 |
| **内存分层（Memory Tiering）** | **内核自动把冷数据迁移到 CXL，热数据留在 DDR**（Linux 的 `demotion` / `promotion`，`numa_balancing` 的 memory tiering 模式） | **对应用透明**，需要内核支持，依赖访问热度识别 |
| **交织（interleave）** | DDR 与 CXL 按比例交织分配，**叠加带宽** | 适合带宽受限的负载；`numactl --weighted-interleave`（新内核） |
| **DAX 设备 / `devdax`** | 把 CXL 内存暴露为字符设备，应用直接 `mmap`，绕过页缓存，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 | 用于持久内存风格的应用 |
| **作为 `system-ram` 加入内存** | 内核把 CXL 内存直接并入系统内存 | 最简单 |

表中三列：「方式」是手段，「说明」是做法，「特点」是取舍。

```bash
# 查看 CXL 设备与 NUMA 节点
ls /sys/bus/cxl/devices/
cxl list -u                          # ndctl 套件中的 cxl-cli 工具
numactl -H                           # 无 CPU 的节点就是 CXL 内存
lspci | grep -i "cxl"                # 设备（Compute Express Link）

# 把内存放到 CXL 节点（假设节点 2 为 CXL）
numactl --membind=2 ./app

# 开启内核的内存分层
echo 2 | sudo tee /proc/sys/kernel/numa_balancing           # NUMA_BALANCING_MEMORY_TIERING 模式
```

## 性能考虑

| 方面 | 说明 |
| -- | -- |
| 延迟敏感 | CXL 内存延迟高于本地 DDR，**热数据应放在 DDR，冷数据放 CXL**；不适合放延迟敏感的热路径 |
| 带宽叠加 | 对带宽受限的程序（如 STREAM 类、大数据扫描）可以通过交织获得更高总带宽，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》 |
| 缓存与一致性 | CXL.mem 的数据仍经过 CPU 缓存，保持一致，见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》 |
| 页大小 | 使用大页减少 TLB 缺失，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| 可靠性 | CXL 内存同样需要 ECC / RAS，设备故障可能影响多台主机（池化时） |
| 安全 | CXL IDE 对链路加密；多租户池化需要访问隔离，见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 |

表中两列：「方面」是考虑点，「说明」是内容。

## 与其他互联的关系

| 技术 | 定位 | 与 CXL 的关系 |
| -- | -- | -- |
| **PCIe** | 通用 I/O 互联 | CXL 复用其物理层，CXL.io 就是 PCIe |
| **NVLink** | NVIDIA GPU 间 / GPU–CPU 的高速互联 | 专有，主要连接 GPU，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》 |
| **UPI / Infinity Fabric** | CPU 间互联 | CXL 面向设备与内存，不取代 CPU 间互联 |
| **CCIX、Gen-Z、OpenCAPI** | 早期的缓存一致互联标准 | 已被并入 CXL 联盟，**CXL 成为事实标准** |
| **UALink** 等 | 加速器间的开放互联 | 与 CXL 互补，面向 GPU 扩展 |

表中三列：「技术」是名称，「定位」是用途，「与 CXL 的关系」是说明。更多互联对比见《[芯片与处理器互联](/0444_Hardware_Board_Interconnect)》。

## 适用场景

| 场景 | 说明 |
| -- | -- |
| 内存数据库、缓存（Redis、SAP HANA） | 需要超大内存，冷数据放 CXL |
| 大模型推理（KV Cache） | KV Cache 容量需求大，可以放在 CXL，见《[HBM](/0376_Hardware_Memory_HBM)》 |
| 虚拟化与云 | 池化提高内存利用率，降低 TCO |
| HPC / 图计算 | 超大工作集 |
| 带宽扩展 | 在 DDR 通道不足时增加带宽 |

表中两列：「场景」是应用，「说明」是理由。

## Reference

- [Compute Express Link - Wikipedia](https://en.wikipedia.org/wiki/Compute_Express_Link)
- [CXL Consortium](https://www.computeexpresslink.org/)
- [Compute Express Link (CXL) - Linux Kernel Documentation](https://docs.kernel.org/driver-api/cxl/index.html)
- [Pond: CXL-Based Memory Pooling Systems for Cloud Platforms (ASPLOS 2023)](https://dl.acm.org/doi/10.1145/3575693.3578835)

