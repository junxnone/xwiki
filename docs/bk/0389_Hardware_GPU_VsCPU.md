-----

| Title     | Hardware GPU VsCPU                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:06Z`                               |
| Updated @ | `2026-11-29T12:03:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/389) |

-----

# GPU 与 CPU 的区别

**CPU 和 GPU 是两种不同设计目标的处理器：CPU 追求"单个任务尽快完成"（低延迟），GPU
追求"在单位时间内完成尽可能多的任务"（高吞吐）。**
理解这一点，就能明白为什么同样的程序放到 GPU 上可能快几十倍，也可能反而更慢。GPU
的基本组成见《[GPU](/0218_Hardware_GPU)》，CPU
的微架构见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。

## 设计哲学：延迟 vs 吞吐

``` mermaid
flowchart LR
    subgraph CPU["CPU：少量强大的核心"]
        direction TB
        C1["复杂控制逻辑<br/>分支预测 · 乱序执行"]
        C2["大缓存<br/>用缓存隐藏内存延迟"]
        C3["少量核心（数个到上百个）<br/>每核性能高"]
    end
    subgraph GPU["GPU：大量简单的核心"]
        direction TB
        G1["简单控制逻辑<br/>顺序执行为主"]
        G2["小缓存 + 大量线程<br/>用线程切换隐藏内存延迟"]
        G3["数千个计算单元<br/>每个单元较简单"]
    end
```

图中：

  - **CPU** 把大部分晶体管用于**控制逻辑和缓存**：分支预测、乱序执行、多级大缓存，让**单个线程**尽快跑完，减少等待。
  - **GPU**
    把大部分晶体管用于**计算单元**：每个单元很简单，控制逻辑被很多单元共享，靠**同时调度成千上万个线程**，在某些线程等待内存时切换去执行另一些线程，来隐藏延迟。
  - 两种策略对应两个目标：CPU 优化**延迟（latency）**，GPU 优化**吞吐（throughput）**。

## 对比

| 对比项  | CPU                          | GPU                                                        |
| ---- | ---------------------------- | ---------------------------------------------------------- |
| 设计目标 | 低延迟，擅长复杂串行逻辑                 | 高吞吐，擅长大规模数据并行                                              |
| 核心数量 | 数个到上百个                       | 数千到上万个（"核心"是简单的计算通道）                                       |
| 单核频率 | 高（3\~6 GHz）                  | 较低（1\~2.5 GHz）                                             |
| 控制逻辑 | 复杂：分支预测、乱序、推测执行              | 简单：多个通道共用指令流，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》       |
| 缓存   | 大（每核 MB 级，多级）                | 小，主要靠大量线程隐藏延迟                                              |
| 内存带宽 | 约 50\~400 GB/s               | 约 300 GB/s \~ 数 TB/s，见《[显存与带宽](/0391_Hardware_GPU_Memory)》 |
| 内存容量 | 大（可扩展到 TB 级）                 | 较小（数 GB \~ 数百 GB），不易扩展                                     |
| 线程切换 | 开销大（操作系统调度）                  | 开销极低（硬件调度，每周期可切换）                                          |
| 擅长   | 分支多、串行依赖、控制流复杂的程序，操作系统、数据库事务 | 矩阵运算、图像处理、深度学习、科学计算、渲染                                     |
| 不擅长  | 超大规模数据并行                     | 不规则分支、串行逻辑、小数据量                                            |

表中三列：「对比项」是维度，后两列是 CPU 和 GPU 的特征。核心数是数量级，**GPU 的"核心"远不如 CPU
核心强**，不能直接按个数比较。

## 峰值性能的数量级

以浮点吞吐为例（FP32，近似数量级）：

| 处理器             | FP32 峰值                                 | 内存带宽             | 说明                                                            |
| --------------- | --------------------------------------- | ---------------- | ------------------------------------------------------------- |
| 桌面 CPU（8\~16 核） | 约 0.5\~2 TFLOPS                         | 约 50\~100 GB/s   | AVX2/AVX-512，见《[AVX2 与 FMA](/0381_Hardware_SIMD_AVX_AVX2FMA)》 |
| 服务器 CPU（几十核）    | 约 2\~8 TFLOPS                           | 约 300\~500 GB/s  | 多通道内存                                                         |
| 消费级 GPU         | 约 10\~80 TFLOPS                         | 约 300\~1000 GB/s | GDDR6/6X                                                      |
| 数据中心 GPU        | 约 60\~100+ TFLOPS（含 Tensor Core 的低精度更高） | 约 2\~8 TB/s      | HBM，见《[HBM](/0376_Hardware_Memory_HBM)》                       |

