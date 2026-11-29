-----

| Title     | Hardware Storage RAID                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:46:17Z`                               |
| Updated @ | `2026-11-29T11:46:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/379) |

-----

# RAID

**RAID（Redundant Array of Independent Disks，独立磁盘冗余阵列）**
把多块磁盘组合成一个逻辑盘，目的是**提高性能、增加容量或提供容错**——取决于使用的
RAID 级别。它解决的是**单盘故障时服务不中断**，而不是数据备份。硬盘与 SSD 的特性见《[HDD 与
SSD](/0377_Hardware_Storage_HDDSSD)》，NVMe
见《[NVMe](/0378_Hardware_Storage_NVMe)》。

## 三个基本技术

| 技术            | 做法                  | 作用           |
| ------------- | ------------------- | ------------ |
| 条带化（Striping） | 把数据切成块（条带），轮流写到不同的盘 | 提高带宽和 IOPS   |
| 镜像（Mirroring） | 同样的数据同时写到两块（或多块）盘   | 提供冗余，读性能可提升  |
| 校验（Parity）    | 额外存一份由数据计算出的校验信息    | 以较少的空间代价提供冗余 |

表中三列：「技术」是名称，「做法」是原理，「作用」是目的。所有 RAID 级别都是这三种技术的组合。

## 校验是怎么恢复数据的

RAID 5 使用\*\*异或（XOR）\*\*计算校验块：

$$ P = D\_1 \\oplus D\_2 \\oplus \\cdots \\oplus D\_n $$

其中：

  - $P$：校验块（Parity）
  - $D\_1, \\dots, D\_n$：同一条带上各数据盘的数据块
  - $\\oplus$：按位异或，满足 $a \\oplus a = 0$、$a \\oplus 0 = a$

任意丢失一块数据（例如 $D\_2$ 损坏），只要把剩余的数据和校验异或，就能还原：

$$ D\_2 = P \\oplus D\_1 \\oplus D\_3 \\oplus \\cdots \\oplus D\_n $$

**例子**：三块数据盘同一位置的值分别为 `1010`、`0110`、`1100`，校验 $P = 1010 \\oplus 0110
\\oplus 1100 = 0000$。如果第二块盘损坏，用 $P \\oplus D\_1 \\oplus D\_3 = 0000
\\oplus 1010 \\oplus 1100 = 0110$ 即可还原。

## 常见 RAID 级别

下图以 4 块盘为例表示 RAID 0、1、5、10 的数据分布（同一字母表示同一个条带上的块，$P$ 是校验）。

``` mermaid
flowchart TB
    subgraph R0["RAID 0 条带"]
        direction LR
        a0["盘1: A1 B1"] --- a1["盘2: A2 B2"]
    end
    subgraph R1["RAID 1 镜像"]
        direction LR
        b0["盘1: A B"] --- b1["盘2: A B"]
    end
    subgraph R5["RAID 5 条带 + 分布式校验"]
        direction LR
        c0["盘1: A1 B1 Pc"] --- c1["盘2: A2 Pb C1"] --- c2["盘3: Pa B2 C2"]
    end
    subgraph R10["RAID 10 先镜像再条带"]
        direction LR
        d0["镜像组1: A1 B1"] --- d1["镜像组2: A2 B2"]
    end
```

图中：

  - **RAID 0**：数据条带化分布在两块盘上，没有冗余，任何一块盘损坏全部数据丢失。
  - **RAID 1**：两块盘存相同数据，坏一块不影响。
  - **RAID 5**：数据和校验块（P）轮流分布在所有盘上，每个条带的校验位置不同，坏一块可以用其余盘重算。
  - **RAID 10**：先做镜像对（RAID 1），再把多个镜像对条带化（RAID 0），兼顾性能与冗余。

| 级别      | 最少盘数 | 可用容量                       | 可容忍故障盘数                            | 特点                     |
| ------- | ---- | -------------------------- | ---------------------------------- | ---------------------- |
| RAID 0  | 2    | $N$ 块盘的全部容量                | 0                                  | 最快，**无冗余**，用于临时数据、缓存   |
| RAID 1  | 2    | $\\dfrac{N}{2}$，常见是 1 块盘容量 | $N-1$（只要还剩一块）                      | 读性能好，空间利用率 50%         |
| RAID 5  | 3    | $N-1$ 块盘                   | 1                                  | 空间利用率高，**写入较慢（读-改-写）** |
| RAID 6  | 4    | $N-2$ 块盘                   | 2                                  | 双校验，适合大容量盘，写入更慢        |
| RAID 10 | 4    | $\\dfrac{N}{2}$            | 每个镜像组内 1 块（最多 $N/2$ 块，但同组两块都坏则丢数据） | 性能与可靠性均好，成本高，常用于数据库    |

表中各列：「级别」是名称，「最少盘数」是要求，「可用容量」是用户能用的空间（$N$
是盘数，容量相同），「可容忍故障盘数」是不丢数据能坏几块，「特点」是取舍。

可用容量与空间利用率的计算：

$$ \\text{利用率} = \\frac{\\text{可用容量}}{N \\times C} $$

其中：

  - $N$：磁盘数量
  - $C$：单盘容量
  - 可用容量见上表，例如 RAID 5 为 $(N-1)C$，利用率 $\\dfrac{N-1}{N}$（4 块盘为 75%）；RAID 6
    为 $\\dfrac{N-2}{N}$（6 块盘约 67%）

