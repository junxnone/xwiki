---
Title | Hardware Storage FTL
-- | --
Created @ | `2026-11-29T13:47:41Z`
Updated @| `2026-11-29T13:47:41Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/436)

---
# SSD 内部：FTL 与垃圾回收

SSD 对外表现成一块普通的"块设备"：可以随机读写任意 4 KB 的块。但**内部的 NAND 闪存有三个限制**：**不能原地覆盖、写入以页为单位而擦除以块为单位、擦写寿命有限**。SSD 里的主控用一层叫 **FTL（Flash Translation Layer，闪存转换层）** 的固件，把这些限制隐藏起来。理解 FTL，就能解释"**SSD 为什么越用越慢、为什么写入速度先快后慢、为什么要留空闲空间、TRIM 是干什么的、寿命怎么算**"。SSD 概览见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》，协议见《[NVMe](/0378_Hardware_Storage_NVMe)》，文件系统见《[文件系统与持久化](/0435_Hardware_Storage_Filesystem)》。

## NAND 闪存的物理组织

```mermaid
flowchart TB
    SSD["SSD"] --> CH["多个通道 Channel（并行总线）"]
    CH --> DIE["每通道多个 Die（裸片）"]
    DIE --> PL["每个 Die 多个 Plane（平面）"]
    PL --> BLK["每个 Plane 多个 Block（块）<br/>擦除的最小单位，几 MB"]
    BLK --> PG["每个 Block 数百个 Page（页）<br/>读 / 写的最小单位，4~16 KB"]
```

图中：

- SSD 内有**多个通道**，每个通道连接若干 **Die**；**不同通道、不同 Die、不同 Plane 可以并行操作**，这是 SSD 高带宽、高 IOPS 的来源。
- **Page（页）** 是**读写**的最小单位（4~16 KB）；**Block（块）** 由数百个页组成，是**擦除**的最小单位（几个 MB）。

| 操作 | 单位 | 耗时（量级，随 NAND 类型而异） | 限制 |
| -- | -- | -- | -- |
| **读（Read）** | 页 | 约 25~100 μs | 可以随机读 |
| **写（Program）** | 页 | 约 200 μs ~ 数 ms | **只能写入已被擦除的页**，一个块内要**顺序写**页 |
| **擦除（Erase）** | **块** | 约 2~10 ms | **整个块一起擦**；每个块擦写次数有限（数百到数十万次） |

表中四列：「操作」是类型，「单位」是粒度，「耗时」是数量级，「限制」是约束。**关键矛盾**：想修改一个页的内容，**不能原地覆盖**，必须先擦除整个块；而块里还有别的有效数据。FTL 就是为了解决这个矛盾。

## FTL 的核心功能

| 功能 | 说明 |
| -- | -- |
| **地址映射（L2P）** | 维护"**逻辑地址 → 物理页**"的映射表。**写入总是写到新位置，把旧位置标记为无效**，这样"覆盖写"在物理上变成"追加写 + 作废旧页" |
| **垃圾回收（GC）** | 回收含无效页的块：把块里**仍有效的页搬到别处**，再擦除整个块，释放出空闲空间 |
| **磨损均衡（Wear Leveling）** | 让各个块的擦写次数**均匀**，避免部分块过早损坏 |
| **坏块管理** | 记录并跳过出厂和使用中产生的坏块，用备用块替换 |
| **纠错（ECC / LDPC）** | NAND 位错误率高，要用强纠错码；老化后错误增多，需要更多的读重试 |
| **读干扰 / 数据保持管理** | 多次读同一块会影响邻近页；长期放置电荷泄漏；FTL 定期**刷新（重写）数据** |
| **缓存管理** | SLC 缓存、DRAM 缓冲、写合并 |
| **掉电保护** | 突然断电时保证映射表和数据一致；企业级盘有电容 |

表中两列：「功能」是名称，「说明」是内容。

### 写入过程：以覆盖写为例

```mermaid
sequenceDiagram
    participant H as 主机
    participant F as FTL（主控）
    participant N as NAND
    H->>F: 写 LBA 100（覆盖原有数据）
    F->>N: 在一个空闲页写入新数据（比如块 7 的页 3）
    F->>F: 更新映射表：LBA 100 → 块 7 页 3<br/>旧位置（块 2 页 5）标记为无效
    Note over F,N: 不擦除，不原地覆盖，写入很快
    F->>N: （稍后后台）垃圾回收：块 2 里仍有效的页搬走，擦除整个块 2
