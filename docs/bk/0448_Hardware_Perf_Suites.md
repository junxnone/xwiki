-----

| Title     | Hardware Perf Suites                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:36:52Z`                               |
| Updated @ | `2026-11-29T15:36:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/448) |

-----

# 标准基准测试套件

要比较不同机器或验证配置是否正常，需要**标准化、可复现的基准测试（Benchmark）**。不同套件衡量的是系统的**不同侧面**：HPL
衡量峰值浮点，HPCG 和 STREAM 衡量带宽，SPEC CPU 衡量通用整数/浮点，MLPerf 衡量 AI
的训练与推理。本文介绍常见套件的测量对象、关键指标、使用要点，以及**如何正确解读和避免误用**。性能分析的基本方法见《[性能分析总览](/0405_Hardware_Perf)》，内存带宽单项见《[STREAM](/0407_Hardware_Perf_STREAM)》，大模型相关见《[LLM
推理基准](/0449_Hardware_Perf_LLMBench)》。

## 总览

| 套件                        | 测量侧面                         | 典型指标                     | 受限于          |
| ------------------------- | ---------------------------- | ------------------------ | ------------ |
| **HPL（LINPACK）**          | 稠密线性方程组（LU 分解），**浮点峰值**      | GFLOPS / TFLOPS，占理论峰值百分比 | 算力（计算受限）     |
| **HPCG**                  | 稀疏线性方程组（共轭梯度），更接近真实科学计算      | GFLOPS（通常只有 HPL 的 1–5%）  | **内存带宽**     |
| **STREAM**                | 持续内存带宽（Copy/Scale/Add/Triad） | GB/s                     | 内存带宽         |
| **SPEC CPU 2017**         | 通用整数与浮点应用集合                  | SPECrate / SPECspeed 得分  | 综合（含编译器）     |
| **Geekbench / Cinebench** | 日常/渲染负载综合分                   | 单核/多核分数                  | 综合           |
| **fio**                   | 存储 IOPS、带宽、延迟                | IOPS、MB/s、延迟分布           | 存储设备/队列深度    |
| **iperf3 / perftest**     | 网络吞吐与延迟                      | Gbit/s、μs                | 网络           |
| **MLPerf**                | 机器学习训练与推理                    | 达到质量目标的时间、吞吐/延迟          | 综合（系统 + 软件栈） |

表中四列：「套件」，「测量侧面」是它代表的能力，「典型指标」，「受限于」说明主要瓶颈。**没有哪个单一指标能代表整机性能**，要根据负载类型选择。

## HPL 与 HPCG

**HPL（High-Performance LINPACK）** 求解稠密方程组 $Ax=b$，是 TOP500 排名使用的基准。运算量约为：

$$ W \\approx \\frac{2}{3}N^3 + 2N^2 $$

其中：

  - $W$：浮点运算总次数；
  - $N$：矩阵阶数（问题规模），$N$ 越大越接近峰值，但需要的内存是 $8N^2$ 字节（FP64）；
  - 主项 $\\tfrac{2}{3}N^3$ 来自 LU 分解。

得分为 $R\_{\\max} = W/t$（$t$ 是求解时间），**效率 =
$R\_{\\max}/R\_{\\text{peak}}$**，其中 $R\_{\\text{peak}}$ 是理论峰值（核数 × 频率 ×
每周期 FLOP，见《[CPU
频率](/0358_Hardware_CPU_Frequency)》与《[Roofline](/0406_Hardware_Perf_Roofline)》）。

  - HPL 是**计算受限**的，因此能较好地反映 CPU/GPU 的矩阵乘能力，**效率偏低通常指向配置问题**：频率降频（AVX-512
    降频、功耗/散热限制）、内存通道未插满、NUMA 绑核不当、BLAS 库不优化；
  - **HPCG** 使用稀疏矩阵，是**带宽受限**的，结果比 HPL 低一到两个数量级，更能反映许多真实应用的表现；
  - 在 TOP500 之外，**HPL-MxP（混合精度）** 则测试低精度矩阵单元的潜力。

## SPEC CPU

