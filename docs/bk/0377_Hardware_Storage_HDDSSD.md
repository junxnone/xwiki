-----

| Title     | Hardware Storage HDDSSD                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:46:00Z`                               |
| Updated @ | `2026-11-29T11:46:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/377) |

-----

# HDD 与 SSD

**HDD（Hard Disk Drive，机械硬盘）** 用旋转的磁盘和移动的磁头存数据，**SSD（Solid State
Drive，固态硬盘）** 用闪存芯片存数据。两者在速度、延迟、耐久性和价格上有数量级的差异，理解它们的工作原理，才能判断一个
I/O 问题的瓶颈在哪里。存储的整体分类、接口和 M.2 见《[存储](/0312_Hardware_Storage)》，NVMe
协议见《[NVMe](/0378_Hardware_Storage_NVMe)》。

## 存储性能的三个指标

| 指标             | 含义               | 单位        | 适用于             |
| -------------- | ---------------- | --------- | --------------- |
| 吞吐（Throughput） | 单位时间传输的数据量       | MB/s、GB/s | 大文件顺序读写         |
| IOPS           | 每秒完成的 I/O 操作次数   | 次/秒       | 小块随机读写（数据库、虚拟机） |
| 延迟（Latency）    | 一次 I/O 从提交到完成的时间 | μs、ms     | 响应速度、交互式应用      |

表中三列：「指标」是名称，「含义」是定义，「适用于」是它主要刻画的场景。三者关系：

$$ \\text{Throughput} = \\text{IOPS} \\times \\text{I/O 大小} $$

其中：

  - $\\text{Throughput}$：吞吐，字节/秒
  - $\\text{IOPS}$：每秒 I/O 次数
  - $\\text{I/O 大小}$：每次读写的数据量，如 4 KB 随机读、1 MB 顺序读

例如 SSD 做 4 KB 随机读达到 100 万 IOPS，吞吐为 $10^6 \\times 4\\text{ KB} \\approx
4$ GB/s；HDD 的 4 KB 随机读只有约 100\~200 IOPS，吞吐仅 $150 \\times 4\\text{ KB}
\\approx 0.6$ MB/s，相差几千倍。

## HDD：机械结构

``` mermaid
flowchart LR
    CMD[读写请求] --> SEEK["寻道 Seek<br/>磁头臂移动到目标磁道<br/>约 3~10 ms"]
    SEEK --> ROT["旋转等待 Rotational Latency<br/>等待目标扇区转到磁头下<br/>平均半圈"]
    ROT --> XFER["数据传输<br/>磁头读写盘面数据"]
```

图中：

  - **寻道**：磁头臂机械移动到目标磁道，是最慢的一步，典型 3\~10 ms。
  - **旋转等待**：盘片不停旋转，要等目标扇区转到磁头下方；平均要等**半圈**。
  - **传输**：磁头读写数据，顺序读写时速度较高。
  - 这三步是**机械运动**，所以 HDD 的随机访问延迟是毫秒级。

平均旋转延迟由转速决定：

$$ t\_{\\text{rot}} = \\frac{1}{2} \\times \\frac{60}{\\text{RPM}}\\
\\text{s} $$

其中：

  - $t\_{\\text{rot}}$：平均旋转延迟
  - $\\text{RPM}$：转速，每分钟转数
  - $\\frac{60}{\\text{RPM}}$：转一圈所需秒数，乘以 $\\frac{1}{2}$ 得到平均半圈

例如 7200 RPM：$0.5 \\times 60 / 7200 \\approx 4.17$ ms；5400 RPM 约 5.56
ms；15000 RPM 约 2 ms。

| HDD 特性 | 表现                           |
| ------ | ---------------------------- |
| 顺序读写   | 约 100\~250 MB/s（外圈更快）        |
| 随机读写   | 约 100~~200 IOPS，延迟约 5~~15 ms |
| 容量     | 大，单盘可达 20 TB 以上              |
| 单位容量价格 | **低**                        |
| 抗震与功耗  | 怕震动，运行时有机械噪声，功耗高于 SSD 空闲     |

表中两列：「HDD 特性」是项目，「表现」是典型值。**HDD 最大的价值是单位容量便宜**，适合冷数据、备份、监控录像。

## SSD：闪存结构

SSD 内部由**NAND 闪存芯片**和\*\*主控芯片（Controller）\*\*组成，没有机械运动：

``` mermaid
flowchart TB
    HOST[主机<br/>NVMe / SATA] --> CTRL[SSD 主控<br/>FTL · 磨损均衡 · 垃圾回收 · ECC]
    CTRL --> DRAM[DRAM 缓存<br/>存放映射表]
    CTRL --> NAND0[NAND 通道 0]
    CTRL --> NAND1[NAND 通道 1]
    CTRL --> NANDN[NAND 通道 N]
```

图中：

  - **主控**负责协议解析、地址映射（FTL）、磨损均衡、垃圾回收、纠错（ECC）等管理工作。
  - **DRAM 缓存**存放"逻辑地址 → 物理位置"的映射表；无 DRAM 的
    SSD（DRAM-less）使用主机内存或在闪存里放映射表，随机性能和寿命较差。
  - **多个 NAND 通道**并行读写，所以 SSD 的内部并行度很高，这也是它能达到高 IOPS 和高带宽的原因。

### NAND 闪存的三个特点

