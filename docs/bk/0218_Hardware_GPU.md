-----

| Title     | Hardware GPU                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-03-08T13:37:09Z`                               |
| Updated @ | `2026-11-29T12:03:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/218) |

-----

# GPU

**GPU（Graphics Processing Unit，图形处理器）**
最初专门用于图形渲染，如今已经是深度学习、科学计算和数据处理的核心加速器。它用**大量简单的计算单元并行处理海量数据**，追求的是吞吐而不是单任务延迟。

  - Execution Resources 运算资源
  - Fixed Functions 固定函数的计算单元(例如图形计算中的光线追踪)
  - Caches and Memory

![image](media/46650ea10929900a3507f22ee4466915011a8f37.png)

## 主要组成

| 组成                        | 作用                               | 对应概念                                                                                          |
| ------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------- |
| 运算资源（Execution Resources） | 执行通用计算和着色器程序的大量并行计算单元            | NVIDIA 的 CUDA Core / Tensor Core；Intel 的向量引擎 / XMX，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》 |
| 固定函数单元（Fixed Functions）   | 为图形管线专门设计的硬件：光栅化、纹理采样、光线追踪、视频编解码 | RT Core、纹理单元、媒体引擎                                                                             |
| 缓存与内存（Caches and Memory）  | 供给数据的存储层次：寄存器、共享内存、L1/L2 缓存、显存   | 见《[显存与带宽](/0391_Hardware_GPU_Memory)》                                                         |
| 调度与控制                     | 把线程分组调度、隐藏延迟                     | Warp 调度器，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》                                              |
| 互联与接口                     | 与 CPU、其他 GPU 通信                  | PCIe、NVLink，见《[PCIe 基础](/0342_Hardware_PCIe)》                                                 |

表中三列：「组成」是模块，「作用」是功能，「对应概念」是具体实现或链接。

## 独立 GPU 与集成 GPU

| 对比项  | 独立 GPU（dGPU）                                       | 集成 GPU（iGPU）                                           |
| ---- | -------------------------------------------------- | ------------------------------------------------------ |
| 形态   | 单独的板卡，通过 PCIe 连接                                   | 集成在 CPU / SoC 内                                        |
| 显存   | 自己的 GDDR / HBM，带宽高                                 | 与 CPU 共享系统内存，带宽低                                       |
| 算力   | 高                                                  | 中低                                                     |
| 功耗   | 高（几十到几百瓦）                                          | 低                                                      |
| 数据传输 | 需要经 PCIe 拷贝                                        | 可以零拷贝                                                  |
| 典型产品 | NVIDIA GeForce / RTX、AMD Radeon、Intel Arc、数据中心 GPU | Intel Core 内显（UHD / Iris Xe / Arc iGPU）、AMD APU、手机 SoC |

表中三列：「对比项」是维度，后两列是 dGPU 与 iGPU 的对比。详见《[GPU 与 CPU
的区别](/0389_Hardware_GPU_VsCPU)》《[Intel GPU
概览](/0005_Hardware_GPU_iGPU)》。

## 从图形到通用计算

  - **图形管线**：顶点处理 → 光栅化 → 片段着色 → 输出，每一步对大量顶点/像素做相同的运算，天然适合并行。
  - **GPGPU（General Purpose GPU）**：2006 年前后 CUDA 推出，GPU 开始用于通用计算；之后
    OpenCL、SYCL、Vulkan Compute 等也提供了通用计算接口。
  - **AI 时代**：深度学习中的矩阵乘和卷积是高度并行的运算，GPU 加入了专用的矩阵单元（Tensor
    Core、XMX），算力大幅提升。

## 知识地图

| 主题                 | 文章                                                                                                                                                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GPU 的整体特点与 CPU 的对比 | [GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)                                                                                                                                                                          |
| 线程执行模型             | [SIMT 执行模型](/0390_Hardware_GPU_SIMT)                                                                                                                                                                               |
| 显存类型、带宽、容量估算       | [显存与带宽](/0391_Hardware_GPU_Memory)、[HBM](/0376_Hardware_Memory_HBM)                                                                                                                                                |
| 性能指标与峰值计算          | [GPU Metrics](/0280_Hardware_GPU_Metrics)                                                                                                                                                                          |
| NVIDIA             | [NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)、[CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)、[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)                                                                                    |
| Intel              | [Intel GPU 概览](/0005_Hardware_GPU_iGPU)、[Intel GPU 架构](/0225_Hardware_GPU_iGPU_Arch)、[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)、[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)、[驱动](/0244_Hardware_GPU_iGPU_Drivers) |
| 跨平台计算              | [Vulkan Compute](/0396_Hardware_GPU_Vulkan)、[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)                                                    |
| 监控工具               | [GPU 工具概览](/0153_Hardware_GPU_iGPU_Tools)                                                                                                                                                                          |

表中两列：「主题」是内容方向，「文章」是对应的链接。

## TODO

  - [ ] [GPU History](https://github.com/junxnone/tl/issues/5)
