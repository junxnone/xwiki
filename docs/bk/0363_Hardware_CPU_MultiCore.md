-----

| Title     | Hardware CPU MultiCore                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:46Z`                               |
| Updated @ | `2026-11-29T11:36:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/363) |

-----

# 多核与多路

单核频率受功耗和散热限制，很难继续提高（见《[主频
睿频与功耗](/0358_Hardware_CPU_Frequency)》），于是处理器转向**增加核心数量**。从一颗芯片上集成多个核心（**多核**），到一台机器里安装多颗处理器（**多路**），形成了从
PC 到服务器的不同层次的并行硬件。

## 层次关系

``` mermaid
flowchart TB
    SYS[服务器 / 整机] --> S0[Socket 0<br/>CPU 封装]
    SYS --> S1[Socket 1<br/>CPU 封装]
    S0 --> C00[核心 0<br/>L1 / L2]
    S0 --> C01[核心 1<br/>L1 / L2]
    S0 --> L30[共享 L3]
    S0 --> MC0[内存控制器 → 本地内存]
    S1 --> C10[核心 2<br/>L1 / L2]
    S1 --> C11[核心 3<br/>L1 / L2]
    S1 --> L31[共享 L3]
    S1 --> MC1[内存控制器 → 本地内存]
    S0 <-->|UPI / Infinity Fabric<br/>跨路互联| S1
```

图中：

  - **Socket（路）**：主板上的一个处理器插槽，一颗物理封装的 CPU。双路服务器有两个 Socket。
  - **核心（Core）**：每个核心有自己的 L1、L2 缓存；同一个 Socket 内的核心共享 L3 缓存和内存控制器。
  - **本地内存**：每个 Socket 连接自己的内存，访问**本路内存快，访问另一路的内存要经过互联，慢**。
  - **跨路互联**：Intel 称 UPI（Ultra Path Interconnect），AMD 称 Infinity
    Fabric，用于路与路之间的缓存一致性和内存访问。
  - 一个核心还可以有多个硬件线程，见《[超线程](/0295_Hardware_CPU_HT)》。

## 基本术语

| 术语               | 含义                                                            |
| ---------------- | ------------------------------------------------------------- |
| 多核（Multi-core）   | 同一块芯片上有多个独立的处理核心                                              |
| 多路（Multi-socket） | 一台机器上有多个 CPU 封装                                               |
| 物理核心 / 逻辑核心      | 逻辑核心 = 物理核心数 × 每核硬件线程数（有超线程时为 2）                              |
| 众核（Many-core）    | 核心数量很多（几十到上百），单核较简单，如 GPU、早期 Xeon Phi                         |
| Chiplet（小芯片）     | 把多个小裸片封装在一起，通过片间互联拼成一个处理器（AMD EPYC/Ryzen、Intel Meteor Lake 等） |
| SMP              | 对称多处理：所有核心地位平等，共享同一块内存，见《[CPU 概览](/0002_Hardware_CPU)》        |
| NUMA             | 非一致内存访问：不同核心访问不同内存的延迟不同，见《[NUMA](/0158_Hardware_NUMA)》        |

表中两列：「术语」是名词，「含义」是解释。

## 核心间的互联与缓存一致性

多个核心要共享数据，就需要：

  - **片内互联**：核心、L3 缓存分片、内存控制器通过环形总线（Ring）或网格（Mesh）连接。核心越多，访问延迟越高。
  - **缓存一致性协议**：每个核心有私有缓存，同一份数据可能被缓存多份，硬件用一致性协议（如
    MESI）保证各缓存看到一致的数据，见《[Cache](/0016_Hardware_CPU_Cache)》。
  - **伪共享（False
    Sharing）**：两个核心修改同一缓存行内的不同变量，导致缓存行在核心之间反复来回失效，性能急剧下降，是多线程程序的常见陷阱。

## 并行加速的理论极限

增加核心不会让所有程序等比例加速。**Amdahl 定律**给出了固定问题规模下的加速上限：

$$ S(N) = \\frac{1}{(1-p) + \\dfrac{p}{N}} $$

其中：

  - $S(N)$：使用 $N$ 个核心时的加速比
  - $p$：程序中可以并行执行的部分所占的比例，取值 0\~1
  - $1-p$：必须串行执行的比例
  - $N$：核心数

