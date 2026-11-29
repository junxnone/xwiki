-----

| Title     | Hardware Perf STREAM                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:16:27Z`                               |
| Updated @ | `2026-11-29T12:16:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/407) |

-----

# STREAM 带宽测试

**STREAM** 是测量**可持续内存带宽**的行业标准基准程序，由 John McCalpin
编写。它只用四个极简单的向量运算（Copy、Scale、Add、Triad），刻意让**计算量很小、访存量很大**，因此测得的速度几乎只反映内存系统（内存控制器、通道、DRAM）能够持续提供的带宽。它既是评估内存配置的常用工具，也是画
Roofline
模型时测量带宽屋顶的标准方法。带宽的概念见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》《[DDR
与通道](/0372_Hardware_Memory_DDR)》，Roofline 见《[Roofline
模型](/0406_Hardware_Perf_Roofline)》。

## 四个测试内核

| 内核        | 操作（每个元素）                 | 每元素传输的字节数（`double`，8 字节） | 每元素浮点运算 |
| --------- | ------------------------ | ------------------------ | ------- |
| **Copy**  | `a[i] = b[i]`            | 16（读 1 + 写 1）            | 0       |
| **Scale** | `a[i] = q * b[i]`        | 16                       | 1       |
| **Add**   | `a[i] = b[i] + c[i]`     | 24（读 2 + 写 1）            | 1       |
| **Triad** | `a[i] = b[i] + q * c[i]` | 24                       | 2       |

表中四列：「内核」是名称，「操作」是核心语句，「每元素传输的字节数」是 STREAM **计入**的数据量，「每元素浮点运算」是计算量。其中
**Triad**（三元组）最接近真实科学计算中常见的"乘加"访问模式，所以报告带宽时常引用它。

带宽的计算：

$$ BW = \\frac{n\_{\\text{arrays}} \\times \\text{sizeof(double)}
\\times N}{t} $$

其中：

  - $BW$：测得的带宽，单位 GB/s
  - $n\_{\\text{arrays}}$：该内核涉及的数组访问次数，Copy / Scale 为 2（读一个、写一个），Add /
    Triad 为 3（读两个、写一个）
  - $\\text{sizeof(double)}$：每个元素 8 字节
  - $N$：数组元素个数
  - $t$：该内核的运行时间

例如 Triad：$N = 10^8$，耗时 0.06 s：$3 \\times 8 \\times 10^8 / 0.06 = 40\\
\\text{GB/s}$。

