-----

| Title     | Hardware Memory HugePage                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:54Z`                               |
| Updated @ | `2026-11-29T11:45:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/375) |

-----

# 大页

**大页（Huge Page）** 是比默认 4 KB 更大的内存页。**同样大小的内存，用大页只需要更少的页表项和 TLB
表项**，因此能显著降低 TLB
缺失和页表遍历的开销，对访问大块内存的程序（数据库、虚拟机、DPDK、深度学习、科学计算）常有明显收益。TLB
与页表的基础见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》。

## 页大小

| 架构     | 常见页大小                                              |
| ------ | -------------------------------------------------- |
| x86-64 | 4 KB（默认）、2 MB、1 GB                                 |
| Arm64  | 4 KB、16 KB、64 KB（基础页，视内核配置）；2 MB、512 MB、1 GB 等（大页） |

表中两列：「架构」是处理器，「常见页大小」是硬件支持的页大小。本文以 x86-64 为例。

## 为什么大页能提升性能

**1. 提高 TLB 覆盖范围。**

$$ \\text{TLB Reach} = N\_{\\text{entries}} \\times \\text{PageSize} $$

其中：

  - $N\_{\\text{entries}}$：TLB 表项数
  - $\\text{PageSize}$：页大小

假设有 1536 项的 L2 TLB（不同页大小可能有各自的表项数，这里简化）：

| 页大小  | TLB 覆盖范围                                     |
| ---- | -------------------------------------------- |
| 4 KB | $1536 \\times 4\\text{ KB} = 6\\text{ MB}$   |
| 2 MB | $1536 \\times 2\\text{ MB} = 3\\text{ GB}$   |
| 1 GB | $1536 \\times 1\\text{ GB} = 1.5\\text{ TB}$ |

表中两列：「页大小」是使用的页，「TLB 覆盖范围」是在这个页大小下 TLB 能映射的内存总量。**页放大 512 倍，覆盖范围放大 512
倍**。

**2. 缩短页表遍历。**

``` mermaid
flowchart LR
    subgraph P4K["4 KB 页"]
        A1[PML4] --> A2[PDPT] --> A3[PD] --> A4[PT] --> A5[4 KB 页]
    end
    subgraph P2M["2 MB 页"]
        B1[PML4] --> B2[PDPT] --> B3[PD] --> B5[2 MB 页]
    end
    subgraph P1G["1 GB 页"]
        C1[PML4] --> C2[PDPT] --> C5[1 GB 页]
    end
```

图中：

  - 4 KB 页要遍历 4 级页表；**2 MB 页在 PD 这一级就直接指向页，少 1 级；1 GB 页在 PDPT 一级就结束，少 2
    级**。
  - 每少一级，就少一次页表访存，缺失时的代价更小。

**3. 页表本身更小。**

| 页大小  | 映射 1 GB 内存所需页表项数 | 页表占用（每项 8 字节） |
| ---- | ---------------- | ------------- |
| 4 KB | 262144           | 约 2 MB        |
| 2 MB | 512              | 约 4 KB        |

表中三列：「页大小」「页表项数」「页表占用」，页表缩小后更容易整体放进缓存，减少页表遍历时的缓存缺失。

## 代价与风险

| 问题         | 说明                                             |
| ---------- | ---------------------------------------------- |
| 内存碎片       | 需要**连续的**物理内存才能分配大页，运行时间长的系统里可能找不到连续的 2 MB     |
| 内存浪费（内部碎片） | 程序只用了一点内存也被分配整个大页                              |
| 分配/整理延迟    | 为了拼出连续的 2 MB，内核可能进行**内存规整（compaction）**，造成延迟尖峰 |
| 大页不能被换出    | 显式大页常驻内存，不参与 swap                              |
| NUMA 位置粗糙  | 一个 2 MB 页只能在一个节点上，粒度比 4 KB 粗                   |
| 写时复制成本     | `fork` 后子进程写大页，要复制整个 2 MB                      |

表中两列：「问题」是类型，「说明」是原因。所以**大页并非总是更好**：随机访问大工作集的程序受益最大；小内存、碎片严重或延迟敏感的场景可能反受其害。

## Linux 里的两种大页

