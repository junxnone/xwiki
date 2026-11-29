-----

| Title     | Hardware Precision MX                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:39:48Z`                               |
| Updated @ | `2026-11-29T13:39:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/428) |

-----

# MX 微缩放格式与 FP4

大模型推理要把权重压缩到 4
位甚至更低，才能装进显存、提高带宽利用，见《[显存与带宽](/0391_Hardware_GPU_Memory)》《[HBM](/0376_Hardware_Memory_HBM)》。普通的
FP8 整个张量共用一个缩放因子，4 位格式的动态范围更窄，一个缩放因子**根本不够用**。因此出现了**块缩放（Block
Scaling）** 的思路：**每一小块（如 32
个元素）共享一个缩放因子**，块内元素用极少的位表示。**MX（Microscaling）格式**
就是行业联盟（OCP）把这一思路标准化的结果，**FP4 / NF4** 则是其中最受关注的 4
位浮点格式。前置知识见《[FP8](/0352_Hardware_Precision_FP8)》《[INT8
与量化](/0353_Hardware_Precision_INT8)》。

## 为什么 4 位需要块缩放

$n$ 位浮点能表示的数值范围有限，且只有很少的几个值：

| 格式            | 位数 | 能表示的非负值（部分）                   | 动态范围                 |
| ------------- | -- | ----------------------------- | -------------------- |
| **FP4（E2M1）** | 4  | 0、0.5、1、1.5、2、3、4、6（共 8 个非负值） | 最大 6，最小非零 0.5        |
| FP8（E4M3）     | 8  | 最大 448                        | 约 $2^{-9} \\sim 448$ |
| INT4（对称）      | 4  | $-7 \\sim 7$（均匀）              | 取决于缩放                |

表中四列：「格式」是名称，「位数」是比特数，「能表示的非负值」是示例，「动态范围」是上下界。FP4（E2M1）只有 1 位符号、2 位指数、1
位尾数，**总共只有 16 个编码值**。

若整个张量只用一个缩放因子 $s$：权重分布里**少数大值（离群值）会撑大 $s$，使大部分小值被量化成
0**，误差很大。**块缩放把每个小块独立缩放，局部适应数据范围**，大幅降低误差，代价是需要额外存储缩放因子。

## MX 格式的结构

OCP **Microscaling（MX）** 规范（2023）把块缩放标准化：

``` mermaid
flowchart LR
    BLK["一个块：32 个元素"] --> SC["共享缩放因子<br/>8 位，E8M0 格式（只有指数，值为 2 的幂）"]
    BLK --> EL["32 个元素<br/>各自用低位宽格式：FP8 / FP6 / FP4 / INT8"]
    SC --> V["元素真实值 = 缩放因子 × 元素值"]
    EL --> V
```

图中：

  - 张量被切成每 **32 个元素**一块，**块内共享一个 8 位的缩放因子**。
  - 缩放因子采用 **E8M0** 格式：只有 8 位指数、没有尾数，所以值总是 **2
    的整数次幂**，乘法只需要移位，**硬件实现很简单**。
  - 块里的每个元素用**低位宽**格式（FP8、FP6、FP4、INT8）保存。
  - 还原：

$$ x\_i = 2^{E} \\times v\_i $$

其中：

  - $x\_i$：第 $i$ 个元素还原后的真实值
  - $E$：块共享的 E8M0 缩放因子所存的指数（整数，范围约 $-127 \\sim 127$）
  - $v\_i$：该元素用低位宽格式存储的值（如 FP4 的 E2M1 值）

### MX 家族

| 格式         | 元素格式             | 元素位数 | 缩放因子        | 平均每元素位数  |
| ---------- | ---------------- | ---- | ----------- | -------- |
| **MXFP8**  | FP8（E4M3 或 E5M2） | 8    | 8 位 / 32 元素 | 8.25     |
| **MXFP6**  | FP6（E3M2 或 E2M3） | 6    | 8 位 / 32 元素 | 6.25     |
| **MXFP4**  | FP4（E2M1）        | 4    | 8 位 / 32 元素 | **4.25** |
| **MXINT8** | INT8             | 8    | 8 位 / 32 元素 | 8.25     |

