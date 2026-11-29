---
Title | Hardware CPU Cache Prefetch
-- | --
Created @ | `2026-11-29T13:47:31Z`
Updated @| `2026-11-29T13:47:31Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/433)

---
# 预取器

内存访问的延迟是几百个周期，**如果等程序真正用到数据才去取，CPU 就要空等**。**预取（Prefetch）** 的思路是：**预测程序接下来要访问哪些数据，提前把它们从内存搬进缓存**，等真正用到时已经在缓存里，从而隐藏延迟。预取是现代 CPU 里**最重要但最不为人知的优化之一**：顺序遍历数组之所以那么快，很大程度上是硬件预取器的功劳。缓存层次见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》，缓存行见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》，延迟与带宽见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## 预取为什么有效

```mermaid
sequenceDiagram
    participant CPU as CPU 核心
    participant PF as 预取器
    participant C as 缓存
    participant M as 内存
    CPU->>C: 访问 A[0]（缺失）
    C->>M: 取 A[0] 所在缓存行
    PF->>PF: 发现访问模式：A[0]、A[1] 顺序递增
    PF->>M: 提前请求 A[8]、A[16]、A[24] ……
    M-->>C: 数据陆续到达缓存
    CPU->>C: 访问 A[8]（命中！已被预取）
```

图中：

- CPU 第一次访问 `A[0]` 缺失，要等内存；
- **预取器观察到连续访问的模式**，**抢先**向内存请求后面的缓存行；
- 等 CPU 执行到 `A[8]` 时，数据已经在缓存里，**延迟被隐藏**，相当于"提前用掉了等待时间"。

预取需要**足够提前**才能完全隐藏延迟：

$$
d \;\ge\; \left\lceil \frac{L_{\text{mem}}}{T_{\text{iter}}} \right\rceil
$$

其中：

- $d$：**预取距离**，即提前多少次循环迭代（或多少个缓存行）发起预取
- $L_{\text{mem}}$：内存访问延迟（如 80 ns）
- $T_{\text{iter}}$：循环一次迭代的耗时（如 4 ns）
- $\lceil\cdot\rceil$：向上取整

例如 $L_{\text{mem}} = 80$ ns、$T_{\text{iter}} = 4$ ns：$d \ge 20$，即需要**提前 20 次迭代**发起预取。**提前太少，数据还没到就要用（只隐藏一部分延迟）；提前太多，数据可能在用到前已被缓存替换掉**，见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》。

## 硬件预取器

CPU 内置多种预取器，各自盯着不同的访问模式：

| 预取器类型 | 识别的模式 | 位置 | 说明 |
| -- | -- | -- | -- |
| **下一行预取（Next-line）** | 访问了缓存行 $N$，就取 $N+1$ | L1 / L2 | 最简单，对顺序访问有效 |
| **流式预取（Stream / Streamer）** | **连续的升序或降序访问**，检测到后连续取后面多行 | L1 / L2 | 最重要，覆盖数组遍历；预取深度可随置信度增加 |
| **步长预取（Stride / IP-based）** | **同一条指令（按指令地址 IP 区分）以固定步长访问**，如 `a[i*4]` | L1 | 识别规则的非单位步长访问 |
| **相邻行预取（Adjacent line / Spatial）** | 取到缓存行时，**顺便取与它配对的相邻行**（凑成 128 字节对） | L2 | 对空间局部性好的数据有利，对随机访问浪费带宽 |
| **指令预取** | 顺序取指、分支目标 | L1I | 前端用，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》 |
| **复杂模式预取（高级）** | 更复杂的重复模式，如位移序列（VLDP）、**指针 / 相关性** | L2 / L3 | 较新的核心有更智能的预取器 |

表中四列：「预取器类型」是名称，「识别的模式」是触发条件，「位置」是工作的缓存级别，「说明」是特点。**各厂商、各代的具体实现不同且多不公开**，上表是通用的分类。

### 硬件预取器的特点

| 特点 | 说明 |
| -- | -- |
| **只在缓存缺失 / 命中序列满足模式时才启动** | 刚开始访问的前几行不会被预取，需要"预热" |
| **不跨页** | 多数预取器**不会越过 4 KB 页边界**（因为下一页的物理地址未知），所以**每个页的开头都要重新建立模式**；用大页可以缓解，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| **有并发上限** | 能同时在途的预取数量有限，受**填充缓冲（LFB / MSHR）** 数量限制，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》 |
| **有时会"帮倒忙"** | 预测错误时浪费内存带宽、污染缓存 |
| **对随机访问、指针追逐无效** | 地址依赖于前一次数据，无法提前预测 |

表中两列：「特点」是项目，「说明」是内容。

## 软件预取

当硬件预取器**无法识别访问模式**（如间接访问、链表、哈希表）而**程序员知道将要访问什么**时，可以显式预取：

| 指令（x86） | 含义 | 预取到 |
| -- | -- | -- |
| `prefetcht0` | 取到所有缓存级别 | L1（及以上） |
| `prefetcht1` | 取到 L2 及以上 | L2 |
| `prefetcht2` | 取到 L3 及以上 | L3 |
| `prefetchnta` | **非临时**：尽量少污染缓存，用完即弃 | 靠近 L1，但不保留在较低层 |
| `prefetchw` | **为写入做预取**，直接获得独占权，见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》 | L1（独占） |

表中三列：「指令」是助记符，「含义」是语义，「预取到」是目标层级。Arm 对应 `PRFM`（`PLDL1KEEP` 等变体）。**预取只是提示，CPU 可以忽略**；预取**不会引起异常**，对无效地址也安全。

```c
#include <xmmintrin.h>

