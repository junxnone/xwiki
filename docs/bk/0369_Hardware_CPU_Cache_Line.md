-----

| Title     | Hardware CPU Cache Line                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:32Z`                               |
| Updated @ | `2026-11-29T11:45:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/369) |

-----

# Cache Line

**缓存行（Cache Line）是缓存与内存之间数据传输和管理的最小单位**，在 x86 和大多数 Arm 处理器上是 **64
字节**。哪怕只读一个字节，硬件也会把它所在的整个 64
字节块搬进缓存。理解缓存行，是理解"为什么顺序访问快、为什么多线程会互相拖慢"的关键。缓存的整体层次见《[L1
L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》，映射方式与 MESI 基本概念见《[Cache
Memory](/0016_Hardware_CPU_Cache)》。

## 内存地址如何对应到缓存

一个地址被拆成三段：**标记（Tag）、组索引（Index）、行内偏移（Offset）**。

``` mermaid
flowchart LR
    ADDR["内存地址"] --> TAG["Tag 标记<br/>高位"]
    ADDR --> IDX["Index 组索引<br/>中间位"]
    ADDR --> OFF["Offset 行内偏移<br/>低位"]
    IDX -->|选择某一组 Set| SET["缓存组<br/>含 W 个缓存行"]
    TAG -->|与组内各行的 Tag 比较| HIT{"命中?"}
    OFF -->|命中后从行内取字节| DATA["数据"]
    SET --> HIT
```

图中：

  - **Offset（偏移）**：低位，用来定位缓存行内的哪个字节，位数 $b = \\log\_2(\\text{行大小})$。
  - **Index（索引）**：中间位，用来选择缓存的哪一组，位数 $s = \\log\_2(\\text{组数})$。
  - **Tag（标记）**：剩下的高位，用来在同一组内区分到底是哪一块内存；**只有 Tag 相同才算命中**。
  - 访问时先用 Index 找到组，再把组内每一行的 Tag 与地址的 Tag 比较，命中则用 Offset 取出数据。

三段位数满足：

$$ \\text{行大小} = 2^{b}, \\qquad \\text{组数 } S = \\frac{C}{L \\times W},
\\qquad s = \\log\_2 S $$

其中：

  - $C$：缓存总容量（字节）
  - $L$：缓存行大小（字节），通常为 64
  - $W$：相联度（每组有几路，即几个缓存行）
  - $S$：组数，$s$ 是索引位数，$b$ 是偏移位数
  - Tag 位数 = 地址总位数 $- s - b$

**例子**：32 KB、8 路、64 B 行的 L1D：

  - 偏移位 $b = \\log\_2 64 = 6$
  - 组数 $S = 32768 / (64 \\times 8) = 64$，索引位 $s = 6$
  - 对 48 位物理地址，Tag 位数为 $48 - 6 - 6 = 36$

也就是说，地址的第 6\~11 位决定组，**相差 4096 字节（$2^{12}$）的地址会落在同一组**——这是下面"冲突缺失"的来源。

## 缓存行带来的空间局部性

读一个字节会搬来整整 64 字节，所以**紧挨着的数据"免费"得到**：

| 访问模式           | 缓存行为                    | 结果                       |
| -------------- | ----------------------- | ------------------------ |
| 顺序遍历 `int` 数组  | 每 16 个 `int`（64 B）才缺失一次 | 缺失率约 1/16，加上硬件预取几乎无感     |
| 步长为 64 B 的跳跃访问 | 每次访问都落在新的缓存行            | 每次都缺失，带宽浪费               |
| 随机访问大数组        | 几乎每次都新行                 | 每次访问搬 64 B 只用几个字节，有效带宽极低 |

表中三列：「访问模式」是代码行为，「缓存行为」是硬件反应，「结果」是性能表现。

典型例子——**遍历二维数组的顺序**：

``` c
float a[N][N];

// 快：按行访问，内存连续，每个缓存行内的 16 个 float 都被用到
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
        s += a[i][j];

// 慢：按列访问，每次跳过 N*4 字节，几乎每次都换新缓存行
for (int j = 0; j < N; j++)
    for (int i = 0; i < N; i++)
        s += a[i][j];
```

当 $N$ 足够大时，两者可能相差数倍到十倍以上。C/C++ 是**行主序**，Python 的 NumPy 默认也是行主序，Fortran 和
MATLAB 是列主序。

## 数据布局与对齐

| 做法                     | 说明                                                                             |
| ---------------------- | ------------------------------------------------------------------------------ |
| 结构体数组（AoS）改为数组结构体（SoA） | 只访问某个字段时，SoA 让有用数据紧密排列，缓存行利用率更高，也方便 SIMD，见《[SIMD 概览](/0007_Hardware_SIMD)》     |
| 对齐到 64 B               | 避免一个对象横跨两个缓存行，访问需要两次行传输；`alignas(64)`                                          |
| 热冷字段分离                 | 把常用字段放在结构体开头，使它们落在同一缓存行                                                        |
| 缩小数据类型                 | 用 `float16`、`int8` 等，使每个缓存行容纳更多元素，见《[INT8 与量化](/0353_Hardware_Precision_INT8)》 |

表中两列：「做法」是优化手段，「说明」是原理。

``` c
struct alignas(64) Counter {      // 每个计数器独占一个缓存行
    std::atomic<long> value;
    char pad[64 - sizeof(std::atomic<long>)];
};
```

## 伪共享（False Sharing）

多个线程写**同一缓存行里的不同变量**，虽然逻辑上互不相干，硬件却把整行当作一个单位维护一致性，行在核心之间反复失效、传递，性能急剧下降：

``` mermaid
sequenceDiagram
    participant C0 as 核心 0
    participant L as 缓存行 (x, y)
    participant C1 as 核心 1
    C0->>L: 写 x，独占该行
    C1->>L: 写 y，要求独占，使核心 0 的副本失效
    C0->>L: 再写 x，又要夺回独占权
    C1->>L: 再写 y，再次夺回
```

图中：

  - 变量 `x` 和 `y` 位于同一缓存行，分别由核心 0 和核心 1 频繁写入。
  - 每次写都需要先获得该行的独占权，对方的副本被迫失效；**缓存行在两个核心之间来回"乒乓"**，每次传递要几十个周期。
  - 解决办法是**把它们放到不同缓存行**（填充或 `alignas(64)`），见上面的 `Counter`，一致性协议见《[缓存一致性
    MESI](/0370_Hardware_CPU_Cache_Coherence)》。

## 硬件预取

硬件会根据访问模式**提前把后续缓存行取进来**：

| 预取器    | 作用                         |
| ------ | -------------------------- |
| 相邻行预取  | 访问一行时顺便取相邻的另一行（凑成 128 B 对） |
| 流/步长预取 | 识别连续或固定步长的访问序列，提前取多行       |
| 指令预取   | 提前取后续指令                    |

表中两列：「预取器」是类型，「作用」是行为。可以用 `_mm_prefetch`、`__builtin_prefetch`
手工预取，但**收益不稳定，通常先依赖硬件预取，只在不规则访问（如链表、稀疏图）上考虑软件预取**。

## 查看缓存行大小

``` bash
getconf LEVEL1_DCACHE_LINESIZE      # 常见输出 64
cat /sys/devices/system/cpu/cpu0/cache/index0/coherency_line_size
lscpu -C                            # 各级缓存行信息
```

## 性能分析提示

  - 用 `perf stat -e L1-dcache-load-misses,LLC-load-misses` 查看缺失率，用 `perf
    c2c` 找出**伪共享**的缓存行，见《[PMU](/0243_Hardware_PMUs)》。
  - 在 TMA 中表现为**后端受限 → 内存受限**，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。

## 相关文章

  - 缓存层次见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。
  - 缓存替换见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》。
  - 虚拟内存与 TLB 见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》。

## Reference

  - [CPU cache - Wikipedia](https://en.wikipedia.org/wiki/CPU_cache)
  - [False sharing -
    Wikipedia](https://en.wikipedia.org/wiki/False_sharing)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
  - [perf-c2c(1) - man
    page](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