表中四列：「处理器」是类型，「FP32 峰值」「内存带宽」是数量级，「说明」是补充。可见 GPU 的**算力和带宽都比 CPU
高一个数量级**；这些是理论峰值，实际程序达不到。

## 一个重要代价：数据传输

独立 GPU 通过 **PCIe** 与 CPU 通信，数据要在主机内存与显存之间拷贝，这是最容易被忽视的开销：

$$ T\_{\\text{GPU}} = T\_{H \\to D} + T\_{\\text{kernel}} + T\_{D \\to
H}, \\qquad T\_{H \\to D} = \\frac{S}{BW\_{\\text{PCIe}}} $$

其中：

  - $T\_{\\text{GPU}}$：使用 GPU 完成一次任务的总时间
  - $T\_{H\\to D}$、$T\_{D\\to H}$：把数据从主机拷到显存、再拷回主机的时间
  - $T\_{\\text{kernel}}$：GPU 上计算本身的时间
  - $S$：传输的数据量（字节）
  - $BW\_{\\text{PCIe}}$：PCIe 带宽，Gen4 x16 约 25\~28 GB/s 的实测量级，见《[PCIe
    基础](/0342_Hardware_PCIe)》

只有在 $T\_{\\text{kernel}}$ 节省的时间**大于**传输开销时，GPU 才划算。例如对 1 GB
数据做一次简单的加法，CPU 需要 \~20 ms（读写内存），GPU 计算本身只要 \~1
ms，但传输要 $1,\\text{GB} / 25,\\text{GB/s} = 40$ ms，**总时间反而更长**。

所以：**计算强度（每传输 1 字节做多少运算）要足够高，或者数据长期留在 GPU 上、多次复用**，才值得用
GPU。深度学习把模型和数据批量放在显存里反复计算，正是这个原因。

## 什么时候该用 GPU

| 条件       | 说明                                                                   |
| -------- | -------------------------------------------------------------------- |
| 数据并行度高   | 大量元素做**相同**的运算（矩阵、图像像素、粒子）                                           |
| 计算密度高    | 每个数据元素对应较多运算，**算术强度**高，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》 |
| 控制流规整    | 分支少，线程走的路径一致，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》                 |
| 数据可以留在显存 | 避免来回传输                                                               |
| 规模足够大    | 小问题不足以让成千上万的线程"吃饱"，启动和同步开销占主导                                        |

表中两列：「条件」是前提，「说明」是含义。反之，**大量分支、串行依赖、频繁的小块 CPU–GPU 交互**的任务，更适合留在 CPU 上。

## 集成显卡的特殊性

**集成显卡（iGPU）** 与 CPU 在同一颗 SoC 上，**共享系统内存**：

  - 没有 PCIe 拷贝，CPU 和 GPU 可以访问同一块内存（零拷贝），传输开销大幅降低。
  - 但带宽是和 CPU **共享**的，比独立 GPU 的显存带宽低得多。
  - 适合中等规模的并行计算和低功耗场景，见《[Intel GPU 概览](/0005_Hardware_GPU_iGPU)》《[Intel
    iGPU](/0317_Hardware_GPU_iGPU_iGPU)》。

## CPU 与 GPU 如何协作

典型的异构程序结构：

``` mermaid
sequenceDiagram
    participant H as CPU（主机）
    participant D as GPU（设备）
    H->>H: 准备数据
    H->>D: 1. 拷贝输入到显存
    H->>D: 2. 启动内核（异步）
    D->>D: 并行计算
    H->>H: 可以同时做其他工作
    D-->>H: 3. 拷贝结果回主机
    H->>H: 使用结果
```

图中：

  - **主机（CPU）** 负责控制流、数据准备和任务调度；**设备（GPU）** 执行大规模并行的"内核（kernel）"。
  - 内核启动是**异步**的，CPU 提交后可以继续做别的事情，实现 CPU 与 GPU 重叠执行。
  - 具体编程模型见《[CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》《[Level
    Zero](/0395_Hardware_GPU_iGPU_LevelZero)》《[Vulkan
    Compute](/0396_Hardware_GPU_Vulkan)》，以及
    [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)。

## 相关文章

  - GPU 性能指标见《[GPU Metrics](/0280_Hardware_GPU_Metrics)》。
  - CPU 并行见《[多核与多路](/0363_Hardware_CPU_MultiCore)》。

## Reference

  - [Graphics processing unit -
    Wikipedia](https://en.wikipedia.org/wiki/Graphics_processing_unit)
  - [General-purpose computing on graphics processing units -
    Wikipedia](https://en.wikipedia.org/wiki/General-purpose_computing_on_graphics_processing_units)
  - [CUDA C++ Programming Guide -
    NVIDIA](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - Hennessy & Patterson, *Computer Architecture: A Quantitative
    Approach*, Chapter 4