**注意**：STREAM 的"写"按 1 次计入，但硬件在写入时常常要先把整个缓存行读进缓存再改写（写分配，见《[L1 L2 L3
缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》），实际 DRAM 流量比 STREAM
报告的更多，所以**实际的 DRAM 利用率比数字显示的更高**。使用非临时写（streaming stores）可以避免这一额外读取。

## 数组大小：最重要的参数

STREAM
要测的是**内存**带宽，而不是缓存带宽。因此**每个数组都必须远大于最后一级缓存（L3）**，否则数据会驻留在缓存里，测得的是缓存速度。官方规则：

$$ N \\times \\text{sizeof(double)} ;\\ge; 4 \\times \\text{LLC 总容量} $$

其中：

  - $N \\times \\text{sizeof(double)}$：**每个数组**的字节数
  - $\\text{LLC 总容量}$：所有参与测试的核心共享的末级缓存总和（多路服务器要把各 Socket 的 L3 相加）

例如 L3 为 36 MB 的 CPU：每个数组至少 144 MB，即 $N \\ge 1.8 \\times 10^{7}$ 个
`double`。多路服务器 L3 很大（每路上百 MB），**默认的 $10^7$ 个元素（80 MB）不够，需要增大
`STREAM_ARRAY_SIZE`**。

## 编译与运行

``` bash
# 获取源码
wget https://www.cs.virginia.edu/stream/FTP/Code/stream.c

# 编译（GCC）：开启优化、OpenMP、本机指令集，设定数组大小
gcc -O3 -march=native -fopenmp \
    -DSTREAM_ARRAY_SIZE=200000000 -DNTIMES=20 \
    -mcmodel=medium stream.c -o stream

# 运行，指定线程数与绑核
export OMP_NUM_THREADS=16
export OMP_PROC_BIND=spread       # 线程分散到不同核心 / 内存通道
export OMP_PLACES=cores
./stream
```

| 选项                      | 作用                                                                            |
| ----------------------- | ----------------------------------------------------------------------------- |
| `-O3 -march=native`     | 允许编译器向量化，生成高效的访存指令，见《[自动向量化](/0387_Hardware_SIMD_AutoVec)》                    |
| `-fopenmp`              | 启用多线程，**单线程通常无法用满整机带宽**，原因见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》的内存级并行 |
| `-DSTREAM_ARRAY_SIZE=N` | 数组元素数，要满足上面的大小规则                                                              |
| `-DNTIMES=N`            | 重复次数，报告**最佳**一次的结果（排除干扰）                                                      |
| `-mcmodel=medium`       | 静态数组超过 2 GB 时必须使用，否则链接失败                                                      |

表中两列：「选项」是写法，「作用」是功能。

### 输出示例

    -------------------------------------------------------------
    Function    Best Rate MB/s  Avg time     Min time     Max time
    Copy:           82345.1     0.039452     0.038862     0.041003
    Scale:          81890.7     0.039710     0.039077     0.041559
    Add:            89012.3     0.054013     0.053927     0.054287
    Triad:          88790.6     0.054200     0.054063     0.054500
    -------------------------------------------------------------

读法：

  - `Best Rate MB/s` 是最佳速率，**通常以 Triad（或 Add）作为"内存带宽"的代表值**，这里约 88.8
    GB/s（注意单位是 MB/s，1000 进位）。
  - 四项接近说明测试稳定；Copy / Scale 略低、Add / Triad 略高是常见现象（访存流数不同）。
  - 与理论带宽对比：例如双通道 DDR5-5600 理论 $2 \\times 8 \\times 5600 = 89.6$ GB/s，实测
    88 GB/s 约 98%——**一般实测可达理论的 70%\~90%**，具体见下一节。

## 如何判断结果是否正常

| 对比        | 计算                                                               | 解读                                                  |
| --------- | ---------------------------------------------------------------- | --------------------------------------------------- |
| 与理论峰值比    | $BW\_{\\text{STREAM}} ,/, (N\_{\\text{ch}} \\times 8 \\times R)$ | 低于 60% 往往有问题：未插满通道、XMP 未开、线程数不足、NUMA 放置不当           |
| 与内存配置比    | 通道数、频率                                                           | 单通道只有双通道的一半，见《[DDR 与通道](/0372_Hardware_Memory_DDR)》 |
| 随线程数的扩展曲线 | 线程数 1、2、4、……的带宽                                                  | 一般在核心数的一部分就饱和；继续增加线程反而下降，说明已触及内存带宽极限                |
| 多路服务器     | 每个 NUMA 节点单独测，再整机测                                               | 整机带宽应接近各节点之和，见《[NUMA](/0158_Hardware_NUMA)》         |

表中三列：「对比」是方法，「计算」是公式，「解读」是判断标准。

## 影响结果的因素

| 因素     | 影响                           | 做法                                                                                      |
| ------ | ---------------------------- | --------------------------------------------------------------------------------------- |
| 线程数与绑核 | 太少用不满带宽；线程集中在少数核心导致只用部分内存控制器 | 用 `OMP_PROC_BIND` / `taskset` / `numactl` 分散绑定，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》 |
| NUMA   | 数据放在远端节点，带宽和延迟下降             | **first-touch**：由将来使用数据的线程初始化数组；或 `numactl --localalloc`                                |
| 内存配置   | 通道数、频率、是否开启 XMP / EXPO       | 见《[DDR 与通道](/0372_Hardware_Memory_DDR)》《[BIOS 常用设置](/0344_X_BIOS_Settings)》             |
| 页大小    | 4 KB 页下 TLB 缺失增多，略降带宽        | 使用大页，见《[大页](/0375_Hardware_Memory_HugePage)》                                            |
| 非临时写   | 写分配会增加读流量，使报告值偏低             | 用 `-qopt-streaming-stores=always`（Intel 编译器）或手写 `_mm_stream_*`，结果会明显升高                  |
| 频率与功耗  | 低功耗模式下内存控制器降频                | 固定性能策略，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》                                      |
| 其他程序干扰 | 后台任务占带宽                      | 在空闲系统上测，重复多次取最佳                                                                         |

表中三列：「因素」是变量，「影响」是效果，「做法」是处理方式。

### NUMA 下的 first-touch

``` c
// 由并行区域初始化数组：每个线程"第一次触碰"的页，分配在该线程所在的 NUMA 节点
#pragma omp parallel for
for (size_t j = 0; j < STREAM_ARRAY_SIZE; j++) {
    a[j] = 1.0; b[j] = 2.0; c[j] = 0.0;
}
```

STREAM 源码里已经这样初始化。如果由单线程初始化，所有页会分配在同一个节点上，后面多线程访问时远端访问比例高，带宽下降。

## 其他带宽测试

| 工具                                    | 特点                                                                                                 |
| ------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **Intel MLC**（Memory Latency Checker） | 同时测延迟、带宽、负载延迟，以及各 NUMA 节点之间的矩阵                                                                     |
| **BabelStream**                       | STREAM 的多后端版本，支持 OpenMP、CUDA、HIP、SYCL、Kokkos，**可测 GPU 显存带宽**，见《[显存与带宽](/0391_Hardware_GPU_Memory)》 |
| `sysbench memory`                     | 简单易用，但不如 STREAM 严谨                                                                                 |
| `tinymembench`                        | 同时包含带宽与延迟测试                                                                                        |
| `perf` / PCM 的内存带宽事件                  | 测量**应用**的实际带宽（而非机器上限），见《[PMUs](/0243_Hardware_PMUs)》                                               |

表中两列：「工具」是名称，「特点」是用途。

## 应用：Roofline 里的带宽屋顶

测得 STREAM Triad 的带宽后，把它作为 Roofline 模型的**带宽屋顶**：

$$ P\_{\\text{bandwidth-bound}} = I \\times BW\_{\\text{STREAM}} $$

其中 $I$ 是算术强度，$BW\_{\\text{STREAM}}$
是实测带宽。**用实测值而不是理论值**，因为理论峰值几乎达不到。例如实测
85 GB/s，SAXPY（$I = 0.167$）的性能上限约 14 GFLOPS。详见《[Roofline
模型](/0406_Hardware_Perf_Roofline)》。

## Reference

  - [STREAM: Sustainable Memory Bandwidth in High Performance
    Computers](https://www.cs.virginia.edu/stream/)
  - [STREAM Benchmark Reference
    Information](https://www.cs.virginia.edu/stream/ref.html)
  - [BabelStream - GitHub](https://github.com/UoB-HPC/BabelStream)
  - [Intel Memory Latency
    Checker](https://www.intel.com/content/www/us/en/developer/articles/tool/intelr-memory-latency-checker.html)
