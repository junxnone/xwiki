-----

| Title     | Hardware GPU Apple                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:47:48Z`                               |
| Updated @ | `2026-11-29T13:47:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/438) |

-----

# Apple GPU

**Apple Silicon（M 系列、A 系列）** 把 CPU、GPU、神经网络引擎（ANE）和内存控制器集成在一颗 SoC 里，GPU
与 CPU **共享同一块统一内存**。这让 Mac 在**本地运行大模型、视频处理、图形创作**上有独特优势：**GPU
能直接使用几十甚至上百 GB 的内存**，没有"显存不足"和"CPU ↔ GPU
拷贝"的问题。同时它的编程接口（Metal）、架构（TBDR）也与 NVIDIA / AMD
很不同。Arm CPU 部分见《[Arm 服务器与 Apple Silicon](/0432_Hardware_CPU_ARM)》，通用 GPU
原理见《[GPU 与 CPU
的区别](/0389_Hardware_GPU_VsCPU)》《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 统一内存架构（UMA）

``` mermaid
flowchart TB
    subgraph SOC["Apple Silicon SoC"]
        CPU["CPU 性能核 + 能效核"]
        GPU["GPU（多个核心）"]
        ANE["神经网络引擎 ANE"]
        MEDIA["媒体引擎：视频编解码、ProRes"]
        SLC["系统级缓存 SLC"]
    end
    CPU --- SLC
    GPU --- SLC
    ANE --- SLC
    MEDIA --- SLC
    SLC --- MEM[("统一内存 LPDDR<br/>封装在 SoC 旁，宽总线高带宽")]
```

图中：

  - **CPU、GPU、ANE、媒体引擎**通过**系统级缓存（SLC）** 访问**同一块物理内存**，没有独立显存。
  - 数据**不需要在 CPU 和 GPU 之间拷贝**：CPU 写好的缓冲区，GPU 直接读（零拷贝），省去独立显卡必须经过 PCIe
    的开销，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》。
  - 内存采用 **LPDDR，位宽很大（M1 的 128 位到 Ultra 的 1024 位）**，**封装在 SoC
    旁边**，所以带宽比普通 PC 的双通道 DDR 高几倍。

| 优势      | 说明                                                                                              |
| ------- | ----------------------------------------------------------------------------------------------- |
| **容量**  | GPU 可用的"显存"= 系统内存，**最高 192 GB（M2 Ultra）**，足以放下 70B 级量化大模型，见《[显存与带宽](/0391_Hardware_GPU_Memory)》 |
| **零拷贝** | CPU 与 GPU 共享缓冲区，没有 PCIe 传输                                                                      |
| **能效**  | 数据搬运少，功耗低                                                                                       |
| **带宽**  | 比同价位 PC 内存高很多                                                                                   |

| 劣势                       | 说明                                                         |
| ------------------------ | ---------------------------------------------------------- |
| **CPU 与 GPU 争用带宽**       | 同一块内存，同时使用互相影响                                             |
| **总带宽低于顶级独显 HBM / GDDR** | 如 M2 Ultra 800 GB/s，低于 H100（3.35 TB/s）和 RTX 4090（约 1 TB/s） |
| **内存不可升级**               | 封装在 SoC 上，购买时就要选足容量                                        |

## 芯片带宽与规格（公开资料，量级）

| 芯片       | GPU 核心数（最高） | 内存带宽            | 最大内存   |
| -------- | ----------- | --------------- | ------ |
| M1       | 8           | 约 68 GB/s       | 16 GB  |
| M1 Max   | 32          | 约 400 GB/s      | 64 GB  |
| M2 Ultra | 76          | 约 800 GB/s      | 192 GB |
| M3 Max   | 40          | 约 300\~400 GB/s | 128 GB |
| M4 Max   | 40          | 约 410\~546 GB/s | 128 GB |

表中四列：「芯片」是型号，「GPU 核心数」「内存带宽」「最大内存」是数量级（以官方规格为准）。**大模型解码阶段受内存带宽限制**：

$$ \\text{tokens/s} \\approx \\frac{BW\_{\\text{mem}}}{\\text{模型字节数}} $$

其中 $BW\_{\\text{mem}}$
是内存带宽，模型字节数是权重大小，见《[HBM](/0376_Hardware_Memory_HBM)》。例如
M2 Ultra（800 GB/s）运行 4 位量化的 70B 模型（约 40 GB）：$800 / 40 = 20$ token/s
的理论上限，与社区实测量级一致。

## GPU 架构特点

### TBDR：基于分块的延迟渲染

Apple GPU 采用 **TBDR（Tile-Based Deferred Rendering）**，与桌面 GPU
的"立即模式渲染（IMR）"不同：

