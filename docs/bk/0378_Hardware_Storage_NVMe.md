-----

| Title     | Hardware Storage NVMe                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:46:13Z`                               |
| Updated @ | `2026-11-29T11:46:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/378) |

-----

# NVMe

**NVMe（Non-Volatile Memory Express）** 是专为闪存设计、运行在 PCIe 总线上的存储协议。早期的
SATA/AHCI 协议为机械硬盘设计，命令队列只有 1 个、深度 32，成为 SSD 的瓶颈；NVMe
重新设计了**命令提交与完成机制**，让 SSD
的并行度和低延迟得到充分发挥。接口与 M.2
外形的简介见《[存储](/0312_Hardware_Storage)》，闪存原理见《[HDD 与
SSD](/0377_Hardware_Storage_HDDSSD)》，物理链路见《[PCIe
基础](/0342_Hardware_PCIe)》。

## 为什么不用 SATA/AHCI

| 对比项   | SATA + AHCI                | NVMe                                                        |
| ----- | -------------------------- | ----------------------------------------------------------- |
| 物理链路  | SATA 6 Gb/s（约 600 MB/s 上限） | PCIe，x4 链路 Gen3 约 3.9 GB/s、Gen4 约 7.9 GB/s、Gen5 约 15.8 GB/s |
| 命令队列数 | 1 个                        | 最多 65535 个 I/O 队列                                           |
| 每队列深度 | 32                         | 最多 65536                                                    |
| 软件开销  | 较高（寄存器访问多，需多次 MMIO 读）      | 低（精简的命令集，Doorbell 机制）                                       |
| 延迟    | 约 100 μs 以上                | 约 10\~100 μs                                                |
| 多核扩展性 | 所有核心争用一个队列，需要加锁            | **每个 CPU 核心可以有自己的提交/完成队列**，无锁                               |

表中三列：「对比项」是维度，后两列是 SATA/AHCI 与 NVMe 的表现。链路带宽由 PCIe 的公式算出，见《[PCIe
基础](/0342_Hardware_PCIe)》：$4 \\times 8 \\times 0.985 \\div 8
\\approx 3.9$ GB/s（Gen3 x4）。

## 队列模型

NVMe 使用**成对的提交队列（SQ）与完成队列（CQ）**，都是主机内存里的环形缓冲区：

``` mermaid
sequenceDiagram
    participant H as 主机（驱动）
    participant SQ as 提交队列 SQ（内存）
    participant D as NVMe 控制器（SSD）
    participant CQ as 完成队列 CQ（内存）
    H->>SQ: 1. 把命令写入 SQ 尾部
    H->>D: 2. 写 SQ 尾部 Doorbell 寄存器，通知有新命令
    D->>SQ: 3. 通过 DMA 读取命令
    D->>D: 4. 执行读写
    D->>CQ: 5. 通过 DMA 写入完成条目
    D->>H: 6. 发出 MSI-X 中断
    H->>CQ: 7. 处理完成条目
    H->>D: 8. 写 CQ 头部 Doorbell，释放条目
```

图中：

  - **步骤 1\~2**：驱动把命令放进内存中的提交队列，再用一次寄存器写（Doorbell）告知控制器，一次 Doorbell
    可以通知多个命令。
  - **步骤 3\~5**：控制器自己通过 DMA 把命令取走、执行，并把结果写入完成队列，整个过程不需要 CPU 参与搬运数据。
  - **步骤 6\~8**：控制器用 **MSI-X 中断**通知主机，驱动处理完成条目后更新 CQ 头指针。
  - 每个核心有自己的一对队列，**没有锁竞争**；一个队列里可以有很多未完成的命令（队列深度），这就是 NVMe 的高并行度来源。

队列深度和性能的关系遵循 Little 定律：

$$ \\text{IOPS} \\approx \\frac{\\text{QD}}{\\text{Latency}} $$

其中：

  - $\\text{IOPS}$：每秒 I/O 次数
  - $\\text{QD}$：队列深度，即同时在途的命令数
  - $\\text{Latency}$：每个命令的平均延迟

例如延迟 80 μs、队列深度 32：$32 / 80,\\mu\\text{s} = 400{,}000$ IOPS。QD=1 时只有约
12500 IOPS。**要测出 NVMe SSD 的峰值性能，必须使用足够的队列深度和并发线程**；单线程 QD=1
的结果反映的是延迟，不是上限。

## 命名空间与命令

