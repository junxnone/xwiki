-----

| Title     | Hardware Memory HBM                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:57Z`                               |
| Updated @ | `2026-11-29T11:45:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/376) |

-----

# HBM

**HBM（High Bandwidth Memory，高带宽内存）** 是一种把多层 DRAM
芯片垂直堆叠、再通过很宽的接口紧贴处理器封装在一起的内存。它用**极宽的总线（每个堆栈
1024 位）和较低的频率**换取极高的带宽，同时能耗更低、占板面积更小，已经成为 AI 训练和推理加速器、HPC
处理器的标配。传统内存条的带宽见《[DDR
与通道](/0372_Hardware_Memory_DDR)》，带宽与延迟的关系见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。

## 结构

``` mermaid
flowchart TB
    subgraph PKG["封装（2.5D）"]
        direction LR
        subgraph STACK["HBM 堆栈"]
            direction TB
            D3["DRAM 芯片 3"] --- D2["DRAM 芯片 2"] --- D1["DRAM 芯片 1"] --- D0["DRAM 芯片 0"] --- BASE["基础逻辑芯片 Base Die"]
        end
        INT["硅中介层 Interposer<br/>数千根短互联线"]
        XPU["处理器 / GPU / 加速器"]
        STACK --- INT
        INT --- XPU
    end
    SUB["封装基板 → 主板"]
    PKG --- SUB
```

图中：

  - **HBM 堆栈**：4 层、8 层、12 层甚至 16 层 DRAM 芯片垂直堆叠，最下方是基础逻辑芯片（负责接口、测试和管理）。
  - **TSV（Through-Silicon Via，硅通孔）**：芯片内部穿透硅的垂直导线，把各层芯片连起来（图中的芯片之间的连线）。
  - **硅中介层（Interposer）**：HBM 与处理器并排放在同一块硅中介层上，通过**数千根非常短的互联线**相连，这种结构叫
    **2.5D 封装**。
  - 与 DDR 内存条的对比：DDR 经过主板上较长的走线，位宽 64 位；HBM 与处理器**同封装**，接口位宽是 **1024
    位/堆栈**，距离短、能耗低。

## 为什么带宽这么高

带宽的基本公式：

$$ BW = \\frac{W \\times R}{8} $$

其中：

  - $BW$：带宽，单位 GB/s
  - $W$：接口总位宽（bit）
  - $R$：每根数据线的传输速率（Gb/s per pin）
  - 除以 8：bit 换算成 byte

**例子**：

  - HBM3：单堆栈位宽 1024 位，速率约 6.4 Gb/s/pin，带宽 $1024 \\times 6.4 / 8 = 819.2$
    GB/s。
  - DDR5-4800 的一个 64 位通道：$64 \\times 4.8 / 8 = 38.4$ GB/s。

HBM 用"**很宽、不太快**"的方式——1024 位、每根线只有几 Gb/s——赢得带宽；DDR
用"窄而快"。宽的代价是需要先进封装（中介层）。

## 各代 HBM

| 代际       | 单堆栈位宽  | 每引脚速率（约）      | 单堆栈带宽（约）      | 单堆栈容量（典型） |
| -------- | ------ | ------------- | ------------- | --------- |
| HBM（第一代） | 1024 位 | 1.0 Gb/s      | 128 GB/s      | 1\~4 GB   |
| HBM2     | 1024 位 | 2.0\~2.4 Gb/s | 256\~307 GB/s | 4\~8 GB   |
| HBM2E    | 1024 位 | 3.2\~3.6 Gb/s | 410\~460 GB/s | 8\~16 GB  |
| HBM3     | 1024 位 | 6.4 Gb/s      | 819 GB/s      | 16\~24 GB |
| HBM3E    | 1024 位 | 8\~9.8 Gb/s   | 1.0\~1.2 TB/s | 24\~36 GB |
| HBM4     | 2048 位 | 更高            | 预计超过 1.5 TB/s | 更大        |

表中各列：「代际」是标准版本，「单堆栈位宽」「每引脚速率」决定带宽，「单堆栈带宽」是理论值，「单堆栈容量」是典型规格。数值取自公开资料，**具体产品以厂商规格为准**；HBM4
在规范与量产进度上仍在演进。

## 与 DDR、GDDR 的对比