| 特点                                           | 说明                      | 影响                             |
| -------------------------------------------- | ----------------------- | ------------------------------ |
| 读写单位是**页**（4\~16 KB），擦除单位是**块**（数 MB，包含上百个页） | 不能原地覆盖写，必须先擦除整个块        | 需要 FTL 把"覆盖写"转成"写新位置 + 旧页标记无效" |
| 擦写次数有限                                       | 每个存储单元只能擦写有限次（几百到几十万次）  | 需要磨损均衡；决定 SSD 寿命               |
| 写入后需要垃圾回收                                    | 块里有效页和无效页混合，要定期搬走有效页再擦除 | 引入写放大，影响持续写入性能                 |

表中三列：「特点」是物理限制，「说明」是内容，「影响」是对 SSD 设计与性能的后果。

### NAND 类型

| 类型  | 每个单元存储的比特数 | 速度 | 寿命（擦写次数，量级）    | 成本     |
| --- | ---------- | -- | -------------- | ------ |
| SLC | 1          | 最快 | 约 10 万次        | 最高     |
| MLC | 2          | 较快 | 约 1 万次         | 较高     |
| TLC | 3          | 中等 | 约 1000\~3000 次 | **主流** |
| QLC | 4          | 较慢 | 约 100\~1000 次  | 低，容量大  |

表中各列：「类型」是名称，「比特数」是每个单元存几位，「速度」「寿命」「成本」是相对表现，数值为数量级，随工艺和厂商变化。多值存储用**电压的不同档位**区分状态，档位越多越容易出错、越慢、寿命越短。消费级
SSD 常用 **SLC 缓存**（把一部分 TLC/QLC 当 SLC 用）来获得短时的高写入速度，缓存写满后速度会明显下降。

## 写放大与寿命

SSD 实际写入闪存的数据量常多于主机写入量：

$$ WA = \\frac{\\text{闪存实际写入量}}{\\text{主机写入量}} $$

其中：

  - $WA$：写放大系数（Write Amplification），理想值为 1
  - 闪存实际写入量：包括垃圾回收搬移数据在内的全部写入
  - 主机写入量：操作系统发给 SSD 的写入量

寿命通常用两个指标标注：

| 指标                         | 含义             |
| -------------------------- | -------------- |
| TBW（Terabytes Written）     | 保修期内可写入的总数据量   |
| DWPD（Drive Writes Per Day） | 保修期内每天可写满整盘多少次 |

表中两列：「指标」是名称，「含义」是定义。常见关系：$\\text{TBW} \\approx \\text{DWPD} \\times
\\text{容量} \\times 365 \\times \\text{保修年数}$。**留出空闲空间（过度预留）和启用 TRIM**
可以降低写放大，TRIM 让操作系统告知 SSD 哪些块已删除，便于提前回收。

## HDD 与 SSD 对比

| 对比项           | HDD           | SATA SSD         | NVMe SSD                      |
| ------------- | ------------- | ---------------- | ----------------------------- |
| 顺序读写          | 100\~250 MB/s | 约 500 MB/s（接口上限） | 3000\~14000 MB/s（取决于 PCIe 代际） |
| 4 KB 随机读 IOPS | 100\~200      | 约 5 万\~10 万      | 数十万到上百万                       |
| 访问延迟          | 毫秒级           | 约 100 μs         | 约 10\~100 μs                  |
| 价格（每 TB）      | **最低**        | 中                | 较高                            |
| 抗震、噪声、功耗      | 差             | 好                | 好，高负载时发热明显                    |
| 典型用途          | 冷数据、备份、大容量归档  | 通用               | 系统盘、数据库、AI 数据加载               |

表中四列：「对比项」是维度，后三列是三类设备的典型表现。数字是数量级，具体产品差异较大。

## 如何查看与测试

``` bash
# 判断是 HDD 还是 SSD（ROTA=1 为旋转介质）
lsblk -d -o NAME,ROTA,SIZE,MODEL

# 查看 SMART 健康信息（寿命、写入量、坏块）
sudo smartctl -a /dev/sda
sudo nvme smart-log /dev/nvme0

# 用 fio 测随机读 IOPS
fio --name=randread --filename=/dev/nvme0n1 --rw=randread --bs=4k \
    --iodepth=32 --numjobs=4 --direct=1 --runtime=30 --time_based --group_reporting
```

  - 关键参数：`--bs` 是 I/O 大小，`--iodepth` 是队列深度（并发度），`--direct=1` 绕过页缓存。**SSD
    需要足够的队列深度才能跑出高
    IOPS**，这与内存的内存级并行度原理一致，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - 对生产磁盘不要用 `fio` 写入测试。

## 相关文章

  - 存储接口、M.2、NVMe 基础见《[存储](/0312_Hardware_Storage)》。
  - 多块盘的组合见《[RAID](/0379_Hardware_Storage_RAID)》。

## Reference

  - [Hard disk drive -
    Wikipedia](https://en.wikipedia.org/wiki/Hard_disk_drive)
  - [Solid-state drive -
    Wikipedia](https://en.wikipedia.org/wiki/Solid-state_drive)
  - [Flash memory -
    Wikipedia](https://en.wikipedia.org/wiki/Flash_memory)
  - [Write amplification -
    Wikipedia](https://en.wikipedia.org/wiki/Write_amplification)
  - [fio - Flexible I/O Tester](https://fio.readthedocs.io/)
