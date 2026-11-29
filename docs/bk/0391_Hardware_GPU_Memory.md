-----

| Title     | Hardware GPU Memory                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:15Z`                               |
| Updated @ | `2026-11-29T12:03:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/391) |

-----

# 显存与带宽

GPU 有成千上万个计算单元，**能不能把它们喂饱，取决于显存能以多快的速度提供数据**。很多 GPU
程序（尤其是深度学习推理）受限的不是算力，而是**显存带宽**或**显存容量**。本文说明显存的类型、带宽的计算、GPU
内部的存储层次，以及如何估算模型对显存的需求。主存的基础见《[DDR
与通道](/0372_Hardware_Memory_DDR)》，带宽与延迟的通用概念见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## 显存类型

| 类型                         | 典型位宽           | 每引脚速率         | 带宽量级            | 使用场景                                                  |
| -------------------------- | -------------- | ------------- | --------------- | ----------------------------------------------------- |
| GDDR6                      | 128\~384 位     | 14\~20 Gb/s   | 200\~900 GB/s   | 主流消费级显卡                                               |
| GDDR6X                     | 256\~384 位     | 19\~24 Gb/s   | 600\~1000+ GB/s | 高端消费级显卡                                               |
| GDDR7                      | 128\~512 位     | 28\~32+ Gb/s  | 更高              | 新一代消费级显卡                                              |
| HBM2e / HBM3 / HBM3e       | 每堆栈 1024 位，多堆栈 | 3.2\~9.8 Gb/s | 1\~8 TB/s       | 数据中心 GPU / AI 加速器，见《[HBM](/0376_Hardware_Memory_HBM)》 |
| LPDDR5 / 5X / DDR5（共享系统内存） | 64\~256 位      | 6.4\~8.5 Gb/s | 50\~270 GB/s    | 集成显卡、移动 SoC                                           |

表中各列：「类型」是显存种类，「典型位宽」「每引脚速率」决定带宽，「带宽量级」是常见范围，「使用场景」是典型产品。**位宽越大、速率越高，带宽越高**。

## 带宽的计算

$$ BW = \\frac{W\_{\\text{bus}} \\times R}{8} $$

其中：

  - $BW$：显存带宽，单位 GB/s
  - $W\_{\\text{bus}}$：显存总线位宽（bit），由显存颗粒数量决定（每颗 GDDR 通常 32 位）
  - $R$：每引脚数据速率，单位 Gb/s
  - 除以 8：bit 换算成 byte

**例子**：

| 显卡                       | 显存      | 位宽    | 速率         | 计算                      | 带宽           |
| ------------------------ | ------- | ----- | ---------- | ----------------------- | ------------ |
| RTX 4090                 | GDDR6X  | 384 位 | 21 Gb/s    | $384 \\times 21 / 8$    | 约 1008 GB/s  |
| RTX 3060                 | GDDR6   | 192 位 | 15 Gb/s    | $192 \\times 15 / 8$    | 约 360 GB/s   |
| 集成显卡（LPDDR5X-8533，128 位） | LPDDR5X | 128 位 | 8.533 Gb/s | $128 \\times 8.533 / 8$ | 约 136.5 GB/s |

表中各列：「显卡」是产品，「显存」「位宽」「速率」是规格，「计算」是代入公式，「带宽」是理论值。集成显卡的显存带宽与 CPU
**共享**，实际可用更低。实际可达带宽通常是理论值的 80%\~95%。

## GPU 内部的存储层次

``` mermaid
flowchart TB
    R["寄存器 Register<br/>每线程私有 · 最快"] --> S["共享内存 / 本地内存 SLM<br/>块内线程共享 · 软件管理 · 片上"]
    S --> L1["L1 缓存<br/>每个 SM 私有 · 片上"]
    L1 --> L2["L2 缓存<br/>全 GPU 共享 · 片上"]
    L2 --> V["显存 VRAM（全局内存）<br/>GDDR / HBM · 大 · 慢"]
    V --> H["主机内存<br/>经 PCIe 访问 · 最慢"]
```

图中：

  - **寄存器**：每个线程私有，速度最快，数量有限，用完会溢出到本地内存（显存）。
  - **共享内存 / SLM**：一个线程块内所有线程共享，**由程序员显式管理**的片上高速存储，常用于数据复用、线程间通信。Intel
    的对应概念是 SLM，见《[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)》。
  - **L1 / L2 缓存**：自动管理的缓存，L1 每个 SM 一个，L2 全 GPU 共享。
  - **显存（全局内存）**：容量大、带宽高但延迟最高（几百周期），所有线程都能访问。
  - **主机内存**：经 PCIe 访问，速度远低于显存，见《[PCIe 基础](/0342_Hardware_PCIe)》。

| 层次         | 典型容量                  | 典型延迟（周期）   | 作用域   |
| ---------- | --------------------- | ---------- | ----- |
| 寄存器        | 每 SM 数十到数百 KB         | 1          | 单线程   |
| 共享内存 / SLM | 每 SM 数十到上百 KB         | 约 20\~30   | 线程块   |
| L1 缓存      | 与共享内存合用或独立，数十\~百 KB   | 约 30\~40   | SM    |
| L2 缓存      | 数 MB \~ 数十 MB（近年大幅增加） | 约 200      | 全 GPU |
| 显存         | 数 GB \~ 数百 GB         | 约 400\~800 | 全 GPU |

