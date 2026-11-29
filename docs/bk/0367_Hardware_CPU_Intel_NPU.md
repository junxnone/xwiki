-----

| Title     | Hardware CPU Intel NPU                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:36:58Z`                               |
| Updated @ | `2026-11-29T11:36:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/367) |

-----

# NPU

**NPU（Neural Processing Unit，神经网络处理器）**
是专门为神经网络推理设计的加速单元，**以很低的功耗完成大量矩阵乘加运算**。Intel
从 Meteor Lake（Core Ultra Series 1）起把 NPU 集成进客户端处理器，品牌称 **Intel AI
Boost**，用于在笔记本上持续运行 AI 负载（视频会议的背景虚化与降噪、本地助手、图像处理等）而不占用 CPU 和
GPU、不明显消耗电池。

## 为什么需要 NPU

| 单元  | 特点                                | 适合                   |
| --- | --------------------------------- | -------------------- |
| CPU | 通用、灵活、延迟低；矩阵吞吐有限（可借助 AVX-512、AMX） | 控制逻辑、小模型、预处理后处理      |
| GPU | 并行度高、吞吐大，功耗也较高                    | 大模型、图形、突发的高吞吐推理      |
| NPU | 专用矩阵与向量单元，**每瓦性能最高**，灵活性较低        | **长时间、低功耗**运行的 AI 任务 |

表中三列：「单元」是处理器类型，「特点」是核心特性，「适合」是典型负载。三者互补：NPU
不是为了跑得最快，而是为了**在低功耗下持续运行**。GPU
的介绍见《[GPU 概览](/0218_Hardware_GPU)》《[Intel GPU
概览](/0005_Hardware_GPU_iGPU)》。

## 位置与结构

``` mermaid
flowchart TB
    subgraph SOC["Core Ultra SoC（以 Meteor Lake 为例）"]
        CPU[CPU 核心<br/>P-Core · E-Core]
        GPU[集成显卡 iGPU]
        NPU[NPU<br/>Intel AI Boost]
        MEM[内存控制器 / 共享内存]
    end
    CPU --- MEM
    GPU --- MEM
    NPU --- MEM
```

图中：

  - NPU 与 CPU、iGPU 位于同一颗 SoC 上，**共享系统内存**，没有独立显存，因此模型和数据直接存在系统内存里，不需要经过
    PCIe 拷贝。
  - 内存带宽由三者共享，同时运行多个 AI 任务时会互相影响。

NPU 内部由若干\*\*神经计算引擎（NCE，Neural Compute Engine）\*\*组成，每个引擎包含：

| 部件                  | 作用                        |
| ------------------- | ------------------------- |
| MAC 阵列（DPU）         | 执行大规模的乘加运算，是卷积和矩阵乘的主力     |
| 向量处理单元（SHAVE DSP）   | 处理激活函数、归一化、Softmax 等非矩阵算子 |
| 片上 SRAM（scratchpad） | 存放中间数据，减少对内存的访问           |
| DMA 引擎              | 在内存与片上 SRAM 之间搬运数据        |

表中两列：「部件」是 NCE 内部模块，「作用」是功能。这种"MAC 阵列 + 片上存储 + 数据搬运"的结构是多数 NPU 的共同点。

## 算力的计算

NPU 常用 **TOPS（Tera Operations Per Second，每秒万亿次运算）** 衡量算力：

$$ \\text{TOPS} = \\frac{2 \\times N\_{\\text{MAC}} \\times f}{10^{12}}
$$

其中：

  - $\\text{TOPS}$：每秒万亿次运算（通常指 INT8）
  - $N\_{\\text{MAC}}$：MAC 单元总数，每个 MAC 每周期完成一次乘加
  - $f$：NPU 的工作频率，单位 Hz
  - 因子 $2$：一次乘加算作 2 次运算（1 次乘法 + 1 次加法）

对比不同产品时要注意：**TOPS
只是峰值**，不同厂商按不同精度（INT8、FP16）计算，实际性能还受内存带宽、算子支持、软件栈限制，不能只看
TOPS。

Intel 客户端 NPU 的大致算力（INT8，官方宣传值，随产品略有差异）：

| 产品                  | 代号          | NPU 算力（约）                  |
| ------------------- | ----------- | -------------------------- |
| Core Ultra Series 1 | Meteor Lake | 11 TOPS                    |
| Core Ultra 200S/H   | Arrow Lake  | 13 TOPS（桌面 200S 约 13 TOPS） |
| Core Ultra 200V     | Lunar Lake  | 48 TOPS                    |

