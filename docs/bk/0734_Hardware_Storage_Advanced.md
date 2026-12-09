-----

| Title     | Hardware Storage Advanced                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:43Z`                               |
| Updated @ | `2026-12-09T10:56:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/734) |

-----

# 存储进阶：SPDK io\_uring NVMe-oF ZNS 与 DAX

NVMe SSD
的延迟已降到十微秒量级，**软件栈开销**成为瓶颈：系统调用、内核块层、中断、拷贝都占比显著。本文讲四类进阶方向：绕开或加速内核路径（SPDK、io\_uring）、把
NVMe 延伸到网络（NVMe-oF）、改变 SSD 接口的 ZNS 与 KV SSD、绕过页缓存的
DAX。基础见《[NVMe](/0378_Hardware_Storage_NVMe)》《[存储 I/O
栈](/0419_Hardware_Storage_IOStack)》。

## SPDK 与 io\_uring

| 方案                                            | 思路                                                                   | 特点                                                                             |
| --------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **传统同步 I/O**                                  | `read`/`write` 系统调用，经内核块层与中断                                         | 简单，每次一次系统调用与上下文切换                                                              |
| **Linux AIO（libaio）**                         | 异步，`O_DIRECT`                                                        | 接口限制多（仅直接 I/O）、仍要系统调用                                                          |
| **io\_uring**                                 | 用户态与内核共享**提交队列（SQ）与完成队列（CQ）环形缓冲**                                    | 批量提交、可**轮询模式**（`IORING_SETUP_SQPOLL`、`IOPOLL`）降低系统调用，支持缓冲区与文件注册、链式请求、网络与文件统一接口 |
| **SPDK**（Storage Performance Development Kit） | **用户态 NVMe 驱动**，绕过内核（通过 VFIO/UIO 把设备映射到用户态），**轮询**完成队列，无中断、无系统调用，零拷贝 | 单核可达百万 IOPS 量级；代价是**独占设备与核心**、需要自己的存储栈（bdev 层、blobstore、nvmf 目标）               |

表中三列：「方案」「思路」「特点」。**io\_uring 工作方式**：

``` mermaid
flowchart LR
    APP["应用"] -->|"填写 SQE 到 SQ 环"| SQ["提交队列 SQ"]
    SQ --> KERN["内核（或 SQPOLL 内核线程）取走并执行"]
    KERN --> CQ["完成队列 CQ"]
    CQ -->|"读取 CQE"| APP
```

图中：应用把请求（SQE）写入共享环，**无需每次系统调用**（`io_uring_enter`
可批量提交或完全由内核线程轮询）；完成事件（CQE）放入
CQ
环。关键能力：`IOSQE_IO_LINK`（链式依赖）、固定缓冲区（`IORING_REGISTER_BUFFERS`，省去每次映射）、多发
accept/recv、零拷贝发送等。**选择建议**：多数应用用
**io\_uring**（保留内核文件系统与权限模型，改动小）；要把单盘或网络存储节点的
IOPS 与延迟压到极限、且能接受独占与自管理时用 **SPDK**；对 **I/O 栈**的完整认识见《[存储 I/O
栈](/0419_Hardware_Storage_IOStack)》。性能测量工具：`fio`（支持
`ioengine=io_uring`、`spdk`），延迟分析用 `bpftrace`，见《[eBPF 与 bpftrace
观测硬件事件](/0747_Hardware_Tools_Observability)》。

## NVMe-oF

**NVMe over Fabrics** 把 NVMe 命令集延伸到网络，使远端 SSD 像本地 NVMe 一样被访问，延迟只增加网络往返。

| 传输                                 | 说明                                                                  |
| ---------------------------------- | ------------------------------------------------------------------- |
| **RDMA**（RoCE v2、InfiniBand、iWARP） | 最低延迟，绕过内核与协议栈拷贝，见《[RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)》 |
| **TCP**（NVMe/TCP）                  | 任何以太网即可使用，部署最简单，CPU 开销较大（可借助网卡卸载）                                   |
| **Fibre Channel**（NVMe/FC）         | 企业 SAN 环境                                                           |

表中两列：「传输」「说明」。**架构**：\*\*目标端（target）\*\*导出 NVMe 命名空间（Linux 内核 `nvmet`，或
SPDK 的 `nvmf_tgt`），**发起端（host/initiator）**用 `nvme connect` 连接，远端盘显示为
`/dev/nvmeXnY`。**关键概念**：**子系统 NQN**（NVMe Qualified
Name）、**多路径（ANA）**、队列对与连接数。**对比 iSCSI**：NVMe-oF
保留了 NVMe 的多队列并行与低命令开销，延迟与 IOPS
明显更好。应用场景：**存储解耦**（计算与存储分离的云盘）、**全闪存阵列**、**GPU
直接存储访问**（GPUDirect Storage 与 RDMA 结合）。要点：网络要做无损或**拥塞控制**（RoCE 需要 PFC/ECN
与良好配置），MTU 与 CPU 亲和需调优，见《[网卡 NIC](/0442_Hardware_Network_NIC)》。