// 间接访问：data[idx[i]]，硬件预取器无法预测 idx 内容
#define PD 16                                       // 预取距离：提前 16 次迭代
for (int i = 0; i < n; i++) {
    if (i + PD < n)
        __builtin_prefetch(&data[idx[i + PD]], 0, 3);    // (地址, 0=读/1=写, 局部性 0~3)
    sum += data[idx[i]];
}
```

`__builtin_prefetch(addr, rw, locality)`：`rw` 为 0 表示读、1 表示写；`locality` 为 3 对应 `prefetcht0`（保留在所有层级）、0 对应 `prefetchnta`（不保留）。

### 软件预取的使用原则

| 场景 | 建议 |
| -- | -- |
| 规则的顺序 / 步长访问 | **不需要**，硬件预取器已经处理，手工预取反而可能干扰 |
| **间接访问**（`a[idx[i]]`） | 适合，因为 `idx[i+PD]` 可以提前读到 |
| **链表 / 树遍历** | 下一节点地址要读完当前节点才知道，无法提前（除非数据结构里预存了更远的指针或做批量遍历） |
| 哈希表探测 | 批量计算多个哈希，分阶段预取再访问（"交错"技术） |
| 大块不重复使用的数据 | 使用 `prefetchnta` 或非临时存储，避免污染，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| 数据已经在缓存里 | 预取只是浪费指令 |

表中两列：「场景」是情形，「建议」是做法。**手工预取的效果高度依赖于预取距离和机器，要实测**；编译器选项（`-fprefetch-loop-arrays`）可以自动插入，但收益不稳定。

## 评估预取效果的指标

| 指标 | 定义 | 说明 |
| -- | -- | -- |
| **覆盖率（Coverage）** | 被预取覆盖的缺失数 ÷ 总缺失数 | 预取"救回"了多少次缺失 |
| **准确率（Accuracy）** | 有用的预取数 ÷ 总预取数 | 预取的数据有多少被用到；低则浪费带宽 |
| **及时性（Timeliness）** | 预取是否在用到之前到达 | 晚到的预取只隐藏一部分延迟 |
| **带宽开销** | 预取带来的额外内存流量 | 带宽受限时预取可能反而拖慢 |

表中三列：「指标」是名称，「定义」是公式，「说明」是含义。

## 观察与实验

```bash
# 比较有无预取时的缺失
perf stat -e L1-dcache-load-misses,LLC-load-misses,cycles,instructions ./app

# Intel：事件名随微架构而异，可用 perf list 查找（含 "prefetch"、"pf" 字样的事件）
perf list | grep -i -E "prefetch|l2_rqsts.*pf"
```

做**对照实验**时，可以在支持的平台上**关闭硬件预取器**（需要 root，**仅用于实验**）：

```bash
# Intel：MSR 0x1A4，低 4 位控制 4 个预取器，置 1 为关闭
sudo modprobe msr
sudo rdmsr 0x1a4                          # 读取当前值
sudo wrmsr -a 0x1a4 0xf                   # 关闭全部 4 个硬件预取器（所有 CPU）
sudo wrmsr -a 0x1a4 0x0                   # 恢复
```

不同代际的位含义不同，**只能在测试机上做，且要记录并还原**；部分 BIOS 也提供"硬件预取"开关，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》。

## 预取对性能的影响

| 场景 | 现象 | 说明 |
| -- | -- | -- |
| 顺序遍历大数组 | **几乎达到内存带宽上限** | 流式预取器工作良好，见《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》 |
| 随机访问大数组 | 延迟高，每次都缺失 | 无法预测；用多线程、批量访问提高内存级并行 |
| 步长是 2 的幂次且很大（如 4096 字节） | 预取无效，还可能引发缓存冲突 | 见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》 |
| 短小的数组 / 频繁换页 | 预取来不及建立模式 | 页边界处中断，大页帮助 |
| 多线程同时跑 | 预取器争抢带宽 | 带宽受限时，预取可能降低总吞吐 |
| 访存带宽已打满 | 预取只会增加流量 | 关闭预取或减少预取深度可能更好 |

表中三列：「场景」是情形，「现象」是结果，「说明」是原因。

## 相关

- 预取对**延迟隐藏**的意义与内存级并行（MLP）的关系见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
- 优化数据布局让硬件预取器更有效见《[内存对齐与结构体布局](/0429_Hardware_Data_Alignment)》。
- 程序层面的预取与访存优化路线见 [opt 的 RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap) 第 4 章"内存与 Cache"（软件预取、硬件预取器）。

## Reference

- [Cache prefetching - Wikipedia](https://en.wikipedia.org/wiki/Cache_prefetching)
- [Intel 64 and IA-32 Architectures Optimization Reference Manual（Prefetching）](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html)
- [What Every Programmer Should Know About Memory (Drepper) - Section 6.3 Prefetching](https://www.akkadia.org/drepper/cpumemory.pdf)
- [GCC: __builtin_prefetch](https://gcc.gnu.org/onlinedocs/gcc/Other-Builtins.html)

