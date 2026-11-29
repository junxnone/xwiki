-----

| Title     | Hardware CPU Cache Replacement                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:39Z`                               |
| Updated @ | `2026-11-29T11:45:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/371) |

-----

# 缓存替换策略

缓存容量有限。当一个组（Set）里的所有缓存行都被占满，又要放入一个新的缓存行时，必须**选择一个旧行踢出去**，这就是\*\*缓存替换策略（Replacement
Policy）\*\*要决定的事。直接映射缓存每个地址只有一个固定位置，没有选择的余地；**组相联和全相联缓存才需要替换策略**，映射方式见《[Cache
Memory](/0016_Hardware_CPU_Cache)》。

## 目标

理想的做法是：**踢出"未来最久不会再被使用"的那一行**。这就是 Belady 提出的**最优替换（OPT /
MIN）**，命中率最高。但它需要预知未来，现实中无法实现，只能作为性能评估的上限。实际策略的目标是**用过去的访问历史来逼近它**。

## 常见策略

| 策略                       | 思路                   | 优点           | 缺点                 |
| ------------------------ | -------------------- | ------------ | ------------------ |
| 随机（Random）               | 随机选一行替换              | 实现最简单、没有额外状态 | 平均命中率较低，结果不确定      |
| FIFO                     | 替换最早装入的行             | 简单           | 不看使用情况，常用的行也会被踢    |
| LRU（Least Recently Used） | 替换**最久没有被使用**的行      | 符合时间局部性，命中率好 | 路数越多，维护使用顺序的硬件开销越大 |
| 伪 LRU（Pseudo-LRU）        | 用少量比特近似 LRU          | 开销小，效果接近 LRU | 不精确                |
| RRIP / 动态策略              | 预测每行的"再使用距离"，抗扫描、抗颠簸 | 对大数据扫描更稳健    | 逻辑更复杂              |

表中四列：「策略」是名称，「思路」是原理，「优点」「缺点」是取舍。

## LRU 与它的硬件开销

LRU 需要记录一个组内各行的**使用先后顺序**。对 $W$ 路组相联，精确 LRU 需要区分的顺序有 $W\!$ 种：

$$ \\text{LRU 状态位} \\ge \\lceil \\log\_2 (W\!) \\rceil $$

其中：

  - $W$：相联度（每组的路数）
  - $W\!$：$W$ 条缓存行所有可能的使用顺序个数
  - $\\lceil \\cdot \\rceil$：向上取整，得到最少需要多少个比特来区分这些顺序

例如 $W=4$ 需要 5 位，$W=8$ 需要 16 位（$8\! = 40320$，$\\log\_2 40320 \\approx
15.3$）。路数继续增加，开销增长很快，所以**现代缓存多采用伪 LRU 近似**。

## 树形伪 LRU（Tree-PLRU）

最常见的近似方法：用 $W-1$ 个比特组成一棵**二叉树**，每个节点的 1
位指示"最近访问的是左边还是右边"，替换时沿着"没被访问的那一边"一路走到叶子，找到被替换的行。

``` mermaid
flowchart TB
    R["根节点 b0<br/>0=替换左半 · 1=替换右半"] --> A["左子树 b1<br/>管理路 0、1"]
    R --> B["右子树 b2<br/>管理路 2、3"]
    A --> W0["路 0"]
    A --> W1["路 1"]
    B --> W2["路 2"]
    B --> W3["路 3"]
```

图中：

  - 4 路组相联用 3 个比特（$b\_0, b\_1, b\_2$）组成二叉树；叶子是 4 个缓存行（路 0\~3）。
  - **访问**某一路时，沿路径把沿途节点的比特设成"指向另一边"，表示"另一边更久没用"。
  - **替换**时从根出发，每个节点根据比特选择方向，最终走到的叶子就是**被踢出的行**。
  - 只需要 $W-1$ 位（对比精确 LRU 的 $\\lceil \\log\_2 W\! \\rceil$ 位），对 16 路也只要
    15 位。

## 一个例子：循环访问略大于缓存的数据

