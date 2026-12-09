-----

| Title     | Hardware Lab System                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:53:38Z`                               |
| Updated @ | `2026-12-09T11:00:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/774) |

-----

# 实验：内存带宽 False Sharing NUMA 与降频

本文给出四个系统级实验：内存带宽随线程数的曲线、False Sharing、NUMA 远端访问代价、降频与 Turbo
曲线。单核微基准见《[微基准实验](/0773_Hardware_Lab_Cache)》，方法陷阱见《[实验方法](/0775_Hardware_Lab_Method)》。

## 测量内存带宽随线程数的曲线

**目标**：理解**一个核打不满带宽**，需要多线程才能饱和内存通道。**做法**：写一个 STREAM 风格的 triad：

``` c
// a[i] = b[i] + s * c[i]，数组远大于 LLC（如每个 ≥ 256 MB），OpenMP 并行
#pragma omp parallel for schedule(static)
for (long i = 0; i < N; i++) a[i] = b[i] + s * c[i];
// 带宽 = 3 × N × 8 字节 / 时间（读 2 次、写 1 次；写分配会多一次读，可用非时态存储或按 4 次计）
```

线程数从 1 到全部核逐个增加（`OMP_NUM_THREADS`，绑核
`OMP_PROC_BIND=close/spread`），画**带宽对线程数**曲线。

| 现象                      | 解释                                                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------------------- |
| 1 个线程只有峰值的 20% 到 40%    | 单核**并发未完成缓存缺失数**（LFB，约 10 到 16 个）有限，由《Little 定律》$\\text{带宽} = \\text{并发} \\times \\text{行大小} / \\text{延迟}$ 决定 |
| 随线程数上升，之后**平台**         | 内存通道已饱和，再加线程无益，**甚至略降**                                                                                       |
| 达到平台的线程数远小于总核数          | 带宽受限型程序不需要所有核                                                                                                 |
| `close` 与 `spread` 绑定不同 | 多路时 spread 能同时用满两路的通道                                                                                         |

表中两列：「现象」「解释」。其中 Little 定律：并发 = 吞吐 ×
延迟（见《[实验方法](/0775_Hardware_Lab_Method)》）。**对照**：理论峰值 =
通道数 × 传输速率 × 8 字节（如 8 通道 DDR5-4800 约 307 GB/s，见《[内存
DRAM](/0732_Hardware_Memory_DRAM)》），实测通常达 **70% 到 90%**；与 `Intel
MLC`、`stream` 比较。

## 观察 False Sharing

**False
sharing**：两个线程各改**不同变量**，但变量在**同一缓存行**，缓存一致性协议使该行在两核间**来回失效**，性能骤降。

``` c
struct { long a; long b; } shared;           // a、b 同一缓存行
struct { long a; char pad[64-8]; long b; } padded;   // 独占缓存行
// 线程 1 反复 ++shared.a，线程 2 反复 ++shared.b；对照 padded 版本
```

| 版本                      | 现象                    |
| ----------------------- | --------------------- |
| 共享同一行                   | 比单线程**慢数倍到十几倍**，加线程更慢 |
| 填充到独立缓存行（`alignas(64)`） | 随线程数**线性加速**          |

表中两列：「版本」「现象」。**验证**：`perf c2c record/report` 直接**找出争用的缓存行与偏移**；`perf
stat -e` 观察
`mem_load_l3_hit_retired.xsnp_hitm`（HITM）事件激增。**修复**：结构体填充或对齐、线程私有局部累加最后归约、拆分数组按线程分块。注意**跨
socket**时代价更大。一致性见《[缓存一致性与内存模型](/0370_Hardware_CPU_Cache_Coherence)》。

## 观察 NUMA 远端访问代价

**做法**：用 `numactl` 控制**线程所在节点**与**内存所在节点**，比较本地与远端：

``` bash
numactl --hardware                                   # 查看拓扑与节点距离
numactl --cpunodebind=0 --membind=0 ./bench          # 本地访问
numactl --cpunodebind=0 --membind=1 ./bench          # 远端访问
numactl --interleave=all ./bench                     # 交错分配
```

对**指针追逐**（延迟）与 **STREAM**（带宽）各跑一次：

| 指标 | 本地            | 远端                                         |
| -- | ------------- | ------------------------------------------ |
| 延迟 | 约 80 到 100 ns | 约 130 到 200 ns（多 1.5 到 2 倍）                |
| 带宽 | 满带宽           | 受互连（UPI/Infinity Fabric）限制，常为本地的 50% 到 70% |

表中三列：「指标」「本地」「远端」。以上为量级示意，以实测为准。**还要观察**：默认**首次触碰（first
touch）**策略——由哪个线程第一次写页，页就放在该线程所在节点；单线程初始化再多线程使用会造成**全部页在一个节点**；`numastat
-p <pid>` 显示各节点分配，`perf mem`、`numa_maps`
观察。**优化**：并行初始化、绑核绑内存、`interleave`
用于带宽型、自动 NUMA 平衡的利弊，见《[内存管理](/0736_Hardware_Memory_Management)》《[CPU
调度](/0730_Hardware_CPU_Scheduling)》。

## 观察降频与 Turbo 曲线

**目的**：看到**频率随负载、核数、指令类型、温度、功耗**变化，理解为什么跑分不稳。**实验**：

1.  **活动核数**：让 1、2、4……N 个核满载（死循环或 FMA 密集），用 `turbostat` 或 `perf stat`
    读**每核实际频率**，画**频率对活动核数**——活动核越多，Turbo 上限越低；
2.  **指令类型**：同样核数下，比较标量、AVX2、AVX-512 负载的频率（重 SIMD 可能进入更低频率档）；
3.  **时间曲线**：运行 10 分钟以上的稳定负载，每秒记录**频率、封装功耗、温度**，观察**短时高功耗（PL2）→
    持续功耗（PL1）→ 热降频**的三段；
4.  **限制来源**：`turbostat` 的 `PkgWatt`、`CoreTmp`，Linux
    `/sys/devices/system/cpu/intel_pstate/`，限制原因寄存器（热、功耗 PL1/PL2、电流
    EDP）。

| 阶段       | 表现               |
| -------- | ---------------- |
| 初期 Turbo | 高频，PL2 高功耗，持续几十秒 |
| 稳态       | 功耗落到 PL1，频率降低    |
| 过热       | 温度到达上限，进一步降频或节流  |

表中两列：「阶段」「表现」。**结论**：**同一颗 CPU
的性能依赖散热与功耗设置**；基准测试要**记录频率与温度**或固定频率（`cpupower
frequency-set`、关闭
Turbo）。见《[板级电源与时钟](/0719_Hardware_Board_PowerClock)》《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》。

## 相关文章

  - 单核微基准见《[微基准实验](/0773_Hardware_Lab_Cache)》；测量工具见《[观测与测量](/0748_Hardware_Tools_Measurement)》。

## Reference

  - John McCalpin, [STREAM
    benchmark](https://www.cs.virginia.edu/stream/)
  - [perf c2c](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
  - [Intel
    MLC](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html)
  - Brendan Gregg, *Systems Performance*