| 概念                 | 说明                                              |
| ------------------ | ----------------------------------------------- |
| 控制器（Controller）    | SSD 上处理 NVMe 命令的实体，对应设备节点如 `/dev/nvme0`         |
| 命名空间（Namespace，NS） | 可寻址的逻辑存储单元，对应 `/dev/nvme0n1`；一个控制器可以有多个命名空间     |
| Admin 命令           | 管理类命令：创建/删除队列、识别设备、格式化、固件更新、获取日志                |
| I/O 命令             | 数据读写：Read、Write、Flush、Dataset Management（TRIM）等 |

表中两列：「概念」是名称，「说明」是含义。Linux 中设备名 `nvme0n1p2` 表示"控制器 0 的命名空间 1 的第 2 个分区"。

## 外形与接口

| 外形 / 接口            | 说明                                            |
| ------------------ | --------------------------------------------- |
| M.2（M-Key）         | 笔记本与台式机最常见，长度如 2280（22×80 mm），NVMe 通常使用 M-Key |
| U.2 / U.3          | 2.5 英寸、支持热插拔，用于服务器                            |
| E1.S / E3.S（EDSFF） | 服务器新一代外形，高密度、利于散热                             |
| PCIe 插卡（AIC）       | 大容量或高性能 SSD 做成扩展卡                             |

表中两列：「外形 / 接口」是形态，「说明」是特点与场景。**同一条 M.2 插槽可能同时支持 SATA 和 NVMe，要看主板手册和 SSD
规格**。

## PCIe 通道与代际

NVMe SSD 的最大速度取决于**使用的 PCIe 代际和通道数**：

| 链路      | 理论单向带宽（约） | 常见实际顺序读       |
| ------- | --------- | ------------- |
| Gen3 x4 | 3.9 GB/s  | 3.0\~3.5 GB/s |
| Gen4 x4 | 7.9 GB/s  | 6.5\~7.4 GB/s |
| Gen5 x4 | 15.8 GB/s | 10\~14 GB/s   |

表中三列：「链路」是 PCIe 配置，「理论单向带宽」是协议极限，「常见实际顺序读」是成熟产品的实测量级。如果 SSD
跑不到标称速度，常见原因：

  - 插槽只连了 x2 或降速到更低的代际（用 `lspci -vv` 对比 `LnkCap` 与 `LnkSta`）。
  - 插槽的通道由 PCH 提供，被 DMI 带宽限制，见《[主板
    芯片组与总线](/0341_Hardware_Board_Chipset)》。
  - 温度过高触发降速（热节流）。
  - 受 SLC 缓存耗尽、写放大影响，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》。
  - VMD 或 RAID 模式的影响，见《[VMD](/0319_X_BIOS_VMD)》。

## 电源状态与温度

  - NVMe 支持**多级电源状态（PS0\~PSn）**，空闲时进入低功耗状态以省电，从深度休眠恢复需要时间（对延迟敏感场景可限制）。
  - 持续高速读写时 SSD 主控和闪存会明显发热，**温度达到阈值会降速**，高端 SSD 需要散热片或风道。

## 常用命令

``` bash
# 列出 NVMe 设备
sudo nvme list

# 查看 SMART / 健康信息：温度、已用寿命、写入量、错误
sudo nvme smart-log /dev/nvme0

# 查看控制器与命名空间信息
sudo nvme id-ctrl /dev/nvme0
sudo nvme id-ns /dev/nvme0n1

# 查看 PCIe 链路速率和宽度
sudo lspci -vv -s $(basename $(readlink /sys/class/nvme/nvme0/device)) | grep -E "LnkCap|LnkSta"

# 查看队列配置
ls /sys/block/nvme0n1/mq/
```

  - `smart-log` 中的 `percentage_used` 表示已消耗的寿命比例，`data_units_written`
    是累计写入量。
  - Windows 可以用设备管理器、厂商工具（如 Samsung Magician、Intel SSD Toolbox）或
    CrystalDiskInfo 查看。

## NVMe over Fabrics（NVMe-oF）

NVMe 命令集也可以通过网络传输（RDMA、TCP、光纤通道），把远端的 NVMe SSD
当作本地盘使用，常用于数据中心的存储池化与分离，延迟比传统
iSCSI 更低。

## 相关文章

  - 多块盘的组合见《[RAID](/0379_Hardware_Storage_RAID)》。
  - 总线链路见《[PCIe 基础](/0342_Hardware_PCIe)》。

## Reference

  - [NVM Express - Wikipedia](https://en.wikipedia.org/wiki/NVM_Express)
  - [NVM Express Specifications](https://nvmexpress.org/specifications/)
  - [nvme-cli - GitHub](https://github.com/linux-nvme/nvme-cli)
  - [M.2 - Wikipedia](https://en.wikipedia.org/wiki/M.2)
