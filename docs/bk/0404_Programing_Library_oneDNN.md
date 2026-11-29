-----

| Title     | Programing Library oneDNN                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:16:18Z`                               |
| Updated @ | `2026-11-29T12:16:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/404) |

-----

# oneDNN

**oneDNN（oneAPI Deep Neural Network Library，原 MKL-DNN / DNNL）** 是 Intel
开源的**深度学习算子库**，为卷积、矩阵乘、归一化、激活、池化、RNN 等常见神经网络**基本算子（primitive）** 提供在
CPU 和 GPU 上高度优化的实现。**PyTorch、TensorFlow、OpenVINO、ONNX Runtime 等框架在 Intel
硬件上的高性能，很大程度上来自 oneDNN**。数学库 oneMKL
见《[oneMKL](/0403_X_BLAS_oneMKL)》，其用到的指令集见《[AVX-512](/0382_Hardware_SIMD_AVX_AVX512)》《[AMX](/0384_Hardware_SIMD_AMX)》《[VNNI](/0385_Hardware_SIMD_VNNI)》。

## 在软件栈中的位置

``` mermaid
flowchart TB
    FW["深度学习框架<br/>PyTorch · TensorFlow · ONNX Runtime · OpenVINO"] --> DNN["oneDNN<br/>算子库：primitive + 融合"]
    DNN --> CPU["CPU 后端<br/>JIT 生成 AVX2 / AVX-512 / AMX 代码"]
    DNN --> GPU["GPU 后端<br/>OpenCL / SYCL / Level Zero"]
    CPU --> HW1["Intel / AMD / Arm CPU"]
    GPU --> HW2["Intel GPU（XMX）等"]
```

