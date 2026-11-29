---
Title | Hardware Data
-- | --
Created @ | `2026-11-29T11:23:14Z`
Updated @| `2026-11-29T11:23:14Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/345)

---
# 数据表示

计算机里的所有信息——数字、文字、图像、指令——最终都以**二进制位（bit）**存储。**同样的一串 bit，换一种解释方式，就是完全不同的数据**；理解数据表示，是读懂内存布局、数值精度问题和网络/文件格式的基础。

## 同一串 bit 的多种解释

以 32 位 `0x41480000` 为例：

| 解释方式 | 结果 |
| -- | -- |
| 无符号整数 (uint32) | 1095237632 |
| 有符号整数 (int32，补码) | 1095237632 |
| 单精度浮点 (float32) | 12.5 |
| 4 个字节 (按字节序) | `41 48 00 00`（大端）或 `00 00 48 41`（小端） |
| ASCII 字符序列 | `A` `H` 加两个空字符 |

表中左列是解释方式，右列是同一个 32 位值在该解释下的结果。可以看出**数据本身没有类型，类型是程序赋予的**。

## 知识地图

```mermaid
flowchart TB
    D[数据表示]
    D --> N[数制与编码]
    D --> F[浮点与精度]
    N --> N1[二进制与十六进制]
    N --> N2[整数与补码]
    N --> N3[字节序]
    N --> N4[字符编码]
    N --> N5[Base64]
    F --> F1[数值精度总览]
    F --> F2[IEEE 754 FP32/FP64]
    F --> F3[FP16 与 BF16]
    F --> F4[FP8]
    F --> F5[INT8 与量化]
    F --> F6[舍入误差与非规格化数]
```

图中：

- 根节点是本主题，分成**数制与编码**和**浮点与精度**两条主线。
- 左支讲整数、字节、文字如何用 bit 表示；右支讲实数如何近似，以及 AI 常用的低精度格式。
- 每个叶子节点对应本系列的一篇文章，下面的表给出入口。

| 主题 | 文章 |
| -- | -- |
| 数制与编码 | [二进制与十六进制](/0346_Hardware_Data_Binary)、[整数与补码](/0347_Hardware_Data_Integer)、[字节序](/0348_Hardware_Data_Endian)、[字符编码](/0349_Hardware_Data_Charset)、[Base64](/0208_X_Base64) |
| 浮点与精度 | [数值精度](/0281_Hardware_Precision)、[IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754)、[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)、[FP8](/0352_Hardware_Precision_FP8)、[INT8 与量化](/0353_Hardware_Precision_INT8)、[舍入误差与非规格化数](/0354_Hardware_Precision_Rounding) |

表中左列是主题分组，右列是对应的文章链接。

## 为什么软件工程师要关心

- **性能**：数据类型越小，同样带宽能搬运的数据越多，SIMD 一条指令能处理的元素也越多，见《[SIMD 概览](/0007_Hardware_SIMD)》。
- **正确性**：整数溢出、浮点累加误差、字节序错误都是常见 bug 来源。
- **互操作**：跨平台文件和网络协议必须明确字节序和编码。
- **AI 推理**：FP16/BF16/FP8/INT8 的选择直接影响模型精度、速度和显存占用。

## Reference

- [Computer number format - Wikipedia](https://en.wikipedia.org/wiki/Computer_number_format)
- Patterson & Hennessy, *Computer Organization and Design*, Chapter 2/3

