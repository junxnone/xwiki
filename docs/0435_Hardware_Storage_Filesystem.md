---
Title | Hardware Storage Filesystem
-- | --
Created @ | `2026-11-29T13:47:38Z`
Updated @| `2026-11-29T13:47:38Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/435)

---
# 文件系统与持久化

磁盘和 SSD 只认识**块**（扇区 / 页），而程序要面对的是**文件和目录**。**文件系统**负责把"文件名 + 偏移"映射到"磁盘块号"，管理空闲空间，**并在断电、崩溃时尽量保证数据的一致与可恢复**。文件系统的选择与配置，直接影响**性能、可靠性和 SSD 寿命**。I/O 路径见《[I/O 栈](/0419_Hardware_Storage_IOStack)》，设备见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》《[NVMe](/0378_Hardware_Storage_NVMe)》，SSD 内部见《[SSD 内部：FTL 与垃圾回收](/0436_Hardware_Storage_FTL)》。

## 文件系统做什么

| 职责 | 说明 |
| -- | -- |
| **命名空间** | 目录树、文件名、权限、时间戳 |
| **映射** | 把文件的**逻辑偏移**映射到磁盘上的**物理块** |
| **空间管理** | 记录哪些块已用、哪些空闲；分配与回收；减少碎片 |
| **元数据管理** | 保存文件大小、所有者、权限、链接数等（**inode**） |
| **缓存** | 与页缓存配合，缓存数据与元数据，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |
| **一致性与恢复** | 崩溃后能恢复到一致状态：**日志、写时复制**等机制 |
| **高级功能** | 快照、压缩、校验和、去重、加密、配额（视文件系统而定） |

表中两列：「职责」是功能，「说明」是内容。

## 基本结构（以 Unix 类文件系统为例）

```mermaid
flowchart TB
    SB["超级块 Superblock<br/>文件系统总体信息：块大小、块数、状态"] --> BG["块组 / 分配组"]
    BG --> IT["inode 表<br/>每个文件一个 inode：权限、大小、时间、数据块指针"]
    BG --> BM["位图<br/>标记 inode 与数据块的空闲 / 占用"]
    BG --> DB["数据块区域<br/>文件内容；目录也是特殊的文件，内容是 名字 → inode 号"]
    IT -->|"指针 / extent"| DB
    JR["日志 Journal<br/>记录将要进行的元数据修改"] -.保护.-> IT
    JR -.保护.-> BM
