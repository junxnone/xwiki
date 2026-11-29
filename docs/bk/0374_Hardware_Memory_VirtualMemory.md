-----

| Title     | Hardware Memory VirtualMemory                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:49Z`                               |
| Updated @ | `2026-11-29T11:45:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/374) |

-----

# 虚拟内存与 TLB

现代操作系统里，**程序看到的地址（虚拟地址）并不是内存条上的真实地址（物理地址）**。操作系统和 CPU
的**内存管理单元（MMU）**配合，把虚拟地址实时翻译成物理地址。这带来了进程隔离、按需分配、地址空间超过物理内存等好处，但也引入了**翻译的开销**——**TLB**
就是为了加速这个翻译而设计的缓存。

## 为什么要虚拟内存

| 目的    | 说明                                 |
| ----- | ---------------------------------- |
| 进程隔离  | 每个进程有独立的地址空间，不能随意访问别的进程和内核的内存      |
| 简化编程  | 每个程序都以为自己独占一片连续的地址空间，无需关心物理内存的真实布局 |
| 按需分配  | 申请了的内存可以先不真正分配物理页，第一次访问时再分配（缺页）    |
| 内存超额  | 不常用的页可以换出到磁盘（swap），让虚拟空间大于物理内存     |
| 共享与映射 | 多个进程共享同一份库代码；文件可以直接映射进地址空间（`mmap`） |
| 权限控制  | 每页可设置只读、可执行、用户/内核等权限，支持安全防护        |

表中两列：「目的」是作用，「说明」是含义。

## 地址翻译：页与页表

内存被划分为固定大小的**页（Page）**，x86 常用 **4
KB**。虚拟地址分为"页号"和"页内偏移"两部分，**只有页号需要翻译，偏移原样不变**：

$$ \\text{虚拟地址} = (\\text{VPN},\\ \\text{offset}), \\qquad \\text{物理地址}
= (\\text{PFN},\\ \\text{offset}) $$

其中：

  - $\\text{VPN}$：Virtual Page Number，虚拟页号
  - $\\text{PFN}$：Physical Frame Number，物理页框号，由页表给出
  - $\\text{offset}$：页内偏移，页大小 $2^{12}=4\\text{ KB}$ 时为地址的低 12 位

**页表（Page Table）** 保存 VPN 到 PFN 的映射以及权限位，由操作系统维护，存放在内存里。64
位地址空间很大，用一张线性表放不下，所以采用**多级页表**：x86-64 使用 4
级（也可扩展为 5 级）。

``` mermaid
flowchart LR
    VA["48 位虚拟地址<br/>9 + 9 + 9 + 9 + 12"] --> L4["PML4 表<br/>用第 1 个 9 位索引"]
    L4 --> L3["PDPT 表<br/>用第 2 个 9 位索引"]
    L3 --> L2["PD 表<br/>用第 3 个 9 位索引"]
    L2 --> L1["PT 表<br/>用第 4 个 9 位索引"]
    L1 --> PFN["物理页框号 PFN"]
    PFN --> PA["物理地址 = PFN + 12 位偏移"]
```

图中：

  - 48 位虚拟地址被切成 4 个 9 位的索引和 12 位页内偏移（$4\\times 9 + 12 = 48$）。
  - CPU 从控制寄存器 `CR3` 指向的最顶层表（PML4）开始，每一级用 9
    位索引选出一个表项，指向下一级表，最后一级（PT）给出物理页框号。
  - 每级表有 $2^9 = 512$ 项，每项 8 字节，正好占满一个 4 KB 页。
  - 这个过程叫**页表遍历（Page Walk）**，需要 **4 次内存访问**才能完成一次翻译，如果每次访存都这样，速度会慢 5 倍。

## TLB：翻译结果的缓存

**TLB（Translation Lookaside Buffer，转译后备缓冲）** 缓存最近使用的"虚拟页 →
物理页"映射。命中时一个周期内完成翻译，不需要遍历页表。

| 层次             | 容量（典型）    | 说明                              |
| -------------- | --------- | ------------------------------- |
| L1 DTLB / ITLB | 几十到上百项    | 数据、指令分开，与 L1 缓存并行查询             |
| L2 TLB（STLB）   | 1\~2 千项左右 | 统一，L1 TLB 缺失后查询，延迟几个周期          |
| 页遍历器 + 页表缓存    | \-        | TLB 全部缺失才启动页表遍历，中间级页表项还有专门的缓存加速 |

表中三列：「层次」是组成部分，「容量」是典型数量级（随微架构变化），「说明」是作用。

**TLB 覆盖范围（TLB Reach）** 是衡量 TLB 能"管"多大内存的指标：

$$ \\text{TLB Reach} = N\_{\\text{entries}} \\times \\text{PageSize} $$

