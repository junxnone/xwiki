-----

| Title     | Hardware Memory Bandwidth                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:45Z`                               |
| Updated @ | `2026-11-29T11:45:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/373) |

-----

# 内存带宽与延迟

衡量内存性能有两个核心指标：**延迟（Latency）**——一次访问要等多久；**带宽（Bandwidth）**——单位时间能搬运多少数据。它们描述的是不同的瓶颈：**延迟决定"依赖式的访问"有多慢，带宽决定"大批量的访问"有多快**。许多性能问题，本质上是分不清自己的程序卡在哪一个。内存条的参数见《[DDR
与通道](/0372_Hardware_Memory_DDR)》，缓存见《[L1 L2 L3
缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。

## 两个指标的区别

| 指标 | 含义            | 单位   | 典型数量级                                                | 受限场景                   |
| -- | ------------- | ---- | ---------------------------------------------------- | ---------------------- |
| 延迟 | 从发出访问到数据返回的时间 | ns   | 本地 DRAM 约 70~~100 ns；远端 NUMA 节点约 120~~200 ns         | 指针追逐（链表、树）、依赖链、随机访问小数据 |
| 带宽 | 单位时间内持续传输的数据量 | GB/s | 双通道 DDR5 约 70\~90 GB/s；8 通道服务器约 300 GB/s；HBM 可达 TB/s | 大数组的顺序遍历、矩阵向量乘、流式处理    |

表中各列：「指标」是名称，「含义」是定义，「典型数量级」是粗略值，「受限场景」是它成为瓶颈的典型程序。

**一个形象的比喻**：公路的"延迟"是从起点到终点的行车时间，"带宽"是公路的车道数。要运更多货，可以多开几辆车（提高并发），但**单辆车的行驶时间不会因此缩短**。

## 并发度：连接延迟与带宽的桥梁

延迟和带宽并不独立。**Little 定律**描述了稳态下三者的关系：

$$ \\text{Bandwidth} = \\frac{\\text{Outstanding requests} \\times
\\text{Request size}}{\\text{Latency}} $$

其中：

  - $\\text{Bandwidth}$：能够达到的带宽（字节/秒）
  - $\\text{Outstanding
    requests}$：同时在途（已发出、还没返回）的访存请求数，称为**内存级并行度（MLP，Memory-Level
    Parallelism）**
  - $\\text{Request size}$：每个请求的大小，通常是一个缓存行 64 字节
  - $\\text{Latency}$：每次访问的延迟

反过来，要达到某个目标带宽，需要的并发请求数为：

$$ \\text{Outstanding} = \\frac{\\text{Bandwidth} \\times
\\text{Latency}}{\\text{Request size}} $$

**例子**：一个核心想达到 20 GB/s，内存延迟 80 ns，缓存行 64 B：

$$ \\text{Outstanding} = \\frac{20 \\times 10^{9}\\ \\text{B/s} \\times
80 \\times 10^{-9}\\ \\text{s}}{64\\ \\text{B}} = 25 $$

也就是说，**这个核心需要同时有约 25 个缓存行请求在途**。而一个核心的 L1 缺失缓冲（LFB / MSHR）通常只有 10\~16
个，这就是**单线程很难跑满整机内存带宽**的原因——需要多个核心一起访问。

## 为什么顺序访问带宽高，指针追逐延迟高

| 访问模式          | 请求之间的依赖               | MLP | 表现                          |
| ------------- | --------------------- | --- | --------------------------- |
| 顺序遍历数组        | 地址独立，且硬件预取会提前发请求      | 很高  | 接近带宽上限                      |
| 随机访问（地址可提前算出） | 地址互相独立，乱序核心可以同时发出多个请求 | 中等  | 取决于 MLP                     |
| 指针追逐（链表遍历）    | 下一个地址要等当前数据返回才知道      | 1   | 完全受延迟限制，**每次访问耗时 ≈ 一次内存延迟** |

表中四列：「访问模式」是代码特征，「请求之间的依赖」解释能否并行，「MLP」是并发度，「表现」是性能。例如遍历一个链表，每个结点 80
ns，每秒只能处理约 1250 万个结点，与内存带宽毫无关系。

## 负载延迟曲线

延迟并不是常数。**带宽利用率越高，请求在内存控制器里排队越久，延迟越大**：

``` mermaid
flowchart LR
    A["低负载<br/>延迟 ≈ 空闲延迟（如 80 ns）"] --> B["中等负载<br/>排队开始，延迟缓慢上升"]
    B --> C["接近带宽上限<br/>延迟急剧上升（可达空闲的数倍）"]
```

图中：

  - **空闲延迟**是系统几乎没有其他访存时测得的值，是延迟的下限。
  - 随着带宽利用率增加，排队造成的等待越来越明显。
  - 接近峰值带宽时延迟急剧增加，这就是为什么**带宽跑满时，程序整体反而会变得更慢、更不稳定**。

所以测量内存延迟时要说明是**空闲延迟**还是**负载下的延迟**。

## 理论峰值与实测

| 概念       | 说明                                                         |
| -------- | ---------------------------------------------------------- |
| 理论峰值带宽   | 由通道数 × 位宽 × 数据速率计算，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |
| 实测可持续带宽  | 通常是理论值的 70%\~90%，受刷新、行切换、读写混合比例影响                          |
| 读写比例的影响  | 纯读最高；读写混合时要在总线上切换方向，带宽下降                                   |
| NUMA 的影响 | 访问远端节点的带宽和延迟都更差，见《[NUMA](/0158_Hardware_NUMA)》             |

表中两列：「概念」是名称，「说明」是内容。

## 如何测量

``` bash
# STREAM：经典的内存带宽基准，四个简单向量操作（Copy / Scale / Add / Triad）
gcc -O3 -fopenmp -march=native -DSTREAM_ARRAY_SIZE=100000000 stream.c -o stream
OMP_NUM_THREADS=8 ./stream

# Intel Memory Latency Checker：测延迟、带宽、负载延迟
sudo ./mlc --latency_matrix        # 各 NUMA 节点之间的延迟
sudo ./mlc --bandwidth_matrix      # 各节点之间的带宽
sudo ./mlc --loaded_latency        # 负载下的延迟曲线
```

  - **STREAM** 的 Triad 计算 `a[i] = b[i] + s*c[i]`，每个元素读 2 个、写 1
    个，常用来衡量**可持续带宽**。注意数组要远大于缓存，线程绑定要合理。
  - **MLC** 能给出空闲延迟、各 NUMA 节点之间的延迟/带宽矩阵，以及负载延迟曲线。
  - 这两个负载也是路线图中"计算库与负载"部分的内容，会在后续文章中详细介绍。

## 内存受限程序的判断

用计算强度粗略判断程序是计算受限还是内存受限：

$$ I = \\frac{\\text{FLOPs}}{\\text{Bytes moved}} $$

其中：

  - $I$：算术强度（Arithmetic Intensity），单位 FLOP/Byte
  - $\\text{FLOPs}$：程序执行的浮点运算次数
  - $\\text{Bytes moved}$：与主存之间传输的字节数

若 $I$ 比机器的"峰值算力 ÷
内存带宽"小，程序就是**内存受限**，此时提高算力没有用，应当**减少数据搬运、提高缓存复用、使用更小的数据类型**，见《[INT8
与量化](/0353_Hardware_Precision_INT8)》。这是 Roofline 模型的基本思路。大模型推理的"每个 token
要读一遍全部权重"就是典型的内存受限场景，参见《[HBM](/0376_Hardware_Memory_HBM)》。

## 优化方向

| 瓶颈        | 办法                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------- |
| 带宽受限      | 减少数据量（低精度、压缩）、提高缓存复用（分块、融合算子）、使用多通道和更多内存控制器、使用 HBM                                                 |
| 延迟受限      | 提高 MLP（改变数据结构，让多个独立访问同时在途）、软件预取、数组代替链表、数据局部性、使用大页减少 TLB 缺失，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| NUMA 远端访问 | 绑核并就近分配内存，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》                                                 |

表中两列：「瓶颈」是类型，「办法」是常用手段。

## 相关文章

  - 缓存对延迟的影响见《[L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。
  - 虚拟内存引入的额外延迟见《[虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)》。
  - 性能计数器 [PMU](/0243_Hardware_PMUs) 可以统计内存访问和带宽使用。

## Reference

  - [Memory-level parallelism -
    Wikipedia](https://en.wikipedia.org/wiki/Memory-level_parallelism)
  - [STREAM: Sustainable Memory Bandwidth in High Performance
    Computers](https://www.cs.virginia.edu/stream/)
  - [Intel Memory Latency Checker
    (MLC)](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html)
  - [Little's law -
    Wikipedia](https://en.wikipedia.org/wiki/Little%27s_law)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