| 特性        | DDR5（内存条）              | GDDR6/6X（显卡显存）           | HBM                      |
| --------- | ---------------------- | ------------------------ | ------------------------ |
| 带宽        | 低（单通道约 40 GB/s）        | 高（384 位约 700\~1000 GB/s） | **极高**（多个堆栈可达数 TB/s）     |
| 容量        | **大**（单条数十 GB，可扩展到 TB） | 中（几十 GB）                 | 较小，受堆栈数量和层数限制            |
| 能效（每比特能耗） | 较高                     | 中                        | **最低**                   |
| 成本        | **低**                  | 中                        | 高（堆叠、中介层、良率）             |
| 可扩展 / 可更换 | 可插拔，容量可扩展              | 焊在板上                     | 与处理器同封装，不可更换             |
| 延迟        | 较低到中                   | 中                        | 与 DDR 同量级，**不是 HBM 的优势** |

表中四列：「特性」是维度，后三列是三种内存的表现。**HBM 的优势是带宽和能效，不是延迟和容量**。

## 典型产品

| 产品                                    | HBM 配置              | 总带宽（约）        |
| ------------------------------------- | ------------------- | ------------- |
| NVIDIA H100 SXM                       | 80 GB HBM3          | 3.35 TB/s     |
| NVIDIA A100                           | 40/80 GB HBM2/HBM2E | 1.6\~2.0 TB/s |
| AMD Instinct MI300X                   | 192 GB HBM3         | 5.3 TB/s      |
| Intel Gaudi 2                         | 96 GB HBM2E         | 2.45 TB/s     |
| Intel Xeon Max（Sapphire Rapids + HBM） | 64 GB HBM2E（封装内）    | 约 1 TB/s      |

表中三列：「产品」是加速器或处理器，「HBM 配置」是容量与类型，「总带宽」是官方公布的聚合带宽。数据取自公开资料，仅作数量级参考。Intel
Xeon Max 把 HBM 集成在 CPU 封装里，可以配置为**仅 HBM**、**HBM 作为 DDR
的缓存**或\*\*平铺（flat）\*\*三种模式，见《[Xeon 与 Core
的区别](/0366_Hardware_CPU_Intel_XeonCore)》。

## 为什么 AI 需要 HBM

大语言模型推理的**解码阶段**，每生成一个 token 都要把几乎**全部模型权重读一遍**，计算量相对很小，是典型的**内存带宽受限**：

$$ \\text{tokens/s} \\approx \\frac{BW\_{\\text{mem}}}{\\text{模型字节数}} $$

其中：

  - $\\text{tokens/s}$：单序列（batch=1）每秒可以生成的 token 数的上限估计
  - $BW\_{\\text{mem}}$：显存或内存的带宽，单位 GB/s
  - $\\text{模型字节数}$：模型权重占用的总字节数（参数量 × 每参数字节数）

**例子**：70B 参数的模型，FP16 权重约 140 GB，在 3.35 TB/s 的 H100 上，理论上限约 $3350 / 140
\\approx 24$ token/s；若量化到 INT8（70 GB），上限翻倍到约 48 token/s。而在双通道 DDR5 内存（约
80 GB/s）上，同样的 INT8 模型上限只有约 1 token/s。这就是推理加速器要用
HBM、并且要**量化低精度**的原因，见《[INT8
与量化](/0353_Hardware_Precision_INT8)》《[FP8](/0352_Hardware_Precision_FP8)》。

实际速度还受 KV Cache 读取、批处理、通信等影响，上式只是上限估计。

## 限制与挑战

| 挑战   | 说明                                           |
| ---- | -------------------------------------------- |
| 容量受限 | 堆栈数量、层数受封装限制，单卡容量远小于 DDR 可扩展的 TB 级；大模型需要多卡并行 |
| 成本高  | 堆叠、TSV、硅中介层、良率，使成本显著高于 GDDR 与 DDR            |
| 散热   | 多层堆叠与处理器紧贴，热量集中，需要先进散热                       |
| 供应   | 产能与先进封装能力有限，成为 AI 芯片的瓶颈之一                    |
| 不可升级 | 与处理器同封装，购买后不能扩容                              |

表中两列：「挑战」是方面，「说明」是内容。

## 相关文章

  - 带宽与延迟的基本概念见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - GPU 与显存见《[GPU 概览](/0218_Hardware_GPU)》。

## Reference

  - [High Bandwidth Memory -
    Wikipedia](https://en.wikipedia.org/wiki/High_Bandwidth_Memory)
  - [JEDEC HBM3 Standard
    (JESD238)](https://www.jedec.org/standards-documents/docs/jesd238a)
  - [NVIDIA H100 Tensor Core
    GPU](https://www.nvidia.com/en-us/data-center/h100/)
  - [AMD Instinct
    MI300X](https://www.amd.com/en/products/accelerators/instinct/mi300/mi300x.html)
  - [Intel Xeon CPU Max
    Series](https://www.intel.com/content/www/us/en/products/details/processors/xeon/max-series.html)