图中：

  - 框架把神经网络的算子调用转给 **oneDNN**，oneDNN 根据硬件选择最优实现。
  - **CPU 后端**使用 **JIT（即时编译）**，在运行时根据 CPU 型号、数据类型、形状生成专门的机器码，可用到
    AVX2、AVX-512、AMX 等指令。
  - **GPU 后端**通过 OpenCL / SYCL / Level Zero 运行在 Intel GPU 上，使用 XMX
    引擎加速，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》《[Level
    Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。
  - oneDNN 也对 AMD、Arm CPU 提供支持（Arm 通过 ACL 集成）。

## 核心概念

| 概念                           | 含义                                                                             |
| ---------------------------- | ------------------------------------------------------------------------------ |
| **Engine（引擎）**               | 执行设备的抽象：CPU 或 GPU                                                              |
| **Stream（流）**                | 在引擎上提交和执行计算的队列，类似 CUDA 的 stream，见《[CUDA 编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》 |
| **Memory（内存）**               | 带有**形状、数据类型、内存格式**描述的数据块                                                       |
| **Memory Descriptor（内存描述符）** | 只描述张量的形状、类型、格式，不持有数据                                                           |
| **Primitive（算子）**            | 一个具体的计算：卷积、矩阵乘、池化等，创建一次后可重复执行                                                  |
| **Primitive Descriptor**     | 描述算子的配置，创建时会根据硬件选择最优实现                                                         |
| **Primitive Attributes（属性）** | 附加设置：**post-ops 融合、量化缩放、零点、精度模式**                                              |

表中两列：「概念」是名称，「含义」是解释。使用流程：**创建引擎和流 → 描述张量 → 创建算子（一次，较慢） → 反复执行算子（很快）**。

## 内存格式：性能的关键

神经网络的张量（如 4 维图像 NCHW）在内存中的**排列方式**对性能影响很大：

| 格式                 | 排列                                      | 特点                                                 |
| ------------------ | --------------------------------------- | -------------------------------------------------- |
| `nchw`             | 批、通道、高、宽，通道在外层，**同一通道的像素连续**            | PyTorch 默认，直观，但不利于向量化                              |
| `nhwc`             | 批、高、宽、通道，**同一像素的各通道连续**                 | TensorFlow 默认，通道连续，对 SIMD 友好                       |
| `nChw16c`、`nChw8c` | **分块（blocked）格式**：把通道按 16 / 8 一组分块，块内连续 | oneDNN 在 CPU 上常用的内部最优格式，正好对应一个 AVX-512 / AVX2 向量宽度 |
| 其他（`aBcd16b` 等）    | 权重、输出的分块格式                              | 由算子选择                                              |

表中三列：「格式」是名称，「排列」是内存布局，「特点」是用途。**oneDNN
会选择最适合当前硬件的内部格式**，如果输入输出格式与内部格式不一致，需要做**格式转换（reorder）**，这是一次额外的内存搬运。

因此最佳实践是：**在一个网络内尽量保持同一内部格式，只在网络入口和出口转换**，避免每层都 reorder。这与《[Cache
Line](/0369_Hardware_CPU_Cache_Line)》中数据布局的原则是一致的。

## 融合：减少内存访问

深度学习的很多算子是"访存受限"的（算术强度低），把它们**融合**到前一个计算密集型算子里，可以省掉中间结果的读写：

``` mermaid
flowchart LR
    subgraph 未融合
        A1["卷积"] -->|写内存| B1["BatchNorm"] -->|写内存| C1["ReLU"]
    end
    subgraph 融合后
        A2["卷积 + BatchNorm + ReLU<br/>post-ops，在寄存器里完成"]
    end
```

图中：

  - 左边：每个算子都把结果写回内存，下一个算子再读出来，**每一层都有一次读和一次写**。
  - 右边：卷积产生的结果直接在寄存器里完成 BatchNorm 与 ReLU，只写一次最终结果。
  - 这是 oneDNN 的 **post-ops** 机制：把逐元素运算（ReLU、加偏置、残差加、量化等）链在主算子后面。

融合的收益可以用算术强度解释：

$$ I = \\frac{\\text{FLOPs}}{\\text{Bytes}} $$

其中 $I$ 是算术强度，$\\text{FLOPs}$ 是运算量，$\\text{Bytes}$
是访存量。融合不改变运算量，但**减少了访存字节数，提高了
$I$**，使算子更靠近计算受限区域，见《[Roofline 模型](/0406_Hardware_Perf_Roofline)》。

## 低精度支持

| 数据类型             | 说明                                                                                            |
| ---------------- | --------------------------------------------------------------------------------------------- |
| FP32             | 基线                                                                                            |
| BF16 / FP16      | 在支持 AVX-512 BF16 / AMX / XMX 的硬件上自动使用矩阵单元，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| INT8             | 使用 VNNI / AMX-INT8，需要提供量化的缩放因子和零点，见《[INT8 与量化](/0353_Hardware_Precision_INT8)》                |
| FP8              | 较新版本在支持的硬件上提供，见《[FP8](/0352_Hardware_Precision_FP8)》                                          |
| `fpmath_mode` 属性 | 允许在 FP32 接口下内部降到 BF16 / TF32 计算，以精度换速度                                                        |

表中两列：「数据类型」是格式，「说明」是支持情况。

## 一个最小的使用示例（C++ API）

``` cpp
#include <oneapi/dnnl/dnnl.hpp>
using namespace dnnl;

int main() {
    engine eng(engine::kind::cpu, 0);                         // 1. 引擎
    stream strm(eng);                                         //    流

    memory::dims src_dims = {1, 64, 56, 56};                  // N, C, H, W
    memory::dims wei_dims = {64, 64, 3, 3};
    memory::dims dst_dims = {1, 64, 56, 56};

    // 2. 内存描述符：format_tag::any 让 oneDNN 选择最优内部格式
    auto src_md = memory::desc(src_dims, memory::data_type::f32, memory::format_tag::any);
    auto wei_md = memory::desc(wei_dims, memory::data_type::f32, memory::format_tag::any);
    auto dst_md = memory::desc(dst_dims, memory::data_type::f32, memory::format_tag::any);

    // 3. 创建卷积算子描述（带 ReLU post-op 融合）
    post_ops ops;  ops.append_eltwise(algorithm::eltwise_relu, 0.f, 0.f);
    primitive_attr attr;  attr.set_post_ops(ops);
    auto conv_pd = convolution_forward::primitive_desc(
        eng, prop_kind::forward_inference, algorithm::convolution_auto,
        src_md, wei_md, dst_md, /*strides*/ {1, 1}, /*padding*/ {1, 1}, {1, 1}, attr);

    // 4. 创建内存并在需要时 reorder（略），然后执行
    memory src_mem(conv_pd.src_desc(), eng), wei_mem(conv_pd.weights_desc(), eng),
           dst_mem(conv_pd.dst_desc(), eng);
    convolution_forward conv(conv_pd);
    conv.execute(strm, {{DNNL_ARG_SRC, src_mem}, {DNNL_ARG_WEIGHTS, wei_mem},
                        {DNNL_ARG_DST, dst_mem}});
    strm.wait();
}
```

上面只是**示意结构**，实际 API 细节（构造参数顺序等）随版本略有变化，请以所用版本的文档为准。要点：

  - `format_tag::any` 是性能的关键：让库选择内部分块格式，再查询 `conv_pd.src_desc()`
    看真正需要的格式，不一致就 `reorder`。
  - 算子**创建成本高**（要选择实现、生成 JIT 代码），应创建一次反复执行；oneDNN
    内部有**算子缓存**（`ONEDNN_PRIMITIVE_CACHE_CAPACITY`）避免重复创建。

## 环境变量与调试

| 环境变量                               | 作用                                                               |
| ---------------------------------- | ---------------------------------------------------------------- |
| `ONEDNN_VERBOSE=1`                 | **打印每个算子的类型、使用的实现、数据类型、耗时**；`=2` 同时打印创建信息                        |
| `ONEDNN_MAX_CPU_ISA`               | 限制最高 CPU 指令集（如 `AVX2`、`AVX512_CORE`、`AVX512_CORE_AMX`），用于对比和兼容测试 |
| `ONEDNN_PRIMITIVE_CACHE_CAPACITY`  | 算子缓存容量                                                           |
| `ONEDNN_DEFAULT_FPMATH_MODE`       | 设置全局默认的 `fpmath_mode`（如 `BF16`）                                  |
| `OMP_NUM_THREADS` / `KMP_AFFINITY` | 线程数与绑核，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》                  |

表中两列：「环境变量」是名称，「作用」是功能。旧版本使用 `DNNL_*` 前缀，新版本推荐 `ONEDNN_*`。

``` bash
ONEDNN_VERBOSE=1 python infer.py 2>&1 | grep -E "exec|primitive" | head
# onednn_verbose,exec,cpu,convolution,brg_conv:avx512_core_amx,forward_inference,
#   src_bf16::blocked:acdb:f0 wei_bf16:... dst_bf16:... ,attr-post-ops:eltwise_relu ,alg:convolution_direct,mb1ic64ih56iw56oc64...,0.512
```

在 verbose 输出里可以看到实现名（如 `brg_conv:avx512_core_amx` 表示用 AMX 的批归约 GEMM
卷积）、数据类型、内存格式、融合的 post-ops 和耗时。**如果看到的是
`ref`（参考实现），说明没有走优化路径，通常是不支持的数据类型/形状/硬件**。

## 性能基准工具

oneDNN 自带 `benchdnn`，可以对单个算子做性能与正确性测试：

``` bash
./tests/benchdnn/benchdnn --conv --mode=P mb1ic64ih56oc64kh3ph1   # 示例：具体问题描述语法见 benchdnn 文档
```

用于比较不同指令集、数据类型、形状下的算子性能。

## 与框架的关系

| 框架           | 如何使用 oneDNN                                                                                                                                                         |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PyTorch      | CPU 版内置 oneDNN（MKLDNN 后端）；Intel Extension for PyTorch（IPEX）提供更多优化                                                                                                   |
| TensorFlow   | 通过 oneDNN 优化的 CPU 构建，设置 `TF_ENABLE_ONEDNN_OPTS=1`（新版本默认开启）                                                                                                          |
| OpenVINO     | CPU 插件基于 oneDNN，见 [OpenVINO](https://junxnone.github.io/aiwiki/#/0185_Tools_OV)、[oneDNN Post-ops](https://junxnone.github.io/aiwiki/#/0577_Tools_OV_OneDNN_PostOps) |
| ONNX Runtime | oneDNN 执行提供者                                                                                                                                                        |

表中两列：「框架」是名称，「如何使用 oneDNN」是方式。

## Reference

  - [oneDNN - GitHub](https://github.com/oneapi-src/oneDNN)
  - [oneDNN 文档](https://oneapi-src.github.io/oneDNN/)
  - [oneDNN Verbose
    Mode](https://oneapi-src.github.io/oneDNN/dev_guide_verbose.html)
  - [Intel Extension for
    PyTorch](https://github.com/intel/intel-extension-for-pytorch)