```

图中：

- **主机看到的是原地覆盖，内部是"写新页 + 作废旧页"**，所以单次写入很快。
- **被作废的页占着空间，要靠后台的垃圾回收释放**，这是性能和寿命问题的来源。

## 映射表的大小

页级映射需要为每个逻辑页保存一个物理地址（约 4 字节）：

$$
S_{\text{map}} \approx \frac{C}{P} \times 4\ \text{B}
$$

其中：

- $S_{\text{map}}$：映射表大小
- $C$：SSD 容量
- $P$：映射粒度（页大小，通常 4 KB）
- 4 B：每个映射项的大小

例如 1 TB 的 SSD：$10^{12} / 4096 \times 4 \approx 1$ GB。**映射表约占容量的千分之一**，需要放在 **DRAM** 里才能快速查找，所以高性能 SSD 配有 DRAM（容量约为盘容量的 1/1000）：

| 方案 | 说明 |
| -- | -- |
| **带 DRAM 缓存** | 整个映射表在 DRAM 里，随机读写性能好，成本较高 |
| **无 DRAM（DRAM-less）** | 只缓存部分映射表在主控 SRAM 里，其余在闪存里；**随机访问可能要先读映射表再读数据，延迟高、性能不稳** |
| **HMB（Host Memory Buffer）** | NVMe 允许 SSD **借用主机内存**存放部分映射表，无 DRAM 的 SSD 靠它改善，见《[NVMe](/0378_Hardware_Storage_NVMe)》 |

表中两列：「方案」是类型，「说明」是特点。

## 垃圾回收与写放大

GC 要**搬运有效数据**，这些额外写入**不是主机请求的**，造成**写放大**：

$$
WA = \frac{\text{NAND 实际写入量}}{\text{主机写入量}}
$$

其中 $WA$ 是写放大系数（理想为 1），**实际写入包含 GC 搬运的数据**，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》。在最简单的贪心 GC 模型里，若被回收块中**有效页占比为 $u$**，则每回收一个块、释放 $(1-u)$ 的空间，需要搬运 $u$ 的数据：

$$
WA \approx \frac{1}{1 - u}
$$

其中 $u$ 是被选中回收的块里仍然有效的页所占比例（$0 \le u < 1$）。例如：

| 被回收块的有效页比例 $u$ | 写放大 $WA$ |
| -- | -- |
| 0.1 | 约 1.1 |
| 0.5 | 2 |
| 0.8 | 5 |
| 0.9 | 10 |

表中两列：「有效页比例」是 GC 选中的块里还有多少数据，「写放大」是对应的放大倍数。**盘越满，空闲块越少，GC 被迫选"有效页多"的块，写放大急剧上升**——这就是**盘用得越满越慢、越伤寿命**的原因。

### 过度预留（OP）

**过度预留（Over-Provisioning）** 指**厂商预留一部分对用户不可见的闪存**（通常 7%~28%），给 GC 留出"周转空间"，**降低 $u$、降低写放大、提升稳定性能和寿命**。企业级 SSD 的 OP 更大。用户也可以**手动留空**：不分区的容量相当于额外的 OP。

$$
OP = \frac{\text{物理容量} - \text{用户可见容量}}{\text{用户可见容量}}
$$

例如 512 GiB 闪存做成 480 GB 盘：用户可见 480 GB（$\approx 447$ GiB），OP 约 $(512 - 447)/447 \approx 14.5\%$（注意 GB 与 GiB 的换算，见《[二进制与十六进制](/0346_Hardware_Data_Binary)》）。

## TRIM：告诉 SSD 哪些数据已无用

文件系统删除文件时，只是在自己的元数据里标记"这些块空闲了"，**SSD 并不知道**，仍把它们当作有效数据，GC 时还会搬运它们。**TRIM（SATA 的命令；NVMe 里叫 Deallocate / Dataset Management）** 由操作系统通知 SSD：**这些逻辑块已无用，可以作废**：

| 没有 TRIM | 有 TRIM |
| -- | -- |
| SSD 认为被删除的数据仍有效，GC 做无谓的搬运 | SSD 把它们标记为无效，**GC 更高效，写放大降低** |
| 随时间推移性能下降 | 性能保持稳定 |

```bash
sudo fstrim -av                           # 手动 TRIM 所有挂载的文件系统
sudo systemctl enable --now fstrim.timer  # 每周自动 TRIM（推荐）
lsblk --discard                           # 查看设备是否支持 discard（DISC-GRAN / DISC-MAX 非 0）
```

使用方法与注意事项见《[文件系统与持久化](/0435_Hardware_Storage_Filesystem)》。**经过加密层（dm-crypt）、RAID、虚拟机时，需要保证 TRIM 能够穿透**，否则不起作用。

## SLC 缓存与性能"悬崖"

消费级 TLC / QLC SSD 为了获得高写入速度，会把**一部分 TLC / QLC 单元临时当作 SLC（每单元只存 1 位）使用**，写入快、可靠：

| 状态 | 表现 |
| -- | -- |
| **SLC 缓存未满**（盘较空时容量更大） | 写入速度很高（如 3~7 GB/s） |
| **SLC 缓存写满** | 数据要直接写 TLC / QLC，或边**折叠（Folding）** 缓存数据边接收新数据，**速度骤降**到几百 MB/s，QLC 可能只有 100 MB/s 左右 |
| **盘接近写满** | SLC 缓存缩小，GC 压力增大，性能更差 |

表中两列：「状态」是情形，「表现」是性能。所以**持续大量写入（如复制大文件、视频录制、AI 训练保存检查点）时，写入速度会"先快后慢"**，这是正常现象。企业级盘使用**稳态性能**标称，不依赖 SLC 缓存。

```bash
# 测试持续写入的性能曲线，观察悬崖
fio --name=seqwrite --filename=/dev/nvme0n1 --rw=write --bs=1M --size=200G \
    --direct=1 --iodepth=16 --ioengine=io_uring --write_bw_log=bw.log   # 危险：直接写裸设备会破坏数据