表中五列：「格式」是名称，「元素格式」是块内元素的类型，「元素位数」是每个元素的位宽，「缩放因子」是共享因子的规格，「平均每元素位数」是摊上缩放因子后的位宽。

平均每元素位数：

$$ b\_{\\text{avg}} = b\_{\\text{elem}} +
\\frac{b\_{\\text{scale}}}{N\_{\\text{block}}} $$

其中：

  - $b\_{\\text{avg}}$：每个元素平均占用的位数
  - $b\_{\\text{elem}}$：元素本身的位宽（FP4 为 4）
  - $b\_{\\text{scale}}$：缩放因子的位宽（8）
  - $N\_{\\text{block}}$：块大小（32）

MXFP4：$4 + 8/32 = 4.25$ 位；相比 FP16（16 位）**压缩约 3.8 倍**，相比 FP8 约 1.9 倍。

## FP4（E2M1）详解

E2M1 格式（1 位符号、2 位指数、1 位尾数，指数偏移 1）能表示的值：

| 编码（指数,尾数） | 数值        |
| --------- | --------- |
| 00,0      | 0         |
| 00,1      | 0.5（非规格化） |
| 01,0      | 1.0       |
| 01,1      | 1.5       |
| 10,0      | 2.0       |
| 10,1      | 3.0       |
| 11,0      | 4.0       |
| 11,1      | 6.0       |

表中两列：「编码（指数,尾数）」是位模式，「数值」是对应的非负值，再加符号位，共 15 个不同数值（±0
重复）。可见**数值不是均匀的**：越小越密，越大越稀，与 INT4
的均匀间隔不同，更适合**接近正态 / 长尾分布**的权重。

## 其他 4 位格式