| 对比   | TBDR（Apple、移动 GPU）                                  | IMR（NVIDIA、AMD 桌面） |
| ---- | --------------------------------------------------- | ------------------ |
| 流程   | **先把画面分成小块（tile），逐块处理**；先做隐面消除，再对可见像素着色             | 直接对每个三角形逐个着色并写入帧缓冲 |
| 片上存储 | 每个 tile 的颜色 / 深度保存在**片上高速存储（tile memory）**，处理完才写回内存 | 帧缓冲在显存里，频繁读写       |
| 带宽   | **节省大量内存带宽**，能效高                                    | 需要高带宽              |
| 适合   | 移动端、能效优先                                            | 极致性能               |

表中三列：「对比」是项目，后两列是两种渲染架构。**对通用计算，TBDR 的影响较小**，但片上 tile memory 也被计算着色器使用。

### 其他特点

| 特点                                   | 说明                                                                                                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **动态缓存（Dynamic Caching，M3 / A17 起）** | 硬件动态分配片上寄存器和线程组内存，提高占用率与利用率，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》                                                             |
| **硬件光线追踪与网格着色（M3 起）**                | 图形特性                                                                                                                            |
| **SIMD 组（SIMD-group）**               | Apple 的 warp 等价物，**32 线程**，支持 shuffle、矩阵乘 `simdgroup_matrix`                                                                    |
| **矩阵硬件**                             | GPU 内的矩阵乘加硬件，通过 Metal 的 `simdgroup_matrix` 与 MPS 使用，对应 Tensor Core，见《[Tensor Core 与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》 |
| **FP16 / BF16 / INT8 支持**            | BF16 在较新的芯片与系统版本上支持；**不支持 FP64**（Metal 没有双精度）                                                                                   |
| **GPU 核心数**                          | 每个核心含多个 ALU，不同芯片 7\~80 核                                                                                                        |

表中两列：「特点」是名称，「说明」是内容。

## 软件栈

``` mermaid
flowchart TB
    APP["应用 / 框架：PyTorch · MLX · TensorFlow-Metal · llama.cpp · Core ML 应用"] --> HIGH["高层：MLX · Core ML · Metal Performance Shaders Graph（MPSGraph）"]
    HIGH --> MPS["Metal Performance Shaders（MPS）<br/>优化的矩阵、卷积、归约等内核"]
    MPS --> METAL["Metal：低层图形与计算 API<br/>MSL（Metal Shading Language）"]
    METAL --> HW["Apple GPU"]
    HIGH -.->|"部分算子"| ANE["神经网络引擎 ANE<br/>通过 Core ML 使用"]
```

图中：

  - **Metal** 是 Apple 的低层 GPU API（相当于 CUDA + Vulkan 的合体），用 **MSL（Metal
    Shading Language，基于 C++14）** 写内核。
  - **MPS** 是官方优化库（相当于 cuBLAS / cuDNN）。
  - **PyTorch 的 `mps` 设备**、**MLX** 在其上提供机器学习能力；**Core ML** 可以把模型调度到 CPU
    / GPU / ANE。

### 常用框架

| 框架                      | 特点                                                                      |
| ----------------------- | ----------------------------------------------------------------------- |
| **PyTorch（MPS 后端）**     | `torch.device("mps")`，算子覆盖在逐步扩大，部分算子仍需回退 CPU                            |
| **MLX**（Apple 开源）       | 专为 Apple Silicon 设计的数组框架，**统一内存、懒执行**，API 类似 NumPy / PyTorch，大模型推理与微调常用 |
| **Core ML**             | 部署框架，自动选择 CPU / GPU / **ANE**，面向 App 内集成                                |
| **llama.cpp（Metal 后端）** | 本地推理大语言模型，GGUF 量化格式，见《[MX 微缩放格式与 FP4](/0428_Hardware_Precision_MX)》     |
| **TensorFlow-Metal**    | TensorFlow 的 Metal 插件                                                   |

表中两列：「框架」是名称，「特点」是内容。

``` python
import torch
dev = torch.device("mps" if torch.backends.mps.is_available() else "cpu")
x = torch.randn(4096, 4096, device=dev)
y = x @ x                                    # 在 Apple GPU 上做矩阵乘
torch.mps.synchronize()
```

``` python
# MLX 示例
import mlx.core as mx
a = mx.random.normal((4096, 4096))
b = a @ a
mx.eval(b)                                   # MLX 是懒执行，eval 才触发计算
```

## 神经网络引擎（ANE）

**ANE（Apple Neural Engine）** 是专用的 NPU，**16 核**（M 系列），公开资料标称约 **11\~38
TOPS** 量级（随代际提高）。特点：

  - **只能通过 Core ML** 使用（不能直接编程），只支持部分算子与数据类型（FP16 为主）；
  - **能效极高**，适合在设备上持续运行的小模型（图像分类、语音、文字识别）；
  - 大语言模型常运行在 **GPU** 上（受 ANE 算子与内存带宽限制），也有项目尝试使用 ANE。

与其他 NPU
的对比见《[NPU](/0367_Hardware_CPU_Intel_NPU)》《[专用加速器概览](/0441_Hardware_Accelerator)》。

## 与 NVIDIA 的对比

| 对比项     | Apple GPU（M 系列）                                     | NVIDIA 独显                                                             |
| ------- | --------------------------------------------------- | --------------------------------------------------------------------- |
| 内存模型    | **统一内存**，容量大，零拷贝                                    | 独立显存，需 PCIe 拷贝                                                        |
| 内存带宽    | 68\~800 GB/s                                        | 数百 GB/s \~ 数 TB/s                                                     |
| 峰值算力    | 中等（FP32 M2 Ultra 约 27 TFLOPS，M4 Max 约 18 TFLOPS 量级） | 高（RTX 4090 约 82 TFLOPS，H100 约 67 TFLOPS FP32 / 近千 TFLOPS FP16 Tensor） |
| 能效      | **非常高**                                             | 较低                                                                    |
| 软件生态    | Metal、MLX、MPS：成熟度不及 CUDA，**算子覆盖与优化库较少**             | CUDA 生态最成熟                                                            |
| 训练能力    | 适合小到中等规模的实验与微调                                      | 大规模训练的主流                                                              |
| 推理（大模型） | **容量优势明显**，适合本地部署                                   | 容量受显存限制，但吞吐高                                                          |
| 多卡扩展    | 不支持多 GPU 集群（单机内的 Ultra 是单个大 SoC）                    | NVLink、多机集群，见《[多 GPU 互联与通信](/0421_Hardware_GPU_Interconnect)》         |

表中三列：「对比项」是维度，后两列是 Apple 与 NVIDIA 的特点。数字取自公开资料，以官方规格为准。

## 性能分析与调试

| 工具                                                                 | 用途                           |
| ------------------------------------------------------------------ | ---------------------------- |
| **Xcode Instruments**：Metal System Trace、GPU Counters              | 查看 GPU 内核耗时、占用率、带宽、ALU 利用率   |
| **Xcode GPU Frame Capture / Metal Debugger**                       | 逐帧调试渲染与计算                    |
| `sudo powermetrics --samplers gpu_power,cpu_power,ane_power`       | 命令行查看 CPU / GPU / ANE 的功耗与频率 |
| `asitop`、`macmon`（第三方）                                             | 类似 `htop` 的 Apple Silicon 监控 |
| `sudo powermetrics --samplers gpu_power -i 1000`                   | GPU 利用率与频率                   |
| `sysctl hw.memsize hw.gpu...`、`system_profiler SPDisplaysDataType` | 查看内存、GPU 核心数                 |

表中两列：「工具」是名称，「用途」是功能。其他平台的对应工具见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》《[XPU
Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》。

## 使用建议

| 建议                      | 说明                                                                          |
| ----------------------- | --------------------------------------------------------------------------- |
| **按模型大小选内存配置**          | 模型 + KV Cache + 系统占用都在统一内存里；macOS 默认限制 GPU 可用内存约为总内存的 2/3 \~ 3/4（可调整），要预留余量 |
| **优先使用量化模型**            | 4 / 8 位量化降低内存与带宽需求，见《[INT8 与量化](/0353_Hardware_Precision_INT8)》             |
| **选带宽高的芯片**             | 对解码速度更重要的是**带宽（Max / Ultra）**，而不是 GPU 核心数                                   |
| **使用 MLX / Metal 原生后端** | 比通用后端的优化更好                                                                  |
| **注意散热**                | 笔记本持续负载会降频，见《[散热与热设计](/0426_Hardware_Board_Thermal)》                        |
| **算子回退**                | PyTorch MPS 遇到未实现的算子会回退到 CPU，可设置 `PYTORCH_ENABLE_MPS_FALLBACK=1`            |

表中两列：「建议」是做法，「说明」是内容。

## Reference

  - [Apple silicon -
    Wikipedia](https://en.wikipedia.org/wiki/Apple_silicon)
  - [Metal - Apple Developer](https://developer.apple.com/metal/)
  - [MLX - GitHub](https://github.com/ml-explore/mlx)
  - [Accelerated PyTorch training on Mac -
    PyTorch](https://pytorch.org/docs/stable/notes/mps.html)
  - [Tile-based deferred rendering -
    Wikipedia](https://en.wikipedia.org/wiki/Tiled_rendering)
