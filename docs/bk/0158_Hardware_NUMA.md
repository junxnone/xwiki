-----

| Title     | Hardware NUMA                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-08-09T06:26:17Z`                               |
| Updated @ | `2026-11-29T13:21:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/158) |

-----

**NUMA（非统一内存访问）**
指多处理器系统里，**每个处理器有自己的"本地内存"，访问本地内存快、访问别的处理器的内存慢**。多路服务器、Chiplet
架构的处理器都是 NUMA，**不理解 NUMA 就容易写出"线程数加倍、性能反而下降"的程序**。相关内容：缓存见《[缓存一致性
MESI](/0370_Hardware_CPU_Cache_Coherence)》，多路与互联见《[多核与多路](/0363_Hardware_CPU_MultiCore)》，内存带宽与延迟见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

# NUMA 架构

  - NUMA - `Non Uniform Memory Access/非统一内存访问`
      - SMP - `symmetric multiprocessor` - 对称处理器
  - Node - \[CPU, Memory\]
  - Optimization
      - 核绑定
          - Core 0 是系统调度核，避免绑定
      - 2 CPU/2 Instance
      - 线程数和物理核数一致

## UMA & NUMA

| UMA                                                          | NUMA                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| ![image](media/f368f202b225b03ca3c150dbdaa84261f5202202.png) | ![image](media/85b3410411f09efef73e96391afc140db61a365a.png) |

## `Local Access` & `Remote Access`

  - **Latency** - `Local Access` \< `Remote Access`

