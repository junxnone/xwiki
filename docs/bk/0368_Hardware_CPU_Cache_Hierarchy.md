-----

| Title     | Hardware CPU Cache Hierarchy                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:29Z`                               |
| Updated @ | `2026-11-29T11:45:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/368) |

-----

# L1 L2 L3 缓存层次

CPU 的速度远超内存：一次访问 DRAM 要等几百个时钟周期，而一次浮点乘加只要几个周期。**缓存（Cache）用小而快的 SRAM
存放最近使用的数据，把"又慢又大"的内存和"又快又小"的寄存器之间的差距分几级填平。**
缓存的基本概念（局部性、映射方式、命中与缺失）见《[Cache
Memory](/0016_Hardware_CPU_Cache)》，本文讲**多级层次的结构、指标和对性能的影响**。

## 为什么要分多级

没有一种存储同时满足"容量大、速度快、成本低"。于是用**多级结构**：越靠近核心越小越快，越远越大越慢。

``` mermaid
flowchart TB
    R[寄存器<br/>最快 · 最小] --> L1[L1 缓存<br/>每核私有 · 数十 KB]
    L1 --> L2[L2 缓存<br/>每核私有 · 0.5~2 MB]
    L2 --> L3[L3 缓存<br/>多核共享 · 数十 MB]
    L3 --> DRAM[(内存 DRAM<br/>GB 级 · 较慢)]
    DRAM --> SSD[(SSD / 磁盘<br/>TB 级 · 最慢)]
```

图中：

  - 数据从下往上逐级被缓存：访问时先查 L1，未命中再查 L2，再查 L3，最后访问内存。
  - **L1、L2 通常是每个核心私有**，访问不需要与其他核心竞争；**L3 在同一处理器内共享**，是核心之间交换数据的"集散地"。
  - 越往上容量越小、延迟越低、带宽越高；越往下相反。这就是存储层次（memory hierarchy）。

## 各级缓存的典型参数

| 层次      | 容量（典型）        | 访问延迟（周期，典型）              | 范围             | 组织               |
| ------- | ------------- | ------------------------ | -------------- | ---------------- |
| L1I（指令） | 32\~64 KB     | 约 4                      | 每核私有           | 8\~16 路组相联       |
| L1D（数据） | 32\~48 KB     | 约 4\~5                   | 每核私有           | 8\~12 路组相联       |
| L2      | 0.5\~2 MB     | 约 12\~16                 | 每核私有（部分设计多核共享） | 8\~16 路          |
| L3（LLC） | 数 MB \~ 数百 MB | 约 40\~70                 | 同一处理器内共享       | 12\~16 路以上，按核心分片 |
| DRAM    | 数 GB \~ TB    | 约 200~~400（约 70~~100 ns） | 系统共享           | \-               |

表中各列：「层次」是缓存级别；「容量」「访问延迟」是数量级的典型值（随微架构变化很大）；「范围」是谁可以访问它；「组织」是相联度。**L1
分为指令缓存和数据缓存**（改进型哈佛结构），见《[冯诺依曼结构](/0340_Hardware_VonNeumann)》。

## 平均访存时间（AMAT）

多级缓存对性能的影响可以用**平均访存时间**计算：

$$ \\text{AMAT} = t\_{L1} + m\_{L1} \\times \\left( t\_{L2} + m\_{L2}
\\times \\left( t\_{L3} + m\_{L3} \\times t\_{\\text{mem}} \\right)
\\right) $$

其中：

  - $\\text{AMAT}$：Average Memory Access Time，平均每次访存耗时
  - $t\_{L1}, t\_{L2}, t\_{L3}$：各级缓存的命中时间（周期或 ns）
  - $t\_{\\text{mem}}$：访问内存的时间
  - $m\_{L1}, m\_{L2}, m\_{L3}$：各级的**局部缺失率**，即"在该级未命中的比例（相对到达该级的访问）"

例如
$t\_{L1}=4$、$m\_{L1}=5%$、$t\_{L2}=14$、$m\_{L2}=20%$、$t\_{L3}=50$、$m\_{L3}=30%$、$t\_{\\text{mem}}=300$
周期：

$$ \\text{AMAT} = 4 + 0.05 \\times \\bigl(14 + 0.2 \\times (50 + 0.3
\\times 300)\\bigr) = 4 + 0.05 \\times 42 = 6.1 \\text{ 周期} $$