假设一个组有 4 路，程序循环访问 5 个映射到同一组的缓存行 A、B、C、D、E：

| 访问序列    | A B C D E A B C D E …                               |
| ------- | --------------------------------------------------- |
| LRU 的行为 | 每次要访问的恰好是"最久没用"的行，刚好被踢掉，**一次命中都没有**（颠簸 / thrashing） |
| 随机替换    | 有一定概率保留将要用到的行，反而能命中一部分                              |

表中两列：「项目」是对比内容，右列是各策略下的结果。这说明 **LRU 并非总是最好**：对**循环扫描略大于缓存的数据**，LRU
最差，随机或 RRIP 之类的策略更好。

## 现代处理器的做法

  - **L1**：常用树形伪 LRU，延迟敏感，逻辑要简单。
  - **L2 / L3**：采用更聪明的自适应策略（如 RRIP 的各种变体、基于采样组"决斗"（set
    dueling）的动态选择），同时抵抗**扫描**（只访问一次的大块数据）和**颠簸**。
  - **具体实现属于厂商细节，通常不公开**，只能通过微基准测试推断。

## 对软件的影响

| 场景             | 影响                  | 做法                                                                                               |
| -------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| 一次性的大数据流（流式读写） | 把有用的数据挤出缓存（缓存污染）    | 使用非临时写（`_mm_stream_*`）、预取提示 `prefetchnta`，见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》 |
| 工作集略大于缓存       | 颠簸，命中率骤降            | 分块（tiling）使工作集小于缓存                                                                               |
| 多个数组步长为 2 的幂次  | 映射到同一组，冲突缺失         | 对数组加填充（padding）改变步长，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》                               |
| 多个程序共享 L3      | 一个"吵闹邻居"挤占缓存，其他程序变慢 | 使用缓存分区技术（见下）                                                                                     |

表中三列：「场景」是情形，「影响」是后果，「做法」是应对。

## 缓存分区（Cache Allocation Technology）

在多租户或实时场景中，可以用硬件支持的**缓存分配技术**限制每个任务可使用的缓存路数：

  - Intel **RDT（Resource Director Technology）** 中的 **CAT（Cache
    Allocation Technology）** 允许把 L3 的若干路分配给指定的任务或核心。
  - Linux 通过 `resctrl` 文件系统配置。

<!-- end list -->

``` bash
mount -t resctrl resctrl /sys/fs/resctrl
mkdir /sys/fs/resctrl/grp0
echo "L3:0=00ff" > /sys/fs/resctrl/grp0/schemata    # 把 L3 的低 8 路分给该组
echo <pid> > /sys/fs/resctrl/grp0/tasks
```

这可以把"吵闹邻居"隔离在有限的缓存范围内，是数据中心常用的手段。需要硬件和内核支持，使用前请确认平台能力。

## 如何观察

``` bash
perf stat -e L1-dcache-load-misses,LLC-load-misses,LLC-loads ./app
```

  - 缺失率突然上升，且工作集接近缓存容量，往往意味着颠簸或冲突。
  - 想看各级缓存的行为，可以用 `valgrind --tool=cachegrind` 做模拟（慢但可重复），或 VTune 的
    Memory Access 分析，见
    [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)。
  - 计数器使用见《[PMU](/0243_Hardware_PMUs)》。

## 相关文章

  - 缓存一致性见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》。
  - 虚拟内存的 TLB 也有类似的替换问题，见《[虚拟内存与
    TLB](/0374_Hardware_Memory_VirtualMemory)》。

## Reference

  - [Cache replacement policies -
    Wikipedia](https://en.wikipedia.org/wiki/Cache_replacement_policies)
  - [High Performance Cache Replacement Using Re-Reference Interval
    Prediction (RRIP)](https://dl.acm.org/doi/10.1145/1815961.1815971)
  - [Intel RDT / CAT - Linux Kernel
    Documentation](https://docs.kernel.org/arch/x86/resctrl.html)
  - [Page replacement algorithm（含 Belady 最优算法）-
    Wikipedia](https://en.wikipedia.org/wiki/Page_replacement_algorithm)