```

> 对裸设备的写测试会**清除盘上数据**，务必在空盘或测试盘上进行。

## 寿命与可靠性

| 因素 | 说明 |
| -- | -- |
| **P/E 周期** | 每个块能承受的擦写次数：SLC 约 10 万、TLC 约 1000~3000、QLC 约 100~1000，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》 |
| **TBW / DWPD** | 保修内可写入的总量 / 每天可写满整盘的次数；与 $WA$ 紧密相关 |
| **数据保持（Retention）** | 断电后，闪存电荷会慢慢泄漏，**磨损越多、温度越高，保持时间越短**；长期断电存放的磨损 SSD 可能丢数据 |
| **读干扰** | 反复读取同一页会扰动邻近页，FTL 会触发刷新 |
| **温度** | 高温加速磨损与泄漏；过热会降速（热节流），见《[散热与热设计](/0426_Hardware_Board_Thermal)》 |
| **掉电保护** | 企业级盘有电容，保证缓存与映射表落盘；**消费级盘可能在断电时丢失最近写入**，影响 `fsync` 的可靠性，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |

表中两列：「因素」是项目，「说明」是内容。

实际写入量与理论 TBW 的关系：

$$
\text{寿命（年）} \approx \frac{\text{TBW}}{\text{每日主机写入量} \times 365}
$$

其中 TBW 是厂商标称的总写入字节数，每日主机写入量是应用实际每天写入的数据量。**写放大已经包含在厂商给出的 TBW 里**（厂商按典型负载测定）；**小块随机写、盘很满时的 $WA$ 更大，实际寿命会短于估算**。

## 新技术：ZNS 与 FDP

传统 FTL 让主机完全不知道数据在闪存里的位置，导致 GC 搬运与写放大。新一代 NVMe 特性把一部分控制权交给主机：

| 技术 | 做法 | 好处 |
| -- | -- | -- |
| **ZNS（Zoned Namespace）** | 把逻辑空间分成**只能顺序写入的"区域（Zone）"**，主机负责在区域内追加写，并整区重置 | **几乎没有写放大**；映射表很小（区域级），不需要大 DRAM；需要软件（如 F2FS、RocksDB / ZenFS）适配 |
| **FDP（Flexible Data Placement）** | 主机给写入打上"放置提示"，把**生命周期相近**的数据写到同一组块 | 降低 GC 搬运，**兼容传统接口**，部署更容易 |
| **KV-SSD、计算存储** | 在 SSD 内部提供键值接口或可编程计算 | 减少数据搬运，仍在发展中 |

表中三列：「技术」是名称，「做法」是机制，「好处」是效果。

## 观察 SSD 的内部状态

```bash
sudo nvme smart-log /dev/nvme0
# percentage_used        : 7%            已消耗寿命百分比（可超过 100%）
# available_spare        : 100%          备用块剩余比例
# data_units_written     : 1,234,567     每单位 1000 个 512 B 扇区（约 512 KB），累计写入量
# media_errors           : 0             不可恢复的介质错误
# unsafe_shutdowns       : 12            不安全关机次数
# temperature            : 41 C

