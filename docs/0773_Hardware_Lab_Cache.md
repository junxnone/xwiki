---
Title | Hardware Lab Cache
-- | --
Created @ | `2026-12-09T10:53:31Z`
Updated @| `2026-12-09T11:00:47Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/773)

---
# 实验：缓存 TLB 分支与 SIMD 的微基准测量

用**微基准**测出硬件参数，是理解微架构最直接的方法。本文给出四个实验：缓存大小与延迟（指针追逐）、TLB 容量、分支预测代价、SIMD 与 FMA 吞吐。实验方法与陷阱见《[实验方法](/0775_Hardware_Lab_Method)》，系统级实验见《[系统级实验](/0774_Hardware_Lab_System)》。

**通用准备**：绑定核（`taskset -c 2`），固定频率或预热，关闭 Turbo 或记录频率，多次重复取中位数，用 `volatile` 或编译器屏障防止被优化掉，见《[测量方法](/0775_Hardware_Lab_Method)》。

## 测量缓存大小与延迟 指针追逐

**指针追逐（pointer chasing）**：构造一个**随机环形链表**，每次读取的结果就是下一次的地址，**访问之间有数据依赖**，硬件预取与乱序都无法隐藏延迟，测得的就是**单次访问延迟**。

```c
// 构造随机环：next[i] 指向下一个元素，大小为 n 个指针
size_t *buf = aligned_alloc(64, n * sizeof(size_t));
// 把 0..n-1 打乱，连成单一环（Sattolo 算法）
for (size_t i = 0; i < n; i++) buf[i] = i;
for (size_t i = n - 1; i > 0; i--) {
    size_t j = rand() % i;            // 注意：j < i，保证单环
    size_t t = buf[i]; buf[i] = buf[j]; buf[j] = t;
}
size_t p = 0;
for (long k = 0; k < iters; k++) p = buf[p];   // 依赖链
// 总时间 / iters 即每次访问延迟；务必使用 p 防止被优化
```

**做法**：让工作集大小 $n$ 从 4 KB 增长到几百 MB（按 2 的幂或更细），记录每次访问延迟，画出**延迟对工作集大小**的曲线。**读图**：曲线呈**台阶**——工作集小于 L1 时约 4 到 5 个周期（约 1 ns）；超过 L1 后升到 L2 的约 12 到 14 周期；再超出到 L3 的几十周期；最后到 DRAM 的约 70 到 100 ns。**台阶拐点即缓存容量**，台阶高度即各级延迟（不同 CPU 数值不同，此处只是量级）。

| 现象 | 解释 |
| -- | -- |
| 拐点比标称容量略早 | 组相联冲突、与页面映射有关；虚拟索引物理标记 |
| L3 台阶很平缓 | 非包含式或共享，其他核干扰 |
| 步长为 64 的顺序访问看不到台阶 | 预取器隐藏了延迟，**必须随机** |

表中两列：「现象」「解释」。要得到清晰的 TLB 影响需用大页，见下节。缓存原理见《[微架构核心机制](/0724_Hardware_CPU_Microarch_Core)》。

## 测量 TLB 容量

**思路**：让每次访问落在**不同页**，访问页数从少到多，工作集（页数 × 每页一个缓存行）小到不超出缓存，这样延迟台阶**只来自 TLB**。

- 构造指针环，**每页只用一个元素**（步长 4096 字节再加偏移避免缓存组冲突，如 4096+64）；
- 页数从 8 增加到数万，画**延迟对页数**曲线；
- **台阶**：L1 DTLB 容量（如 64 项）、L2 TLB（STLB，如 1536 到 2048 项）以及更远的**页表遍历**代价（数十周期）；
- 用 **`madvise(MADV_HUGEPAGE)` 或 `mmap` 的大页**重做，台阶位置大幅右移，说明大页扩大了 TLB 覆盖（2 MB 页覆盖相同项数的 512 倍内存），见《[内存管理](/0736_Hardware_Memory_Management)》。

**注意**：需要保证页真正被分配（先写一遍）；关闭 THP 以得到 4 KB 页基线（`/sys/kernel/mm/transparent_hugepage/enabled`）；用 `perf stat -e dTLB-load-misses` 对照验证。

## 测量分支预测代价

**目标**：测**误预测代价**（流水线冲刷，约 15 到 20 个周期）。**经典实验**：对**排序与未排序**数组做条件求和：

```c
for (int i = 0; i < n; i++)
    if (data[i] >= 128) sum += data[i];   // 数据为随机字节
```

| 条件 | 现象 |
| -- | -- |
| 数据**随机** | 分支约 50% 误预测，每元素时间高 |
| 数据**先排序** | 分支规律（前半不取、后半取），预测几乎全对，**显著更快**（常快 2 到 6 倍） |
| 编译器改成 `cmov` 或位运算 | 两种数据时间相同（无分支） |

表中两列：「条件」「现象」。**定量**：设随机时间为 $T_r$、排序为 $T_s$，每元素误预测率约 0.5，则**误预测代价约** $(T_r - T_s) / 0.5$ 个周期，其中 $T$ 以周期/元素计。**更精细**：控制分支**取向概率** $p$，画时间对 $p$ 的曲线，在 $p=0.5$ 最差；也可用不同历史长度的模式（周期为 $k$ 的重复序列）**测预测器能记住的最大模式长度**。验证用 `perf stat -e branch-misses`，见《[分支预测](/0219_Hardware_CPU_BP)》。

## 测量 SIMD 与 FMA 吞吐

**目标**：测**每周期峰值浮点吞吐**，核对理论值。**做法**：用多条**相互独立**的 FMA 依赖链，隐藏 FMA 延迟（约 4 周期），让两个 FMA 端口都满载：

```c
// 8 条独立累加器：延迟 4 周期 × 2 端口 = 至少 8 条链才能打满
__m256 a0 = _mm256_set1_ps(1), /* ... a1 到 a7 同理 */;
for (long i = 0; i < iters; i++) {
    a0 = _mm256_fmadd_ps(a0, b, c);
    a1 = _mm256_fmadd_ps(a1, b, c);
    /* ... a2 到 a7 ... */
}
// 结果写回 volatile 防止被消除；编译 -O2 -mavx2 -mfma
```

**换算**：每个 AVX2 FMA 做 8 个单精度乘加 = 16 FLOP；吞吐 $\text{FLOPS} = \text{频率} \times \text{FMA 端口数} \times 16$，其中频率须取**该指令集下的实际频率**（AVX 可能降频）。**变化实验**：只用 1 条链（暴露延迟）、增加到 2、4、8、16 条链观察**吞吐随并行度的增长直到饱和**；换 SSE、AVX2、AVX-512 比较宽度与降频；加入内存操作数观察加载端口。结果与理论比较：缺口通常来自频率、端口争用、编译器重排，见《[SIMD 高级](/0738_Hardware_SIMD_Advanced)》《[CPU 性能模型](/0731_Hardware_CPU_Perf_Model)》。

## 相关文章

- 带宽与系统效应实验见《[系统级实验](/0774_Hardware_Lab_System)》；方法学见《[实验方法](/0775_Hardware_Lab_Method)》。

## Reference

- Ulrich Drepper, *What Every Programmer Should Know About Memory*
- Agner Fog, *Instruction tables* 与 *Microarchitecture*
- [lmbench](https://lmbench.sourceforge.net/)；[Chips and Cheese 微基准文章](https://chipsandcheese.com/)