## ZNS 与 KV SSD

传统 SSD 对外是**随机可写的块设备**，内部靠 **FTL**
做映射、垃圾回收与磨损均衡，带来**写放大**与不可预测的尾延迟，见《[SSD
FTL 与磨损均衡](/0436_Hardware_Storage_FTL)》。

| 技术                               | 做法                                                | 收益                                                                                |
| -------------------------------- | ------------------------------------------------- | --------------------------------------------------------------------------------- |
| **ZNS（Zoned Namespaces）**        | 把容量分成**区（zone）**，区内必须**顺序写**（写指针），区可整体重置；主机负责数据放置 | **去掉或简化 FTL 映射**，大幅降低写放大（理想接近 1）、减少 DRAM 需求与预留空间（OP），尾延迟更稳；与 **LSM 树**、日志结构存储天然匹配 |
| **SMR HDD / ZBC/ZAC**            | HDD 上的同类概念（叠瓦磁记录）                                 | 提高容量，写必须顺序                                                                        |
| **FDP（Flexible Data Placement）** | NVMe 新特性：主机给写请求带**放置提示**，不强制顺序写                   | 兼容现有软件，同样降低写放大                                                                    |
| **KV SSD**                       | SSD 直接提供**键值接口**（NVMe KV 命令集），设备内部管理键到物理位置的映射     | 省去主机侧的存储引擎与文件系统层，减少数据移动；但设备能力受限、生态小                                               |
| **计算型存储（CSD）**                   | SSD 内集成计算单元，数据就地过滤、压缩                             | 减少传输，见《[专用加速器概览](/0441_Hardware_Accelerator)》                                     |

表中三列：「技术」「做法」「收益」。**软件配合**：Linux 内核有 zoned block
设备支持，`f2fs`、`btrfs`、`zonefs` 与 `dm-zoned` 可使用；RocksDB 的
**ZenFS** 后端把 SST 文件直接放进区；用户态用 `libzbd` 与 SPDK 的 zoned
bdev。**代价**：应用与文件系统必须**改成追加写**；通用工作负载（大量原地更新）难以受益；目前主要在云与超大规模存储中采用。

## DAX 与直通访问

**DAX（Direct Access）**让文件系统（ext4、XFS）对**字节寻址的持久内存**绕过页缓存与块层，`mmap`
后应用直接对介质 load/store。

| 方面           | 说明                                                                                                                                       |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 前提           | 设备能直接映射到物理地址空间（NVDIMM、CXL 持久内存、`/dev/dax`），见《[内存类型 持久内存与 NVDIMM](/0733_Hardware_Memory_Types)》                                           |
| 使用           | `mount -o dax`（新内核用 `dax=always` 或 `dax=inode`），文件 `mmap` 后无页缓存拷贝，缺页时直接映射设备页                                                             |
| 持久化          | 需要用户态用 `CLWB` + `SFENCE` 或 `msync`（视平台）保证落盘，**PMDK** 提供封装                                                                                |
| 大页           | 用 2 MiB 映射减少 TLB 压力                                                                                                                      |
| **其他「直通」访问** | **GPUDirect Storage**（NVMe 与 GPU 显存之间 DMA，绕过 CPU 反弹缓冲）、**P2P DMA**（PCIe 设备之间直接传输）、**SPDK/VFIO** 的用户态直通、**io\_uring 的 `O_DIRECT`** 与固定缓冲区 |

表中两列：「方面」「说明」。**与传统 I/O 对比**：传统路径是应用缓冲区 ↔ 页缓存 ↔ 块层 ↔
设备，多一次拷贝与上下文切换；直通方案去掉其中若干环节，代价是**失去页缓存的缓存与预读**（应用要自己管理缓存）。使用前确认**对齐**（`O_DIRECT`
要求缓冲区与大小按扇区对齐，见《[数据对齐与填充](/0429_Hardware_Data_Alignment)》）与**数据一致性**语义。

## 相关文章

  - 存储运维见《[存储运维 SMART
    选型与冷存储](/0735_Hardware_Storage_Operations)》；存储基础见《[存储](/0312_Hardware_Storage)》。

## Reference

  - [io\_uring - Efficient IO with io\_uring (Jens
    Axboe)](https://kernel.dk/io_uring.pdf)
  - [SPDK](https://spdk.io/)
  - [NVMe over Fabrics
    specification](https://nvmexpress.org/specifications/)
  - [Zoned Namespace Command Set -
    NVMe](https://nvmexpress.org/specifications/)
  - [Linux DAX](https://docs.kernel.org/filesystems/dax.html)