其中：

  - $N\_{\\text{entries}}$：TLB 的表项数
  - $\\text{PageSize}$：页大小

例如 1536 项的 L2 TLB，4 KB 页时只能覆盖 $1536 \\times 4\\text{ KB} = 6\\text{ MB}$
的内存；如果程序的工作集有几十 GB，**访问几乎必然不断发生 TLB
缺失**。提高覆盖范围的方法是使用更大的页，见《[大页](/0375_Hardware_Memory_HugePage)》。

## 一次内存访问的完整路径

``` mermaid
flowchart TB
    A[程序访问虚拟地址] --> B{TLB 命中?}
    B -->|是| C[得到物理地址]
    B -->|否| D[页表遍历<br/>最多 4 次内存访问]
    D --> E{页存在于内存?}
    E -->|是| F[填充 TLB]
    F --> C
    E -->|否| G[缺页异常<br/>由操作系统处理]
    G --> H[分配或从磁盘换入页]
    H --> F
    C --> I[用物理地址访问缓存 / 内存]
```

图中：

  - **TLB 命中**：最快路径，几乎无开销。
  - **TLB 缺失**：硬件自动做页表遍历，成本几十到上百个周期，视中间表项是否在缓存中。
  - **缺页（Page Fault）**：页表里没有有效映射（比如第一次访问刚申请的内存，或被换出到磁盘的页），CPU
    触发异常，由操作系统分配物理页或从磁盘读回，成本从微秒级（首次分配）到毫秒级（从磁盘换入）。
  - 得到物理地址后，才去访问 L1/L2/L3 缓存和内存，见《[L1 L2 L3
    缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。

## 各类事件的代价

| 事件                  | 数量级         | 说明                     |
| ------------------- | ----------- | ---------------------- |
| TLB 命中              | 约 1 周期      | 与缓存查询并行                |
| L1 TLB 缺失，L2 TLB 命中 | 约 5\~10 周期  |                        |
| 页表遍历                | 约 20\~数百周期  | 取决于页表项是否在 L1/L2/L3 缓存中 |
| 次级缺页（minor fault）   | 约 0.1\~几 μs | 页已在内存，只需建立映射           |
| 主缺页（major fault）    | 约 ms        | 需要从磁盘读，最慢              |

表中三列：「事件」是类型，「数量级」是典型代价，「说明」是补充。

## 对性能的影响

| 现象             | 原因                                       | 办法                             |
| -------------- | ---------------------------------------- | ------------------------------ |
| 大数组随机访问很慢      | 每次访问落在不同页，TLB 持续缺失                       | 使用大页、改善局部性                     |
| 程序刚启动或刚分配内存时较慢 | 首次访问触发大量缺页                               | 预先触摸（pre-fault）、`MAP_POPULATE` |
| 内存紧张时系统卡顿      | 频繁换页（swap），主缺页                           | 增加内存、减少内存占用、调低 swappiness      |
| 进程切换后变慢        | TLB 内容被冲刷                                | 现代 CPU 用 PCID/ASID 标记，避免全部冲刷   |
| 虚拟化环境更慢        | 两层翻译（客户机虚拟 → 客户机物理 → 主机物理），页表遍历最多 24 次访存 | 使用大页、EPT/NPT 硬件支持              |

表中三列：「现象」是观察，「原因」是根源，「办法」是对策。

## 查看与诊断

``` bash
# 统计 TLB 缺失
perf stat -e dTLB-loads,dTLB-load-misses,iTLB-load-misses ./app

# 查看缺页次数
/usr/bin/time -v ./app          # Major / Minor page faults
perf stat -e page-faults,major-faults ./app

# 查看进程的内存映射
cat /proc/<pid>/maps
cat /proc/<pid>/smaps_rollup    # RSS、Pss、Swap 等汇总
getconf PAGE_SIZE               # 页大小，常见 4096
```

  - TLB 缺失率高，往往体现在 TMA
    的后端受限（内存受限）里，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。
  - 计数器的使用见《[PMU](/0243_Hardware_PMUs)》。

## 相关文章

  - 缓存对物理地址的访问见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》。
  - 大页与 TLB 覆盖范围见《[大页](/0375_Hardware_Memory_HugePage)》。
  - 内存带宽与延迟见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## Reference

  - [Virtual memory -
    Wikipedia](https://en.wikipedia.org/wiki/Virtual_memory)
  - [Translation lookaside buffer -
    Wikipedia](https://en.wikipedia.org/wiki/Translation_lookaside_buffer)
  - [Page table - Wikipedia](https://en.wikipedia.org/wiki/Page_table)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
  - Intel 64 and IA-32 Architectures Software Developer's Manual, Volume
    3, Chapter 4 (Paging)