| ![image](media/85b3410411f09efef73e96391afc140db61a365a.png) | ![image](media/2525ca1f69e52d5fcd185e1e9b8e7d82b797c1b1.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |

## 进程 & 内存 分配策略

  - 进程
      - cpunodebind
      - phycpubind
  - 内存
      - localalloc
      - preferred
      - membind
      - interleave

## 为什么会有 NUMA

``` mermaid
flowchart LR
    subgraph N0["NUMA 节点 0（Socket 0）"]
        C0["核心 0~19<br/>共享 L3"] --- MC0["内存控制器 0"] --- M0[("本地内存 0")]
    end
    subgraph N1["NUMA 节点 1（Socket 1）"]
        C1["核心 20~39<br/>共享 L3"] --- MC1["内存控制器 1"] --- M1[("本地内存 1")]
    end
    C0 <-->|"UPI / Infinity Fabric<br/>跨节点互联"| C1
```

图中：

  - 每个 **Socket（节点）** 有自己的核心、L3 缓存、**内存控制器**和**本地内存**。
  - 核心访问**本地内存**直接走本节点的内存控制器，**快**；访问**另一个节点的内存**要经过跨 Socket 互联（Intel
    UPI、AMD Infinity Fabric），**延迟更高、带宽更低**。
  - 单个内存控制器的通道数有限，把所有核心挂在同一个控制器上会成为瓶颈，所以大系统把内存**分散**到多个节点——这是 NUMA 的由来。

## 访问代价

| 访问类型                        | 延迟（典型）                         | 带宽（典型）                       | 说明                         |
| --------------------------- | ------------------------------ | ---------------------------- | -------------------------- |
| 本地内存                        | 约 80\~100 ns                   | 该节点内存控制器的全部带宽                | 最快                         |
| 同 Socket 的另一个子节点（SNC / NPS） | 约 100\~130 ns                  | 略低                           | 开启 Sub-NUMA Clustering 后出现 |
| **远端 Socket 内存**            | 约 140~~250 ns（约本地的 1.5~~2.5 倍） | **受互联带宽限制，可能只有本地的 30%\~60%** | 最慢，且占用互联带宽                 |

表中三列：「访问类型」是位置，「延迟」「带宽」是数量级，「说明」补充。`numactl -H` 里的 `node distances`
就是**相对延迟**（本地为 10，远端如 21 表示约 2.1 倍），见下文用例。

## 拓扑变体

| 拓扑                                           | 说明                                                                                |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| **多路服务器（2 / 4 / 8 路）**                       | 每个 Socket 一个 NUMA 节点，经 UPI / Infinity Fabric 互联                                   |
| **Sub-NUMA Clustering（SNC，Intel）/ NPS（AMD）** | **把一个 Socket 再拆成 2 或 4 个子节点**，每个子节点只用一部分内存通道和 L3 分片，**降低本地延迟**，但需要软件更精细地放置数据      |
| **Chiplet 架构（AMD EPYC、Intel 多 tile）**        | 一个封装内有多个裸片，内存控制器位置不同，**同一封装内也可能出现"近 / 远"差异**                                      |
| **CXL 内存**                                   | 通过 CXL 接入的内存在系统里常以**无 CPU 的 NUMA 节点**出现，见《[CXL 与内存扩展](/0422_Hardware_Memory_CXL)》 |
| **UMA（统一访问）**                                | 单 Socket 桌面 CPU：所有核心到内存的延迟近似相等                                                    |

表中两列：「拓扑」是类型，「说明」是特点。

## 内存分配：first-touch 与策略

Linux 默认的内存放置策略是 **first-touch（首次触碰）**：**内存页分配在"第一次写入它的线程"所在的 NUMA
节点上**。因此：

``` c
// 错误：单线程初始化，所有页都落在线程 0 所在的节点
for (size_t i = 0; i < N; i++) a[i] = 0;

// 正确：用与后续计算相同的并行方式初始化，让每个线程"触碰"自己将来使用的那部分
#pragma omp parallel for schedule(static)
for (size_t i = 0; i < N; i++) a[i] = 0;

#pragma omp parallel for schedule(static)       // 后续计算使用同样的静态划分
for (size_t i = 0; i < N; i++) b[i] += a[i];
```

要点：**初始化和使用的线程划分要一致**（静态调度），数据才会在"使用它的节点"上。

| 内存策略（`numactl`）    | 含义                       | 适用                           |
| ------------------ | ------------------------ | ---------------------------- |
| `--localalloc`     | 在当前运行的节点上分配（默认）          | 线程已绑定到节点                     |
| `--membind=N`      | 只能在指定节点分配，**不足时直接失败或换出** | 严格控制                         |
| `--preferred=N`    | 优先在节点 N 分配，不足时到别处        | 软偏好                          |
| `--interleave=all` | 页面**轮流**分布在所有节点          | 多节点线程共享的大数组，**均摊带宽**，避免单节点热点 |

表中三列：「内存策略」是 `numactl` 选项，「含义」是行为，「适用」是场景。**多个节点上的线程都要访问同一大块数据时，用
`--interleave=all`**，平均带宽，比 first-touch 到某一个节点更稳。

## 进程放置

``` bash
numactl --cpunodebind=0 --membind=0 ./app            # 进程和内存都绑到节点 0
numactl --physcpubind=0-9 ./app                       # 绑到指定物理 CPU
taskset -c 0-9 ./app                                  # 只绑 CPU（不管内存）
numactl --interleave=all ./app                        # 交织分配
```

  - 绑定后，**线程数不要超过绑定的核心数**，避免超订；使用线程数与物理核数一致（见上文 Optimization 一节）。
  - 使用 OpenMP 时配合 `OMP_PLACES=cores`、`OMP_PROC_BIND=close|spread`，见
    [OpenMP
    绑核](https://junxnone.github.io/opt/#/0027_PARA_OpenMP_BindCore)。
  - 在 Hybrid 架构上还要区分 P-Core 与 E-Core，见《[Thread
    Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。

## Linux 的自动 NUMA 平衡

内核有 **AutoNUMA（NUMA
Balancing）**：定期把页标记为不可访问，通过**缺页**观察哪些线程访问了哪些页，再**迁移页面或线程**到同一节点。

``` bash
cat /proc/sys/kernel/numa_balancing           # 1 开启，0 关闭
grep numa /proc/vmstat                         # numa_hit / numa_miss / numa_pages_migrated 等统计
```

  - 对**访问模式稳定**的程序有帮助；但**它本身有开销（额外缺页、页迁移）**，对延迟敏感或已经手工绑定的程序常**关闭**：`sysctl
    kernel.numa_balancing=0`。
  - 观察 `numastat` 可以看到各节点的 `numa_hit` / `numa_miss` /
    `other_node`，**`other_node` 与 `numa_miss` 高说明大量远端访问**。

<!-- end list -->

``` bash
numastat                         # 系统级
numastat -p $(pidof app)         # 某进程在各节点上的内存分布
```

## 测量与诊断

| 目的           | 方法                                                                                                                                                              |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 查看拓扑         | `numactl -H`、`lscpu`、`lstopo`，见《[lscpu 与 lspci](/0401_Hardware_Info_Lscpu)》                                                                                     |
| 节点间延迟 / 带宽矩阵 | Intel MLC：`mlc --latency_matrix`、`mlc --bandwidth_matrix`，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》                                                         |
| 测可持续带宽       | STREAM，**每个节点单独测，再整机测**，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》                                                                                            |
| 程序是否有远端访问    | `numastat -p`、`perf stat -e node-loads,node-load-misses`、`perf mem`；VTune 的 Memory Access 分析，见 [VTune](https://junxnone.github.io/opt/#/0059_Tools_Vtune_AT_MA) |
| 内存放置         | `/proc/<pid>/numa_maps` 显示每段内存在各节点的页数                                                                                                                           |

表中两列：「目的」是需求，「方法」是工具。

## 常见问题

| 现象                   | 可能原因                    | 做法                                                            |
| -------------------- | ----------------------- | ------------------------------------------------------------- |
| 线程数从 20 加到 40 性能不升反降 | 线程跨节点，远端访问 + 争用互联带宽     | 绑核到单个节点，或使用 `interleave`                                      |
| 多路机器上带宽远低于理论值        | 内存都分配在一个节点，其他节点远程访问     | 并行初始化实现 first-touch；`numactl --interleave`                    |
| 性能抖动、结果不稳定           | 线程被调度器迁移、页被自动平衡迁移       | 绑核、关闭 NUMA 平衡                                                 |
| 一个节点内存耗尽，另一个节点很空     | `membind` 太严格，或工作负载分布不均 | 检查 `numactl -H` 的 `free`，调整策略                                 |
| 容器 / 虚拟机性能差          | 客户机看不到真实的 NUMA 拓扑       | 在虚拟化层配置 vNUMA，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》 |
| 数据库 / JVM 缓存命中不稳定    | 页被迁移或线程跨节点              | 使用 NUMA 感知配置（如 JVM `-XX:+UseNUMA`、数据库的 NUMA 选项）               |

表中三列：「现象」是症状，「可能原因」是根源，「做法」是处理。更多排查见《[性能问题排查清单](/0423_Hardware_Practice_Troubleshooting)》。

## UseCase

  - Tools
      - numactl - Linux
      - coreinfo.exe - Windows

-----

  - `numactl -H` 查看 `NUMA Node`

<!-- end list -->

    available: 2 nodes (0-1)
    node 0 cpus: 0 2 4 6 8 10 12 14 16 18 20 22 24 26 28 30 32 34 36 38
    node 0 size: 160990 MB
    node 0 free: 38998 MB
    node 1 cpus: 1 3 5 7 9 11 13 15 17 19 21 23 25 27 29 31 33 35 37 39
    node 1 size: 112869 MB
    node 1 free: 38065 MB
    node distances:
    node   0   1
      0:  10  21
      1:  21  10

>   - node distances - 访问延迟 `Remote Access` 是 `Local Access` 的 2.1 倍

## Reference

  - [NUMA架构的CPU](http://cenalulu.github.io/linux/numa/)
  - [为什么 NUMA
    会影响程序的延迟](https://draveness.me/whys-the-design-numa-performance/)
  - [NUMA Support -
    MS](https://docs.microsoft.com/en-us/windows/win32/procthread/numa-support)
  - [NUMA DEEP DIVE PART 4: LOCAL MEMORY
    OPTIMIZATION](https://frankdenneman.nl/2016/07/13/numa-deep-dive-4-local-memory-optimization/)