```

图中：

- **超级块**保存整个文件系统的参数；**块组 / 分配组**把磁盘分成若干区域，**提高局部性与并行**。
- **inode** 保存文件的元数据和指向数据块的信息；**文件名并不在 inode 里**，而是在**目录**里（目录是"名字 → inode 号"的映射）。
- 现代文件系统用 **extent（连续块范围）** 代替逐块指针，表示一个大文件只需少量条目，**减少元数据、利于顺序读写**。
- **日志**用于崩溃恢复，见下节。

## 崩溃一致性：日志与写时复制

创建或修改文件要更新**多处元数据**（inode、位图、目录项、数据块）。**如果写到一半断电，元数据可能互相矛盾**。两大类解决方案：

### 日志（Journaling）

先把"要做什么"写进**日志区**，确认写好后再真正修改文件系统，崩溃后**重放或丢弃日志**，保证元数据一致：

| 日志模式（ext4 为例） | 记录内容 | 特点 |
| -- | -- | -- |
| `data=journal` | 数据和元数据都写日志 | **最安全，最慢**（数据写两次） |
| `data=ordered`（**默认**） | 只写元数据日志，**保证数据先于元数据落盘** | 一致性好，性能适中 |
| `data=writeback` | 只写元数据日志，不保证数据与元数据的顺序 | 最快，崩溃后可能看到旧数据或垃圾内容 |

表中三列：「日志模式」是选项，「记录内容」是范围，「特点」是权衡。**日志保证的是文件系统结构一致，并不保证应用数据不丢**，要保证数据落盘仍需要 `fsync`。

### 写时复制（Copy-on-Write，COW）

**从不原地覆盖**：修改数据时写到新位置，最后**原子地切换指针**。崩溃时要么看到旧版本、要么看到新版本，天然一致，也便于实现**快照**：

| 特点 | 说明 |
| -- | -- |
| 优点 | 一致性强、快照廉价、可以做数据校验和 |
| 缺点 | **碎片化**（随机写会让逻辑连续的数据在物理上分散）；**写放大**；对数据库类随机写负载要调优 |
| 代表 | Btrfs、ZFS、APFS、ReFS |

表中两列：「特点」是项目，「说明」是内容。

## 持久化：`fsync` 的语义

| 操作 | 保证 |
| -- | -- |
| `write()` | 数据进入**页缓存**，**不保证落盘** |
| `fsync(fd)` | **文件的数据与必要的元数据**写入稳定存储后才返回 |
| `fdatasync(fd)` | 只保证数据与访问数据必需的元数据，比 `fsync` 稍快 |
| `fsync(目录 fd)` | 保证**目录项**（新建 / 重命名 / 删除）持久化 |
| `rename(旧, 新)` | **原子替换**同一文件系统内的文件（POSIX 保证），常用于"写临时文件再重命名"实现原子更新 |
| `O_SYNC` / `O_DSYNC` | 每次写都等落盘 |

表中两列：「操作」是调用，「保证」是语义。

### 原子更新文件的标准做法

```c
// 安全地替换文件内容：崩溃后要么是旧文件，要么是完整的新文件
int fd = open("file.tmp", O_WRONLY | O_CREAT | O_TRUNC, 0644);
write(fd, data, len);
fsync(fd);                                   // 1. 先让数据落盘
close(fd);
rename("file.tmp", "file");                  // 2. 原子替换
int dfd = open(".", O_RDONLY | O_DIRECTORY);
fsync(dfd);                                  // 3. 再让"重命名"这个目录修改落盘
close(dfd);
```

**漏掉 `fsync` 或目录 `fsync` 是很多软件在断电后丢数据的原因**。SSD 的易失性写缓存也要注意，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》。

## 常见文件系统对比

| 文件系统 | 平台 | 特点 | 适用 |
| -- | -- | -- | -- |
| **ext4** | Linux | 成熟稳定、日志、extent；**默认**选择，生态与工具最完善 | 通用、系统盘 |
| **XFS** | Linux | **大文件与并行 I/O 优秀**，分配组并行，可扩展到超大文件系统；**不能缩小** | 服务器、大文件、数据库、高并发 |
| **Btrfs** | Linux | COW、快照、子卷、压缩、校验和、内置 RAID | 需要快照与数据校验的桌面 / NAS |
| **ZFS** | Linux（OpenZFS）、FreeBSD | COW、**端到端校验和**、快照、内置 RAID（RAID-Z）、压缩、去重；**占用内存较多（ARC 缓存）** | 存储服务器、数据完整性要求高 |
| **F2FS** | Linux | **为闪存设计**的日志结构文件系统，减少写放大 | 手机（Android）、嵌入式 SSD / eMMC |
| **NTFS** | Windows | 日志、权限、压缩、加密；Linux 下用 `ntfs3` / `ntfs-3g` | Windows 系统盘 |
| **exFAT / FAT32** | 跨平台 | 无日志、简单；**FAT32 单文件最大 4 GB** | U 盘、SD 卡，跨系统传输 |
| **APFS** | macOS / iOS | COW、快照、加密、克隆 | Apple 设备 |
| **tmpfs** | Linux | 内存文件系统，断电即失 | `/tmp`、`/dev/shm` |
| **NFS / SMB / CephFS 等** | 网络 / 分布式 | 通过网络共享 | 共享存储，见 [Linux RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) 的"磁盘与文件系统" |

表中四列：「文件系统」是名称，「平台」是使用系统，「特点」是优缺点，「适用」是场景。

## 与硬件配合的要点

| 要点 | 说明 |
| -- | -- |
| **块大小与页大小** | 常见 4 KB 块，**与内存页和 SSD 页对齐**可以避免读-改-写放大 |
| **分区对齐** | 分区起始位置应对齐到 **1 MiB**（现代分区工具默认如此），否则文件系统块跨越 SSD 页，性能和寿命都下降，见《[SSD 内部：FTL 与垃圾回收](/0436_Hardware_Storage_FTL)》 |
| **TRIM / discard** | 告诉 SSD 哪些块已无用，便于垃圾回收；推荐**定期运行 `fstrim`**（`systemctl enable fstrim.timer`）而不是挂载选项 `discard`（实时 TRIM 可能引起延迟抖动） |
| **`noatime` / `relatime`** | 默认每次读取都会更新访问时间产生写入；`relatime` 是现代默认值，`noatime` 完全关闭，减少写 |
| **条带与 RAID 对齐** | 在 RAID 上创建文件系统时，让条带参数（stripe unit / width）与 RAID 一致，见《[RAID](/0379_Hardware_Storage_RAID)》 |
| **预留空间** | ext4 默认预留 5% 给 root，**数据盘可降到 1% 以下**；SSD 留出**一定空闲空间**提升性能 |
| **直接 I/O 与数据库** | 数据库自带缓存时常用 `O_DIRECT`，并选择 XFS / ext4，见《[I/O 栈](/0419_Hardware_Storage_IOStack)》 |
| **大文件与小文件** | XFS 擅长大文件，**海量小文件**则看 inode 数量、目录索引（ext4 的 `dir_index`、XFS 的 B+ 树） |

表中两列：「要点」是项目，「说明」是内容。

```bash
df -hT                                   # 各挂载点的文件系统类型与使用率
lsblk -f                                 # 块设备、文件系统、UUID、挂载点
mount | grep -E "ext4|xfs|btrfs"         # 挂载选项
sudo tune2fs -l /dev/nvme0n1p2           # ext4 参数（块大小、日志、特性）
xfs_info /mnt/data                       # XFS 参数（块大小、分配组数）
sudo fstrim -av                          # 对所有支持的文件系统执行 TRIM
sudo systemctl enable --now fstrim.timer # 每周自动 TRIM
filefrag -v bigfile                      # 查看文件的 extent 分布（碎片情况）
```

## 性能与调优

| 现象 | 可能原因 | 做法 |
| -- | -- | -- |
| 大量小文件创建 / 删除慢 | 元数据操作多、日志同步 | 选择 XFS / ext4 并检查日志；减少 `fsync`；分目录；考虑 `tmpfs` 临时目录 |
| 写入速度先快后慢 | SSD 的 SLC 缓存耗尽、垃圾回收 | 见《[SSD 内部：FTL 与垃圾回收](/0436_Hardware_Storage_FTL)》；留空闲空间；TRIM |
| 随机写在 COW 文件系统上很慢 | 碎片 + 写放大 | 数据库目录关闭 COW（Btrfs 的 `nodatacow` / `chattr +C`），或选 XFS / ext4 |
| `fsync` 延迟高 | 设备写延迟、日志模式 | 批量提交；企业级盘；`data=ordered`；检查电池 / 掉电保护缓存 |
| 磁盘剩余空间不足时变慢 | 文件系统碎片、SSD GC | 保持 10%~20% 空闲 |
| 目录里文件极多时 `ls` 很慢 | 目录索引与元数据读取 | 分层目录，避免单目录百万级文件 |
| 文件系统损坏 | 断电、硬件故障 | `fsck`（ext4）、`xfs_repair`、`btrfs check`；**先备份，必要时用只读挂载**；使用校验和型文件系统更早发现静默损坏 |

表中三列：「现象」是症状，「可能原因」是根源，「做法」是处理。

## 如何选择

| 需求 | 推荐 |
| -- | -- |
| 通用 Linux 桌面 / 服务器 | **ext4**（稳妥），或 **XFS** |
| 大文件、高并发、数据库 | **XFS**（或 ext4 + 合理配置） |
| 快照、压缩、数据校验 | **Btrfs** 或 **ZFS** |
| 闪存 / 嵌入式 / 手机 | **F2FS**（或 ext4） |
| 跨系统移动存储 | **exFAT** |
| 极致数据完整性、大容量存储池 | **ZFS** + ECC 内存，见《[ECC 与 RAS](/0414_Hardware_Memory_ECC)》 |
| 极低延迟、持久内存 | **DAX**（ext4 / XFS 的 `-o dax`），见《[CXL 与内存扩展](/0422_Hardware_Memory_CXL)》 |

表中两列：「需求」是场景，「推荐」是选择。

## Reference

- [File system - Wikipedia](https://en.wikipedia.org/wiki/File_system)
- [ext4 - Linux Kernel Documentation](https://docs.kernel.org/filesystems/ext4/index.html)
- [XFS - Linux Kernel Documentation](https://docs.kernel.org/filesystems/xfs/index.html)
- [Btrfs Wiki](https://btrfs.readthedocs.io/)
- [OpenZFS Documentation](https://openzfs.github.io/openzfs-docs/)
- [All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications (OSDI 2014)](https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai)