## RAID 5 的写惩罚

小块随机写入 RAID 5 需要"读-改-写"：

1.  读取旧数据块；
2.  读取旧校验块；
3.  计算新校验 $P\_{\\text{new}} = P\_{\\text{old}} \\oplus D\_{\\text{old}}
    \\oplus D\_{\\text{new}}$；
4.  写入新数据块和新校验块。

即**一次逻辑写需要 2 次读 + 2 次写（共 4 次 I/O）**，称为写惩罚（write penalty）4。RAID 6 是
6，RAID 10 是 2，RAID 0 是 1。因此**写密集的随机负载不适合 RAID 5/6**，适合 RAID 10。

## 重建与风险

  - **降级（Degraded）**：一块盘坏了，阵列继续工作，但性能下降，且此时已**没有冗余**（RAID 5）。
  - **重建（Rebuild）**：换上新盘后，用其余盘的数据重新计算并写入新盘，大容量盘重建需要数小时到数天，期间性能下降。
  - **重建期间再坏一块**（RAID 5）或**读到不可恢复的坏扇区**会导致整个阵列的数据丢失，这是大容量 HDD 更倾向使用 RAID
    6 / RAID 10 的原因。
  - **写洞（Write Hole）**：写入过程中断电，数据和校验不一致，需要日志、电池缓存（BBU）、或具备此保护的文件系统/RAID
    实现。

## RAID 的实现方式

| 方式                     | 说明                                            | 特点                                               |
| ---------------------- | --------------------------------------------- | ------------------------------------------------ |
| 硬件 RAID                | 独立的 RAID 卡，带处理器和缓存（常有电池/电容保护）                 | 性能稳定，不占用 CPU；卡本身是单点，更换要用同品牌                      |
| 软件 RAID                | 操作系统实现，如 Linux `mdadm`、Windows 存储空间、ZFS、Btrfs | 灵活、便宜、可移植，占用少量 CPU                               |
| 主板 / 固件 RAID（"伪 RAID"） | 芯片组提供的 RAID，如 Intel RST，通过 BIOS 配置，驱动在操作系统里实现 | 方便启动盘 RAID，兼容性依赖驱动                               |
| Intel VMD NVMe RAID    | CPU 级的 NVMe RAID，支持热插拔和状态指示                   | 需要在 BIOS 启用 VMD 并安装驱动，见《[VMD](/0319_X_BIOS_VMD)》 |

表中三列：「方式」是类型，「说明」是原理，「特点」是取舍。在 NVMe 时代，**单个 SSD 的速度已经很高，硬件 RAID
卡反而可能成为瓶颈**，很多场景改用软件 RAID 或在应用层做冗余。

## Linux mdadm 示例

``` bash
# 创建一个 RAID 1（两块盘）
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/sdb /dev/sdc

# 创建 RAID 5（三块盘 + 一块热备）
sudo mdadm --create /dev/md1 --level=5 --raid-devices=3 --spare-devices=1 \
     /dev/sdb /dev/sdc /dev/sdd /dev/sde

cat /proc/mdstat                      # 查看阵列状态与重建进度
sudo mdadm --detail /dev/md0          # 详细信息
sudo mdadm --manage /dev/md0 --fail /dev/sdb --remove /dev/sdb   # 标记故障并移除
sudo mdadm --manage /dev/md0 --add /dev/sdf                      # 添加新盘开始重建
```

  - 创建 RAID 会清除盘上的数据，操作前确认设备名。
  - 创建后还要建文件系统并挂载，并保存配置（`mdadm --detail --scan` 写入
    `/etc/mdadm/mdadm.conf`）。

## RAID 不是备份

| 能防护                   | 不能防护                     |
| --------------------- | ------------------------ |
| 单块（或多块，取决于级别）磁盘故障     | 误删除文件、勒索软件加密、软件 bug 写坏数据 |
| 提升可用性（盘坏了业务不中断）       | 机房火灾、被盗、误操作格式化整个阵列       |
| 提高吞吐或 IOPS（RAID 0/10） | 控制器故障导致的数据不可读（硬件 RAID）   |

表中两列：RAID 能防护和不能防护的风险。**重要数据必须有独立的备份**（异地、离线、版本化）。

## 如何选择

| 需求           | 建议                   |
| ------------ | -------------------- |
| 临时数据、追求速度    | RAID 0（接受数据丢失）       |
| 系统盘、小规模高可靠   | RAID 1               |
| 数据库、虚拟机，随机写多 | RAID 10              |
| 大容量归档、读多写少   | RAID 6（盘大时优于 RAID 5） |
| 超大规模存储       | 分布式存储 / 纠删码（如 Ceph）  |

表中两列：「需求」是场景，「建议」是常见选择。

## 相关文章

  - 固态盘与机械盘见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》。
  - 总览见《[存储](/0312_Hardware_Storage)》。

## Reference

  - [RAID - Wikipedia](https://en.wikipedia.org/wiki/RAID)
  - [Standard RAID levels -
    Wikipedia](https://en.wikipedia.org/wiki/Standard_RAID_levels)
  - [RAID - Linux Kernel Wiki](https://raid.wiki.kernel.org/)
  - [mdadm(8) - man
    page](https://man7.org/linux/man-pages/man8/mdadm.8.html)