sudo smartctl -a /dev/nvme0              # 同样的信息，更完整（含厂商扩展属性）
sudo nvme id-ns /dev/nvme0n1             # 命名空间信息
```

| 字段 | 如何解读 |
| -- | -- |
| `percentage_used` | **越接近 100% 越接近设计寿命**，应计划更换；保修通常按此或 TBW |
| `available_spare` | 备用块低于阈值（`available_spare_threshold`）时会告警 |
| `data_units_written` | 乘以 512000 字节得到累计写入量，用来估算 WA 和剩余寿命 |
| `media_errors` / `num_err_log_entries` | **非零且增长**要警惕 |
| `unsafe_shutdowns` | 过高说明经常异常断电 |
| 厂商属性（如 NAND 写入量） | 部分厂商提供**主机写入量**与**NAND 写入量**两个值，相除即写放大 $WA$ |

表中两列：「字段」是项目，「如何解读」是含义。

## 使用建议

| 建议 | 原因 |
| -- | -- |
| **留出 10%~20% 空闲空间**（不要把盘用满） | 降低写放大，保持性能 |
| **启用定期 TRIM** | 让 SSD 知道哪些空间可以回收 |
| **分区对齐到 1 MiB** | 避免文件系统块跨 NAND 页 |
| **大量写入前确认盘的稳态性能** | 不要被 SLC 缓存下的峰值速度误导 |
| **数据库 / 日志类负载选企业级盘** | 稳态性能好、有掉电保护、DWPD 高 |
| **关注温度** | 加散热片、保持通风，见《[散热与热设计](/0426_Hardware_Board_Thermal)》 |
| **定期监控 SMART** | 提前发现磨损和错误，见《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》 |
| **重要数据要有备份** | SSD 故障常常是突发的，RAID 不是备份，见《[RAID](/0379_Hardware_Storage_RAID)》 |
| **不要在 SSD 上做碎片整理** | 不仅无益，还增加磨损；用 TRIM |
| **大文件 / 日志类追加写可以友好使用 ZNS / FDP** | 降低写放大（需要支持） |

表中两列：「建议」是做法，「原因」是理由。

## Reference

- [Flash memory - Wikipedia](https://en.wikipedia.org/wiki/Flash_memory)
- [Flash file system / Flash translation layer - Wikipedia](https://en.wikipedia.org/wiki/Flash_translation_layer)
- [Write amplification - Wikipedia](https://en.wikipedia.org/wiki/Write_amplification)
- [Zoned Namespaces (ZNS) - ZonedStorage.io](https://zonedstorage.io/docs/introduction/zns)
- [NVMe Flexible Data Placement - NVM Express](https://nvmexpress.org/)
- [Inside NAND Flash Memories (Micheloni et al.)](https://link.springer.com/book/10.1007/978-90-481-9431-5)