表中各列：「层次」是存储级别，「典型容量」「典型延迟」是数量级（随架构差异很大），「作用域」是谁可见。**优化核心思路：尽量让数据停留在靠上的层次，并让对显存的访问连续**。

## 访存合并

一个 Warp 内的线程同时访存，地址连续时被合并成少量大事务，否则带宽利用率急剧下降，详见《[SIMT
执行模型](/0390_Hardware_GPU_SIMT)》：

``` cuda
// 好：相邻线程访问相邻元素，合并访存
out[i] = in[i] * 2.0f;                        // i = blockIdx.x * blockDim.x + threadIdx.x

// 差：相邻线程步长很大，利用率低
out[i] = in[i * 32] * 2.0f;
```

使用共享内存可以把"不合并"的访问变成"合并"的：先以合并方式把一块数据读进共享内存，再在片上做任意顺序访问（典型例子：矩阵转置）。

## 有效带宽与算术强度

判断程序是计算受限还是带宽受限，用**算术强度**：

$$ I = \\frac{\\text{FLOPs}}{\\text{Bytes}}, \\qquad \\text{平衡点 } I^{\*}
= \\frac{\\text{峰值算力}}{\\text{显存带宽}} $$

其中：

  - $I$：算术强度，每传输 1 字节所做的浮点运算数（FLOP/Byte）
  - $\\text{FLOPs}$：程序的浮点运算量，$\\text{Bytes}$：与显存交换的数据量
  - $I^{\*}$：硬件的平衡点，由峰值算力（FLOPS）与显存带宽（B/s）之比得到

$I \< I^{*}$ 时程序**受限于带宽**，算力用不满；$I \> I^{*}$ 时受限于算力。例如峰值算力 80 TFLOPS、带宽
1 TB/s 的 GPU，$I^{\*} = 80$ FLOP/Byte，**大多数逐元素运算的 $I$ 只有 0.1\~1，远小于
80，必然受限于带宽**。这就是 Roofline 模型的基本思路，也是减少显存访问（算子融合、使用低精度）能显著提速的原因。

## 显存容量：能装下什么

显存装不下就无法运行，常需要估算：

$$ M\_{\\text{total}} \\approx M\_{\\text{weights}} + M\_{\\text{KV}} +
M\_{\\text{activations}} + M\_{\\text{workspace}} $$

其中：

  - $M\_{\\text{weights}}$：模型权重，$= \\text{参数量} \\times \\text{每参数字节数}$
  - $M\_{\\text{KV}}$：大语言模型推理的 KV Cache，随序列长度和批大小增长
  - $M\_{\\text{activations}}$：中间激活值（训练时很大，推理较小）
  - $M\_{\\text{workspace}}$：框架和算子的临时缓冲区，以及显存碎片

权重大小按精度估算：

| 精度          | 每参数字节 | 7B 模型  | 70B 模型 |
| ----------- | ----- | ------ | ------ |
| FP32        | 4     | 28 GB  | 280 GB |
| FP16 / BF16 | 2     | 14 GB  | 140 GB |
| INT8 / FP8  | 1     | 7 GB   | 70 GB  |
| INT4        | 0.5   | 3.5 GB | 35 GB  |

表中各列：「精度」是权重格式，「每参数字节」是存储开销，后两列是不同规模模型的权重大小（不含 KV Cache
与激活）。**用低精度可以把更大的模型装进显存**，见《[FP16 与
BF16](/0351_Hardware_Precision_FP16BF16)》《[FP8](/0352_Hardware_Precision_FP8)》《[INT8
与量化](/0353_Hardware_Precision_INT8)》。训练还需要保存梯度和优化器状态，需求常是权重的 3\~4 倍以上。

## 统一内存与零拷贝

| 技术                        | 说明                                                                                                                                                                   |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 集成显卡共享内存                  | CPU 与 GPU 访问同一块物理内存，可以**零拷贝**，但带宽共享，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》                                                                                     |
| CUDA 统一内存（Unified Memory） | 单一地址空间，数据在 CPU 与 GPU 之间按需迁移，方便但可能有缺页迁移开销                                                                                                                             |
| Intel / SYCL USM          | 统一共享内存（Unified Shared Memory），分为 device、host、shared 三种分配，见 [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、《[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)》 |
| Resizable BAR             | 允许 CPU 一次访问整块显存，减少地址窗口限制，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》                                                                                    |

表中两列：「技术」是名称，「说明」是特点。

## 如何查看显存

``` bash
nvidia-smi --query-gpu=name,memory.total,memory.used,memory.free --format=csv   # NVIDIA，见 nvidia-smi 一文
sudo intel_gpu_top                                                            # Intel GPU 使用情况
```

  - NVIDIA 工具见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》，Intel
    工具见《[GPU
    工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。

## 相关文章

  - 性能指标见《[GPU Metrics](/0280_Hardware_GPU_Metrics)》。
  - 数据中心 GPU 的高带宽内存见《[HBM](/0376_Hardware_Memory_HBM)》。

## Reference

  - [GDDR SDRAM - Wikipedia](https://en.wikipedia.org/wiki/GDDR_SDRAM)
  - [CUDA C++ Best Practices Guide: Memory
    Optimizations](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#memory-optimizations)
  - [Roofline model -
    Wikipedia](https://en.wikipedia.org/wiki/Roofline_model)
  - [LPDDR - Wikipedia](https://en.wikipedia.org/wiki/LPDDR)
