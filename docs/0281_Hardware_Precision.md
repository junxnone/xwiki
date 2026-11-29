---
Title | Hardware Precision
-- | --
Created @ | `2023-07-14T08:35:15Z`
Updated @| `2026-11-29T11:24:11Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/281)

---
# Precision
- FP32
- FP16
- BF16
- FP64
- FP80
- TF32

## FP32
- `float`
- `tf.float32`
- `torch.float32`/`torch.float`


![image](https://github.com/junxnone/xwiki/assets/2216970/4dd6d1c3-7013-4629-9c0a-cad7d4c4fcf0)

## TF32
- `tensor float 32`
- CUDA 用于提升 FLOPS

![image](https://github.com/junxnone/xwiki/assets/2216970/d5973f99-716f-43da-9f8f-ab221f592f4f)

![image](https://github.com/junxnone/xwiki/assets/2216970/81d05606-67f0-468d-9cb1-76db31eb5d72)


## FP16
- `short float`
- `tf.float16`
- `torch.float16` / `torch.half`

![image](https://github.com/junxnone/xwiki/assets/2216970/73897472-5144-4589-8289-ae44755d5ed2)


## BF16
- `tf.bfloat16`
- `torch.bfloat16`

![image](https://github.com/junxnone/xwiki/assets/2216970/0843c1fb-5d83-4820-add3-d9d243834158)

### bf16 vs fp16 vs fp32

![image](https://github.com/junxnone/xwiki/assets/2216970/d637dc8a-c8c9-447d-b289-fe81b555faf7)


## FP64
- `double`
- `tf.float64`
- `torch.float64` / `torch.double`


![image](https://github.com/junxnone/xwiki/assets/2216970/d0e4678d-179e-4512-a5bf-b3ec85001212)


## FP80 
- `long double`

![image](https://github.com/junxnone/xwiki/assets/2216970/e693933c-eb9d-4d67-b669-844ba699ca3e)




## 深入阅读

| 主题 | 文章 |
| -- | -- |
| 浮点格式的位布局、特殊值、范围与精度 | [IEEE 754 FP32 FP64](/0350_Hardware_Precision_IEEE754) |
| 16 位浮点，动态范围与混合精度 | [FP16 与 BF16](/0351_Hardware_Precision_FP16BF16) |
| 8 位浮点，E4M3 与 E5M2 | [FP8](/0352_Hardware_Precision_FP8) |
| 整数量化、校准与 INT8 推理 | [INT8 与量化](/0353_Hardware_Precision_INT8) |
| 舍入模式、误差累积、非规格化数 | [舍入误差与非规格化数](/0354_Hardware_Precision_Rounding) |
| 整数、字节序、字符编码 | [数据表示](/0345_Hardware_Data) |