当 $N \\to \\infty$ 时，$S \\to \\dfrac{1}{1-p}$。例如并行比例 $p = 0.95$，最多只能加速
20 倍，哪怕有一千个核心。

**Gustafson 定律**则从"问题规模随核心数增长"的角度看：

$$ S(N) = (1-p) + p,N $$

其中符号含义与上式相同，但这里 $p$ 是**在 $N$
个核心上**并行部分所占的时间比例。当问题规模可以随核心数一起扩大时，加速比可以近似线性增长。

| 定律        | 假设         | 结论         |
| --------- | ---------- | ---------- |
| Amdahl    | 问题规模固定     | 串行部分决定加速上限 |
| Gustafson | 问题规模随核心数增大 | 加速比近似线性增长  |

表中三列：「定律」是名称，「假设」是前提，「结论」是推论。实践中还要考虑同步开销、负载不均衡、内存带宽等因素。

## 多核编程的常见问题

| 问题        | 说明              | 对策                       |
| --------- | --------------- | ------------------------ |
| 负载不均衡     | 部分线程先完成，等待最慢的   | 动态调度、任务窃取                |
| 内存带宽瓶颈    | 多个核心争抢同一条内存带宽   | 提高数据复用、缓存分块              |
| 伪共享       | 不同线程写同一缓存行的不同变量 | 按缓存行对齐、填充                |
| NUMA 远端访问 | 线程访问另一路的内存      | 绑核 + 内存就近分配（first-touch） |
| 同步开销      | 锁、原子操作、屏障本身耗时   | 减少共享、使用无锁/分区数据结构         |

表中三列：「问题」是现象，「说明」是原因，「对策」是常见解决方式。并行库和线程绑定的介绍可参见
[OpenMP](https://junxnone.github.io/opt/#/0032_PARA_OpenMP) 和 [OpenMP
绑核](https://junxnone.github.io/opt/#/0027_PARA_OpenMP_BindCore)。

## 查看拓扑

``` bash
lscpu                        # Socket、核心、线程、缓存、NUMA 节点
lscpu -e                     # 每个逻辑 CPU 的 Socket / Core / NUMA 对应关系
numactl --hardware           # NUMA 节点与内存、节点间距离
lstopo                       # hwloc 工具，图形化拓扑（含缓存共享关系）
```

`lscpu` 的关键字段：

| 字段                   | 含义                |
| -------------------- | ----------------- |
| `Socket(s)`          | 物理 CPU 个数         |
| `Core(s) per socket` | 每个 Socket 的物理核心数  |
| `Thread(s) per core` | 每个核心的硬件线程数（1 或 2） |
| `NUMA node(s)`       | NUMA 节点数          |

表中两列：「字段」是 `lscpu` 输出项，「含义」是它表示的内容。逻辑 CPU 总数 = Socket × 每 Socket 核心数 ×
每核线程数。

## 控制线程的位置

``` bash
taskset -c 0-3 ./app                       # 只允许在 CPU 0~3 上运行
numactl --cpunodebind=0 --membind=0 ./app  # 绑定到 NUMA 节点 0 的核心和内存
```

  - 把线程固定在相邻核心上，可以复用共享缓存；固定在同一 NUMA 节点上，可以避免远端内存访问。
  - 对 Hybrid 架构，还需要考虑线程应该跑在 P-Core 还是 E-Core，见《[Hybrid
    架构](/0302_Hardware_CPU_Hybrid)》《[Thread
    Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。

## 相关文章

  - 线程与超线程见《[超线程](/0295_Hardware_CPU_HT)》。
  - NUMA 架构见《[NUMA](/0158_Hardware_NUMA)》。
  - 并行编程见 [并行计算](https://junxnone.github.io/opt/#/0023_PARA)。

## Reference

  - [Multi-core processor -
    Wikipedia](https://en.wikipedia.org/wiki/Multi-core_processor)
  - [Amdahl's law -
    Wikipedia](https://en.wikipedia.org/wiki/Amdahl%27s_law)
  - [Gustafson's law -
    Wikipedia](https://en.wikipedia.org/wiki/Gustafson%27s_law)
  - [Hardware Locality
    (hwloc)](https://www.open-mpi.org/projects/hwloc/)
