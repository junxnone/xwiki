---
Title | Hardware Perf Benchmarks
-- | --
Created @ | `2026-12-09T10:50:54Z`
Updated @| `2026-12-09T10:58:21Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/751)

---
# 基准进阶：NPB MLPerf 消费级跑分与统计可复现

《[标准基准套件 HPL SPEC MLPerf](/0448_Hardware_Perf_Suites)》给出了基准的全貌。本文在此基础上讲四件事：**NAS Parallel Benchmarks**，**MLPerf 各子项**，**Geekbench 与消费级跑分**怎么读，以及**基准结果的统计与可复现性**。

## NAS Parallel Benchmarks

**NPB**（NASA 开发）是一组来自计算流体力学应用的**并行基准内核**，用来评估并行计算机性能，可用 MPI、OpenMP（也有 CUDA、Fortran/C 版本）运行。

| 基准 | 内容 | 主要考察 |
| -- | -- | -- |
| **EP**（Embarrassingly Parallel） | 独立生成随机数并统计 | 纯计算峰值，几乎无通信 |
| **MG**（Multi-Grid） | 多重网格求解泊松方程 | 内存带宽、短长距离通信 |
| **CG**（Conjugate Gradient） | 稀疏矩阵共轭梯度 | **不规则访存**、通信延迟 |
| **FT**（3D FFT） | 三维快速傅里叶变换 | **全对全通信**、带宽 |
| **IS**（Integer Sort） | 整数桶排序 | 整数性能、随机访存与通信 |
| **LU、SP、BT** | 求解 CFD 方程的**伪应用** | 综合：计算、访存、通信 |
| DC、UA | 数据立方体、非结构化自适应 | 数据密集、不规则 |

表中三列：「基准」「内容」「主要考察」。**问题规模（Class）**：S、W、A、B、C、D、E、F，逐级放大；报告需标注 Class。**使用**：编译对应基准（`make cg CLASS=C NPROCS=16`），运行并读取 Mop/s。**价值**：用**不同特征的内核**探测系统的不同瓶颈——EP 看算力，MG/CG 看带宽与不规则访问，FT/IS 看网络；**局限**：算法年代较久，规模有限，不代表现代 AI 负载；适合作**HPC 平台验收与对比**，配合《[STREAM 带宽测试](/0407_Hardware_Perf_STREAM)》。

## MLPerf 子项详解

**MLPerf**（MLCommons）是 AI 的行业基准，各子套件：

| 套件 | 内容 | 指标 |
| -- | -- | -- |
| **MLPerf Training** | 训练到**目标精度**的时间：图像分类（ResNet-50）、BERT、GPT-3 / Llama 预训练与微调、Stable Diffusion、推荐（DLRM）、检测（RetinaNet）、图神经网络等 | **time-to-train**（最短越好），多节点规模 |
| **MLPerf Inference（Datacenter）** | 服务器推理 | 场景 **Server**（按泊松到达，满足延迟约束下的 QPS）、**Offline**（最大吞吐） |
| **MLPerf Inference（Edge）** | 边缘设备 | 场景 **SingleStream**（单样本延迟）、**MultiStream**、Offline |
| **MLPerf Mobile** | 手机 | 延迟与吞吐 |
| **MLPerf Tiny** | 微控制器 | 超低功耗推理 |
| **MLPerf Client** | PC 端 LLM | 首 token 时间、吞吐 |
| **MLPerf Storage** | 存储 I/O | 支撑训练数据流水线的存储吞吐 |
| **MLPerf Automotive** | 车载 | 感知模型 |
| **MLPerf Power** | 功耗测量规范 | 能效，见《[观测与测量](/0748_Hardware_Tools_Measurement)》 |

表中三列：「套件」「内容」「指标」。**division（赛区）**：**Closed**（模型与指标固定、可严格对比，限定数据类型与量化范围）、**Open**（可改模型与方法，展示创新）。**可用性类别**：Available（可购买）、Preview、RDI（研究/开发/内部）。**推理场景的含义**：**Server** 最贴近线上服务（既要吞吐又要尾延迟）；LLM 项使用 **TTFT**（首 token 时间）与 **TPOT**（每输出 token 时间）约束，见《[LLM 推理基准](/0449_Hardware_Perf_LLMBench)》《[Prefill 与 Decode](/0764_Hardware_AI_Inference_Serving)》。**阅读结果**：只对比**同一版本、同一赛区、同一场景**；看**系统配置**（加速器数量、CPU、网络、软件栈、精度）；**按加速器归一化**（每卡性能）与**总规模**要分清；官方结果经过审计，可信度高于厂商自报。**局限**：基准工作负载与你的业务不同；厂商为基准做专门优化；覆盖的模型有限。**所以用基准做初筛，用自己的负载做决策**，见《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## Geekbench 与消费级跑分解读

**Geekbench**（Primate Labs）：跨平台的 CPU 与 GPU 基准，分单核与多核分数，**以基线机器为 1000 分（版本不同基线不同）**，各版本**分数不可跨版本比较**。

| 项 | 说明 |
| -- | -- |
| 工作负载 | 真实应用类任务：文件压缩、图像处理、HTML 与 PDF 渲染、机器学习推理、光线追踪、物理模拟等；多核测试中任务**很多是弱扩展的**，不是线性并行 |
| GPU 测试 | Compute（OpenCL/Metal/Vulkan/CUDA），**API 不同分数不可比** |
| **多核分数的含义** | 反映**消费者日常多线程**，不是服务器吞吐；核数越多边际收益递减 |
| 其他消费级基准 | **Cinebench**（渲染，纯 CPU 多核）、**3DMark**（图形）、**PCMark**（办公）、**SPECint/SPECfp**（工业，见《[标准基准套件](/0448_Hardware_Perf_Suites)》）、**CrystalDiskMark**（存储）、**AIDA64**（内存与综合）、**AI Benchmark、Geekbench AI** |

表中两列：「项」「说明」。**解读要点**：

1. **看测试条件**：散热、功耗设置（笔记本的「性能模式」）、环境温度会明显影响分数，**短时基准吃 Boost，长时间负载会降频**，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》；
2. **对比同平台同版本**；
3. **别把分数当性能**：分数是**综合的、特定负载**的结果，你的应用可能由内存、IO、网络主导；
4. **警惕优化过的评分**：厂商可能针对常见基准调优（历史上有基准作弊事件）；
5. **价格与功耗**：看**性能/瓦**与**性能/价格**，用稳定的第三方评测（多项基准与长时间测试）。

## 基准结果统计与可复现性

**单次运行没有意义**：系统有噪声（频率、调度、缓存状态、中断、邻居）。方法：

| 做法 | 说明 |
| -- | -- |
| **多次重复** | 至少 5 到 30 次独立运行（每次冷启动或充分预热），报告**中位数与分位数**，不只是平均与最小值；给出**离散度**（标准差、IQR、变异系数） |
| **区间估计** | 用 **bootstrap** 或 t 分布求置信区间，比较两个版本时用**配对检验**（Wilcoxon 或配对 t），判断差异是否**显著**（常见的小于 3% 往往是噪声） |
| **交错顺序** | 运行顺序 A B A B …，而不是 AAAA BBBB，消除时间漂移（温度、后台任务）的影响 |
| **控制环境** | 固定频率与调速策略、关闭不必要的服务、固定 NUMA 与线程绑定、预热、关闭 ASLR 等可选、同一室温，见《[调度 中断亲和 实时性与核隔离](/0730_Hardware_CPU_Scheduling)》 |
| **记录配置** | 硬件（型号、微码、BIOS 设置）、OS 与内核版本、编译器与选项、库版本、命令行、环境变量、输入数据、随机种子，使用脚本自动收集（`lscpu`、`dmidecode`、`uname -a`、`pip freeze`），见《[实验报告与可复现性模板](/0775_Hardware_Lab_Method)》 |
| **预热与稳态** | 丢弃前几次迭代，判断是否进入稳态 |
| **多尺寸与多条件** | 扫描输入规模，避免只在一个点得出结论 |
| **报告不利结果** | 说明退化的场景与异常值的处理 |
| **公开可复现** | 提供代码、数据、一键脚本；容器化环境固定软件栈 |

表中两列：「做法」「说明」。**常见错误**：只报最好成绩（cherry-picking）；热身不足；对比时更改了多个变量；不同机器不同条件下对比；用平均值被异常值扭曲；忽略统计显著性。**加速比与几何平均**：多项基准汇总用**几何平均**（SPEC 的做法），避免个别大数主导；比率要用几何平均而不是算术平均。微基准陷阱见《[微基准的常见陷阱](/0775_Hardware_Lab_Method)》，延迟的统计见《[排队论 Little 定律与尾延迟](/0775_Hardware_Lab_Method)》。

## 相关文章

- 性能分析与基准总览见《[性能分析与基准](/0405_Hardware_Perf)》；实战见《[实战总览](/0411_Hardware_Practice)》。

## Reference

- [NAS Parallel Benchmarks](https://www.nas.nasa.gov/software/npb.html)
- [MLCommons MLPerf](https://mlcommons.org/benchmarks/)
- [Geekbench Documentation](https://www.geekbench.com/doc/)
- Hoefler & Belli, *Scientific Benchmarking of Parallel Computing Systems*, SC 2015