| 格式                              | 设计思路                                                        | 缩放方式                                           | 使用场景                                                                                            |
| ------------------------------- | ----------------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| **NF4（NormalFloat4）**           | 16 个量化点**按标准正态分布的分位数**选取，使每个量化区间落入的权重数量相同，对**正态分布的权重信息论最优** | 每 **64 个**权重一个 absmax 缩放，**缩放因子本身再量化一次（双重量化）** | **QLoRA**：4 位量化微调大模型，`bitsandbytes` 库，见 [大模型微调](https://junxnone.github.io/aiwiki/#/0410_LM_FT) |
| **INT4（GPTQ / AWQ）**            | 均匀整数量化，用校准数据（二阶信息 / 激活感知）选择最优舍入                             | 每 **128 个**权重（或每通道）一个浮点缩放与零点                   | 权重量化推理，见 [LLM 权重量化](https://junxnone.github.io/aiwiki/#/0706_MO_Quantization_LLM_Weight)        |
| **NVFP4（NVIDIA）**               | FP4（E2M1）元素 + **每 16 个元素一个 FP8（E4M3）缩放因子**，外加张量级 FP32 缩放    | 更小的块（16）+ 更精细的缩放（FP8 而不是仅 2 的幂）                | Blackwell Tensor Core 原生支持，精度比 MXFP4 更好                                                         |
| **llama.cpp 的 Q4\_K / Q4\_0 等** | 4 位整数 + 分层块缩放（超级块里再分子块），CPU / GPU 通用                        | 如 Q4\_K：256 元素超级块，内含 8 个 32 元素子块               | 本地推理，GGUF 格式                                                                                    |

表中四列：「格式」是名称，「设计思路」是原理，「缩放方式」是块大小与缩放因子，「使用场景」是典型应用。**不同格式的块大小与缩放因子精度不同，直接决定了精度与存储开销的取舍**。

## 硬件支持

| 平台                                     | 支持情况（公开资料）                                                                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| NVIDIA Blackwell（B100 / B200 / RTX 50） | Tensor Core 原生支持 **FP4、FP6、MXFP4 / MXFP6 / MXFP8**，以及 **NVFP4**；见《[Tensor Core 与矩阵单元](/0420_Hardware_GPU_NVIDIA_TensorCore)》 |
| AMD Instinct MI350 系列                  | 支持 MXFP4 / MXFP6 等低精度格式                                                                                                      |
| Intel（Gaudi、较新的 GPU / CPU 扩展）          | 路线图与 AVX10.2 等包含对 FP8 及新数据格式的支持，见《[AVX10](/0383_Hardware_SIMD_AVX_AVX10)》                                                    |
| 无原生支持的硬件                               | **只作为存储格式**：权重以 4 位存储，**计算前反量化成 FP16 / BF16**，节省显存与带宽，但计算吞吐不提升                                                               |

表中两列：「平台」是硬件，「支持情况」是内容。**有原生支持**时，Tensor Core 直接以 FP4
计算，算力翻倍；**没有原生支持**时，4
位权重只能节省内存带宽，所以**对带宽受限的解码阶段（每个
token 读全部权重）收益依然显著**，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》。

## 精度与影响

| 方面       | 说明                                                                               |
| -------- | -------------------------------------------------------------------------------- |
| 权重量化（W4） | 对大模型（几十亿参数以上）通常损失较小，**尤其配合块缩放与校准**                                               |
| 激活量化（A4） | 更难：激活有离群值且随输入变化，通常保留 FP8 / FP16                                                  |
| 小模型      | 4 位量化对小模型损失更明显                                                                   |
| 敏感层      | 第一层、最后一层、注意力的 Softmax 等常保留高精度，见《[INT8 与量化](/0353_Hardware_Precision_INT8)》中的混合精度 |
| 评估       | **必须在目标任务上实测**（困惑度、下游指标），不要只看量化误差                                                |

表中两列：「方面」是项目，「说明」是内容。

## 存储开销对比

以 70B 参数的模型权重为例：

| 精度          | 每参数位数 | 权重大小    |
| ----------- | ----- | ------- |
| FP16 / BF16 | 16    | 140 GB  |
| FP8         | 8     | 70 GB   |
| INT8        | 8     | 70 GB   |
| MXFP4       | 4.25  | 约 37 GB |
| NF4（含双重量化）  | 约 4.1 | 约 36 GB |

表中三列：「精度」是格式，「每参数位数」是含缩放因子的平均位数，「权重大小」是 70B 参数的总字节数（不含 KV Cache 和激活）。**4
位格式让 70B 模型能装进一块 48 GB 显存的卡**，而 FP16
需要多卡，见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 在软件中的使用

``` python
# bitsandbytes：NF4 加载大模型（QLoRA 常用）
from transformers import AutoModelForCausalLM, BitsAndBytesConfig
import torch

cfg = BitsAndBytesConfig(load_in_4bit=True,
                         bnb_4bit_quant_type="nf4",
                         bnb_4bit_use_double_quant=True,
                         bnb_4bit_compute_dtype=torch.bfloat16)
model = AutoModelForCausalLM.from_pretrained("model-name", quantization_config=cfg)
```

  - 权重以 4 位存储，**计算时反量化为 BF16**，精度与速度取决于库实现。
  - 想使用硬件原生的 MXFP4 / NVFP4，需要较新的框架与库（如 TensorRT-LLM、较新版本的 PyTorch /
    CUTLASS）与 Blackwell 级硬件。
  - 推理引擎（llama.cpp、vLLM、OpenVINO）有各自的 4 位格式与内核，量化工具见
    [量化工具对比](https://junxnone.github.io/aiwiki/#/0709_MO_Quantization_Tools)。

## Reference

  - [OCP Microscaling Formats (MX) Specification
    v1.0](https://www.opencompute.org/documents/ocp-microscaling-formats-mx-v1-0-spec-final-pdf)
  - [Microscaling Data Formats for Deep Learning (Rouhani et
    al., 2023)](https://arxiv.org/abs/2310.10537)
  - [QLoRA: Efficient Finetuning of Quantized LLMs (Dettmers et
    al., 2023)](https://arxiv.org/abs/2305.14314)
  - [Introducing NVFP4 for Efficient and Accurate Low-Precision
    Inference - NVIDIA
    Blog](https://developer.nvidia.com/blog/introducing-nvfp4-for-efficient-and-accurate-low-precision-inference/)
  - [bitsandbytes -
    GitHub](https://github.com/bitsandbytes-foundation/bitsandbytes)