可以看到，**即使 L1 缺失率只有 5%，访问内存的巨大延迟也会被层层稀释**；反过来，缺失率稍有上升，AMAT 就明显变大。

## 缓存之间的关系：包含策略

| 策略            | 含义                                       | 特点                                 |
| ------------- | ---------------------------------------- | ---------------------------------- |
| 包含（Inclusive） | 下一级包含上一级的全部内容（L3 包含所有 L1/L2 的数据）         | 一致性查询简单，但浪费容量，L3 替换会使上级缓存失效        |
| 互斥（Exclusive） | 各级之间不重复，上级被替换出来的数据才放到下级（victim cache 方式） | 有效容量大，但维护复杂                        |
| 非包含非互斥（NINE）  | 不强制关系                                    | 灵活，现代许多设计采用，如 Intel 服务器核心的 L3 为非包含 |

表中三列：「策略」是名称，「含义」是规则，「特点」是优缺点。设计会随代际变化（例如 Skylake-SP 起 Intel 服务器的 L3
改为非包含），**有效缓存容量**需要按具体平台判断。

## 三类缺失（3C 模型）

| 类型               | 原因               | 缓解                                                                    |
| ---------------- | ---------------- | --------------------------------------------------------------------- |
| 强制缺失（Compulsory） | 第一次访问，数据从未在缓存中   | 预取                                                                    |
| 容量缺失（Capacity）   | 工作集比缓存大，放不下      | 分块（tiling）、缩小数据类型，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| 冲突缺失（Conflict）   | 多个数据映射到同一组，被相互挤出 | 改变数据布局、避免 2 的幂次步长                                                     |

表中三列：「类型」是缺失种类，「原因」是成因，「缓解」是常见办法。

## 写策略

| 策略                       | 做法                        | 说明                                   |
| ------------------------ | ------------------------- | ------------------------------------ |
| 写回（Write-back）           | 只写缓存，数据被替换时才写回下一级；用"脏位"标记 | 现代 CPU 的主流                           |
| 写直达（Write-through）       | 每次写同时更新缓存和下一级             | 简单，但带宽压力大，常见于 L1 到 L2 的某些设计          |
| 写分配（Write-allocate）      | 写缺失时先把整行读进缓存再写            | 与写回搭配                                |
| 非临时写（Non-temporal store） | 绕过缓存直接写内存                 | 写大块不再读取的数据时，避免污染缓存，如 `_mm_stream_ps` |

表中三列：「策略」是名称，「做法」是流程，「说明」补充使用场景。

## 在系统中查看缓存信息

``` bash
lscpu | grep -i cache          # L1d / L1i / L2 / L3 总容量
lscpu -C                       # 各级缓存的大小、相联度、行大小
getconf -a | grep -i CACHE     # 缓存大小、相联度、行大小（glibc）
cat /sys/devices/system/cpu/cpu0/cache/index*/size     # 每一级的容量
cat /sys/devices/system/cpu/cpu0/cache/index*/shared_cpu_list   # 哪些核心共享该级缓存
lstopo                         # 图形化展示缓存共享关系
```

其中 `shared_cpu_list` 可以看出 L1/L2 是否与超线程兄弟共享，L3
被哪些核心共享，对绑核有指导意义，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》。

## 对软件优化的意义

  - **让工作集适应缓存**：把大循环分块，使每一块的数据能放进 L1/L2，这是矩阵乘等程序最经典的优化。
  - **提高局部性**：按内存顺序访问数组，同一缓存行内的数据一次用完，见《[Cache
    Line](/0369_Hardware_CPU_Cache_Line)》。
  - **避免共享写入**：多个核心写同一缓存行会引发一致性流量，见《[缓存一致性
    MESI](/0370_Hardware_CPU_Cache_Coherence)》。
  - **理解替换行为**：见《[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement)》。
  - **测量**：用性能计数器查看各级缺失率，见《[PMU](/0243_Hardware_PMUs)》。

## 相关文章

  - 内存与带宽见《[Memory](/0004_Hardware_Memory)》《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - 多个 Socket 之间的缓存与内存见《[NUMA](/0158_Hardware_NUMA)》。

## Reference

  - [CPU cache - Wikipedia](https://en.wikipedia.org/wiki/CPU_cache)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
  - [Cache hierarchy -
    Wikipedia](https://en.wikipedia.org/wiki/Cache_hierarchy)
  - [WikiChip: Golden Cove
    cache](https://en.wikichip.org/wiki/intel/microarchitectures/golden_cove)
