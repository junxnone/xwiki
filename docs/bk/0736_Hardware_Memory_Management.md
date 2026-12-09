-----

| Title     | Hardware Memory Management                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:58Z`                               |
| Updated @ | `2026-12-09T10:56:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/736) |

-----

# 内存管理进阶：碎片 THP swap NUMA balancing

操作系统管理内存的几个机制，直接影响延迟与吞吐：**碎片**让大页难以分配，\*\*透明大页（THP）\*\*自动提速也可能带来抖动，**swap
与压缩内存**在内存不足时兜底，**NUMA balancing** 自动迁移页以提升局部性。本文讲这三组主题，基础见《[虚拟内存与
TLB](/0374_Hardware_Memory_VirtualMemory)》《[大页](/0375_Hardware_Memory_HugePage)》《[NUMA](/0158_Hardware_NUMA)》。

## 内存碎片与 THP 压缩

**物理内存碎片**：长期运行后，空闲页分散成许多不连续的小块。**外部碎片**使得需要**连续物理页**的分配（大页、DMA
缓冲区、高阶分配）失败，尽管总空闲量足够。

| 概念                   | 说明                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------- |
| **伙伴系统（buddy）**      | Linux 按 $2^k$ 页的块（order）管理空闲页，合并相邻空闲块；`/proc/buddyinfo` 显示各 order 的空闲块数，**高 order 块少说明碎片严重** |
| 迁移类型（migratetype）    | 把页按可移动、可回收、不可移动分组，避免不可移动页散落在各处破坏连续性；`/proc/pagetypeinfo`                                     |
| **内存规整（compaction）** | 移动可移动页，攒出连续空闲区；`/proc/sys/vm/compact_memory` 手动触发，内核也会在分配高阶页失败时触发                            |
| **透明大页（THP）**        | 内核**自动**用 2 MiB 页映射匿名内存，**减少 TLB 缺失与页表层数**；由 `khugepaged` 后台把小页合并成大页                         |

表中两列：「概念」「说明」。**THP
配置**（`/sys/kernel/mm/transparent_hugepage/`）：`enabled`（`always`、`madvise`、`never`）、`defrag`（缺大页时是否同步规整，`always`
会引起**分配停顿**，`defer`、`madvise` 更温和）。**优劣**：

| 场景                               | 建议                                                                                       |
| -------------------------------- | ---------------------------------------------------------------------------------------- |
| 大工作集、顺序或集中访问（HPC、JVM 堆、机器学习）     | 开启，TLB 收益明显                                                                              |
| 延迟敏感的数据库（Redis、MongoDB 等官方曾建议关闭） | `madvise` 或 `never`，避免规整与大页拆分/合并带来的抖动与内存膨胀（稀疏使用时 2 MiB 页浪费）                              |
| 需要确定性                            | 使用**预留的 HugeTLB**（`vm.nr_hugepages`），不会碎片化也不会被换出，见《[大页](/0375_Hardware_Memory_HugePage)》 |

表中两列：「场景」「建议」。**排查**：`/proc/meminfo` 的 `AnonHugePages`；`grep thp
/proc/vmstat`（`thp_fault_alloc`、`thp_collapse_alloc`、`thp_split_page`、`compact_stall`）；若看到大量
`compact_stall` 与分配延迟，考虑调整 `defrag` 或预留大页。**降低碎片**：重启（粗暴但有效）、合理使用
`vm.min_free_kbytes`（保留水位，利于高阶分配）、避免长生命周期的小对象与短生命周期的大块交错分配；应用层用内存池与区域分配。

## swap zswap 与 zram

当物理内存不足，内核把**不常用的匿名页**换出（swap）到磁盘，回收空间。