| 类型                                   | 特点                     | 使用方式                                                                            |
| ------------------------------------ | ---------------------- | ------------------------------------------------------------------------------- |
| **显式大页**（HugeTLB）                    | 预先保留，程序明确申请，不会被换出，性能稳定 | `vm.nr_hugepages` 预留；`mmap(MAP_HUGETLB)`、`hugetlbfs`、`shmget(SHM_HUGETLB)`      |
| **透明大页**（THP，Transparent Huge Pages） | 内核自动合并，程序无需修改          | `/sys/kernel/mm/transparent_hugepage/enabled`，选项 `always` / `madvise` / `never` |

表中三列：「类型」是机制，「特点」是性质，「使用方式」是配置入口。

### 显式大页

``` bash
# 查看当前大页状态
grep -i huge /proc/meminfo
# 例如：
#   HugePages_Total:     512
#   HugePages_Free:      512
#   Hugepagesize:       2048 kB

# 预留 1024 个 2 MB 大页（共 2 GB），需要 root
sudo sysctl -w vm.nr_hugepages=1024

# 1 GB 大页通常需要在内核启动参数里预留
#   default_hugepagesz=1G hugepagesz=1G hugepages=4
```

``` c
// 程序里使用显式大页
void *p = mmap(NULL, 2 * 1024 * 1024,
               PROT_READ | PROT_WRITE,
               MAP_PRIVATE | MAP_ANONYMOUS | MAP_HUGETLB,
               -1, 0);
```

### 透明大页

``` bash
cat /sys/kernel/mm/transparent_hugepage/enabled
# always [madvise] never      方括号表示当前选项

echo madvise | sudo tee /sys/kernel/mm/transparent_hugepage/enabled   # 仅对 madvise 标记的区域启用
grep -i AnonHugePages /proc/meminfo                                    # 当前使用的透明大页量
```

``` c
// 对一块已分配的内存请求透明大页
madvise(ptr, length, MADV_HUGEPAGE);
```

| THP 选项    | 含义                      | 建议                               |
| --------- | ----------------------- | -------------------------------- |
| `always`  | 内核尽可能自动使用大页             | 通用场景可用，但对延迟敏感程序可能引起抖动            |
| `madvise` | 只对程序用 `madvise` 标记的区域使用 | **更稳妥，推荐作为默认**                   |
| `never`   | 关闭                      | 某些数据库（如 Redis、MongoDB）文档推荐关闭 THP |

表中三列：「THP 选项」是取值，「含义」是行为，「建议」是常见实践。**具体的最佳设置取决于负载，应以实测为准**。

## 应用场景

| 场景                                | 说明                                                    |
| --------------------------------- | ----------------------------------------------------- |
| 数据库（Oracle、PostgreSQL、MySQL 的缓冲池） | 缓冲池很大，用显式大页减少 TLB 缺失与页表开销                             |
| 虚拟化（KVM / QEMU）                   | 客户机内存用大页，缓解两层地址翻译（EPT）的开销                             |
| 网络数据面（DPDK）                       | 大块连续内存做包缓冲池，需要大页保证物理连续                                |
| HPC / 机器学习                        | 大数组访问，大页可以显著降低 TLB 缺失                                 |
| JVM                               | `-XX:+UseTransparentHugePages` 或 `-XX:+UseLargePages` |

表中两列：「场景」是使用环境，「说明」是原因。

## 效果验证

``` bash
# 对比使用前后的 TLB 缺失与耗时
perf stat -e dTLB-loads,dTLB-load-misses,page-faults ./app
```

  - 使用大页后，`dTLB-load-misses` 应明显下降；如果没有变化，检查大页是否真的被使用（`HugePages_Free`
    是否减少、`AnonHugePages` 是否增加）。
  - 计数器的使用见《[PMU](/0243_Hardware_PMUs)》。

## 相关文章

  - 内存带宽与延迟见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - NUMA 与内存放置见《[NUMA](/0158_Hardware_NUMA)》。

## Reference

  - [Huge pages - Linux Kernel Documentation
    (hugetlbpage)](https://docs.kernel.org/admin-guide/mm/hugetlbpage.html)
  - [Transparent Hugepage Support - Linux Kernel
    Documentation](https://docs.kernel.org/admin-guide/mm/transhuge.html)
  - [Page (computer memory) -
    Wikipedia](https://en.wikipedia.org/wiki/Page_\(computer_memory\))
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