**SPEC CPU 2017** 包含整数（SPECint）和浮点（SPECfp）两类共数十个真实应用，有两种度量：

| 度量            | 含义                       |
| ------------- | ------------------------ |
| **SPECspeed** | 单个任务完成得多快（可使用多线程 OpenMP） |
| **SPECrate**  | 同时运行多个副本的吞吐（体现多核扩展）      |

表中两列：「度量」，「含义」。

要点：

  - 得分**强烈依赖编译器与编译选项**（Base 为保守统一选项，Peak 允许调优），比较时要看**编译器版本、选项、内存配置**；
  - 官方结果需要遵守严格的运行与披露规则；个人测试应注明与官方结果不可比。

## MLPerf

**MLPerf（MLCommons）** 是主流 AI 性能基准：

  - **MLPerf Training**：衡量**训练到达指定精度所需时间**；
  - **MLPerf Inference**：在数据中心与边缘场景下衡量推理，包含
    **Offline（吞吐）**、**Server（带延迟约束的吞吐）**、**SingleStream（单流延迟）**
    等场景；
  - 还有 Client、Tiny、Storage 等分类；
  - 结果代表**整个系统（硬件 + 软件栈 + 优化）**，不是单独的芯片，**要关注参与方的软硬件配置与精度设置**。

## 其他常用小基准

``` bash
# 存储（fio）
fio --name=randread --filename=/dev/nvme0n1 --rw=randread --bs=4k --iodepth=32 --numjobs=4 \
    --direct=1 --runtime=30 --time_based --group_reporting
# 网络（iperf3）
iperf3 -s                       # 服务端
iperf3 -c <server> -P 8 -t 30   # 客户端 8 并行流
# CPU 压测与稳定性
stress-ng --cpu 0 --cpu-method matrixprod --timeout 60s --metrics-brief
# 内存延迟/带宽（Intel MLC）
sudo ./mlc --latency_matrix; sudo ./mlc --bandwidth_matrix
```

说明：

  - `fio` 的关键是 `--direct=1`（绕过页缓存）与合适的 `iodepth`/`numjobs`，见《[存储 I/O
    栈](/0419_Hardware_Storage_IOStack)》；
  - `iperf3` 需要多个并行流才能打满高速链路；
  - `stress-ng`
    常用于**稳定性与散热验证**，见《[功耗与散热实战](/0452_Hardware_Practice_PowerThermal)》；
  - MLC 的 NUMA 延迟/带宽矩阵可见《[NUMA](/0158_Hardware_NUMA)》。

## 正确使用基准的原则

1.  **先明确要回答的问题**：选型？验收？回归检测？调优？不同目的选不同套件；
2.  **控制变量**：固定频率策略、电源模式、内存配置、BIOS 设置、内核/驱动版本、编译器与库版本，并**全部记录**；
3.  **预热与多次重复**：丢弃首次结果，报告中位数与波动（或百分位延迟）；
4.  **理解瓶颈**：用 Roofline 判断结果是接近算力峰值还是带宽峰值；
5.  **别把单项分数当整机性能**：基准测的是特定负载；真实应用要**以真实负载为准**；
6.  **留意热降频**：长时间运行时功耗与温度会改变频率，见《[CPU
    功耗管理](/0415_Hardware_CPU_PowerMgmt)》；
7.  **不要只信厂商的最佳结果**，要复现并查看配置披露。

## 小结

  - 不同基准对应不同瓶颈：**HPL 算力、HPCG/STREAM 带宽、SPEC 综合、fio/iperf 存储网络、MLPerf
    AI**；
  - HPL 效率低常指向**配置问题**；SPEC 结果受**编译器**影响大；MLPerf 是**系统级**结果；
  - **控制变量、预热、重复、记录配置**是可信测试的基础；
  - 选型时如何使用这些数据见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## Reference

  - [TOP500 / HPL](https://www.top500.org/)
  - [HPCG](https://www.hpcg-benchmark.org/)
  - [SPEC CPU 2017](https://www.spec.org/cpu2017/)
  - [MLCommons MLPerf](https://mlcommons.org/benchmarks/)
  - [fio](https://fio.readthedocs.io/)