| 机制              | 说明                                                                                                                                                                          |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **swap 分区/文件**  | 传统方案，换出到 SSD/HDD，访问换出页时发生**主缺页**，延迟从百纳秒涨到数十到数百微秒甚至毫秒；HDD 上灾难性                                                                                                               |
| `vm.swappiness` | 回收时倾向换出匿名页还是回收页缓存（默认 60，范围 0 到 200，新内核含更大取值），降低则更倾向回收文件缓存                                                                                                                   |
| **zswap**       | **压缩缓存**：换出的页先压缩存入内存中的池，池满再写入后端 swap 设备；命中时只需解压，大幅减少磁盘 I/O                                                                                                                  |
| **zram**        | 把**内存的一部分作为压缩的块设备**，用作 swap（或临时文件系统）；无需磁盘，适合内存小的设备（手机、树莓派、桌面），常见压缩率约 2 到 3 倍（取决于数据与算法 lz4、zstd）                                                                             |
| 对比              | zswap 是**缓存层**（需要后端 swap 设备，冷页会流到磁盘）；zram 是**独立设备**（全部在内存，无后端）                                                                                                              |
| **内存压力信息（PSI）** | `/proc/pressure/memory` 显示因内存不足而停顿的时间比例，是比 `free` 更可靠的**饱和度**指标                                                                                                             |
| **OOM**         | 内存与 swap 耗尽时 OOM killer 按 `oom_score` 杀进程；容器里是 cgroup 的 `memory.max` 触发局部 OOM，见《[容器 cgroup 与硬件隔离](/0754_Hardware_Practice_Operations)》；用户态方案 `systemd-oomd`、`earlyoom` 提前干预 |

表中两列：「机制」「说明」。**建议**：延迟敏感服务通常**不允许 swap**（或把关键进程用 `mlock` 锁住、cgroup 设置
`memory.swap.max=0`），宁可 OOM 后快速重启；通用服务器保留少量 swap 用于容纳不常用页；内存紧张的设备用
zram；大数据节点监控**主缺页率**（`vmstat` 的 `si/so`、`sar -B`）。**注意**：swap 在 SSD
上会消耗寿命，见《[SMART 与 nvme-cli 健康监测](/0735_Hardware_Storage_Operations)》。

## NUMA balancing 与页迁移

**NUMA balancing（自动 NUMA 平衡）**：内核周期性地**取消映射**进程的部分页（制造 **NUMA hinting
fault**），观察实际是哪个节点的 CPU
在访问，然后**把页迁移到访问者所在节点**，或**把任务迁到数据所在节点**，从而提高本地访问比例。

| 项    | 说明                                                                                                                                     |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 开关   | `/proc/sys/kernel/numa_balancing`（默认通常开启）；`numa_balancing_scan_delay_ms`、`scan_period_*`、`scan_size_mb` 调整扫描节奏                         |
| 统计   | `/proc/vmstat` 的 `numa_hint_faults`、`numa_pages_migrated`、`pgmigrate_success`；`numastat -p <pid>` 看进程在各节点的内存分布；`perf stat` 看远端访问相关事件   |
| 开销   | hinting fault 本身有开销；迁移页消耗带宽与 CPU；负载变化快时可能**来回迁移（乒乓）**                                                                                  |
| 适用   | 工作集稳定、线程与数据关系固定的长期运行程序受益；**已经人工绑定好 NUMA 的应用应关闭**（或用 `numactl --membind` 固定），避免内核干预                                                     |
| 显式控制 | `numactl --cpunodebind=0 --membind=0`、`mbind`、`set_mempolicy`、`libnuma`；首触策略（first touch）：页在**第一次写入的线程所在节点**分配，所以**让每个线程自己初始化自己使用的数据** |
| 分层内存 | CXL 与持久内存带来的**内存分层**（热页放快速层，冷页降级到慢速层）使用类似的页迁移机制（`memory tiering`、`demotion`），见《[CXL](/0422_Hardware_Memory_CXL)》                       |

表中两列：「项」「说明」。`NPS` 模式（AMD EPYC）与 SNC（Intel Sub-NUMA Clustering）改变 NUMA
节点划分，也要纳入考虑，见《[Intel 与 AMD
微架构演进](/0727_Hardware_CPU_Evolution)》。**远端访问代价**可用实验量化，见《[观察
NUMA 远端访问代价](/0774_Hardware_Lab_System)》。

## 相关文章

  - 测量与测试见《[内存测量与错误测试](/0737_Hardware_Memory_Measure)》；容器与隔离见《[容器 cgroup
    与硬件隔离](/0754_Hardware_Practice_Operations)》。

## Reference

  - [Transparent Hugepage Support - Kernel
    docs](https://docs.kernel.org/admin-guide/mm/transhuge.html)
  - [zswap - Kernel
    docs](https://docs.kernel.org/admin-guide/mm/zswap.html)
  - [NUMA Memory Policy - Kernel
    docs](https://docs.kernel.org/admin-guide/mm/numa_memory_policy.html)
  - [Pressure Stall
    Information](https://docs.kernel.org/accounting/psi.html)