表中三列：「产品」是系列，「代号」是产品代号，「NPU 算力」是官方公布的 INT8 峰值数量级。具体型号以 Intel ARK
为准。代号对应关系见《[Intel CPU
代号与产品线](/0365_Hardware_CPU_Intel_Codename)》。

## 软件栈

``` mermaid
flowchart LR
    APP[应用<br/>Python / C++ / Windows ML] --> OV[OpenVINO<br/>设备 NPU]
    OV --> UMD[用户态驱动<br/>Level Zero]
    UMD --> KMD[内核驱动<br/>Windows NPU 驱动 / Linux intel_vpu]
    KMD --> HW[NPU 硬件]
```

图中：

  - 应用通过 **OpenVINO** 把模型编译到 `NPU` 设备（或通过 Windows ML、ONNX Runtime 的
    OpenVINO / DirectML 执行提供者）。
  - 编译后的模型经 **Level Zero** 用户态驱动提交到内核驱动，由内核驱动在 NPU 上调度。
  - Linux 下的内核驱动叫 `intel_vpu`（位于 `accel` 子系统，设备节点通常为
    `/dev/accel/accel0`），需要配套的用户态驱动与固件。

OpenVINO 的介绍见
[OpenVINO](https://junxnone.github.io/aiwiki/#/0185_Tools_OV)。使用示例：

``` python
import openvino as ov

core = ov.Core()
print(core.available_devices)               # 例如 ['CPU', 'GPU', 'NPU']

model = core.read_model("model.xml")
compiled = core.compile_model(model, "NPU")  # 编译到 NPU
result = compiled(input_tensor)
```

## 模型与精度要求

  - NPU 对 **INT8** 和 **FP16** 支持最好，大模型常用 INT4 / INT8 权重压缩，见《[INT8
    与量化](/0353_Hardware_Precision_INT8)》《[FP16 与
    BF16](/0351_Hardware_Precision_FP16BF16)》。
  - 对**算子**和**输入形状**有要求：较早的版本偏好静态形状，较新的软件逐步改善对动态形状的支持，不支持的算子会回退到 CPU
    或编译失败。
  - 模型较大时，**权重放在系统内存里读取**，生成式模型的速度常受内存带宽限制。

## 如何确认 NPU 可用

| 平台       | 方法                                                                |
| -------- | ----------------------------------------------------------------- |
| Windows  | 任务管理器 → 性能，出现 "NPU" 项；设备管理器的"神经处理器"                               |
| Linux    | `ls /dev/accel/`、`lsmod \| grep intel_vpu`、`dmesg \| grep -i vpu` |
| OpenVINO | `core.available_devices` 是否包含 `NPU`                               |

表中两列：「平台」是系统，「方法」是检查途径。显示不到 NPU 时，常见原因是：BIOS 里没有启用、驱动或固件没安装、内核版本过旧。BIOS
设置参见《[BIOS 常用设置](/0344_X_BIOS_Settings)》。

## 与 CPU、GPU 的分工建议

| 任务                | 建议执行单元                             |
| ----------------- | ---------------------------------- |
| 视频会议的背景虚化、降噪、人像追踪 | NPU（持续、低功耗）                        |
| 小型语音识别、唤醒词        | NPU                                |
| 大语言模型推理           | 视模型大小与速度要求：NPU（省电）、GPU（更快）、CPU（兼容） |
| 图像生成、视频处理         | GPU                                |
| 预处理、后处理、不支持的算子    | CPU                                |

表中两列：「任务」是场景，「建议执行单元」是通常的选择。**OpenVINO 的 `AUTO` / `HETERO`
插件可以按设备能力自动分配**，见 [AUTO / HETERO / MULTI
插件调度](https://junxnone.github.io/aiwiki/#/0578_Tools_OV_OPs_PluginScheduling)。

## 相关文章

  - 总览见《[CPU 概览](/0002_Hardware_CPU)》。
  - 其他处理单元见《[GPU 概览](/0218_Hardware_GPU)》。

## Reference

  - [OpenVINO: NPU
    Device](https://docs.openvino.ai/2024/openvino-workflow/running-inference/inference-devices-and-modes/npu-device.html)
  - [Intel NPU Driver (Linux) -
    GitHub](https://github.com/intel/linux-npu-driver)
  - [Neural processing unit -
    Wikipedia](https://en.wikipedia.org/wiki/Neural_processing_unit)
