-----

| Title     | Hardware GPU Vulkan                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:30Z`                               |
| Updated @ | `2026-11-29T12:03:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/396) |

-----

# Vulkan Compute

**Vulkan** 是 Khronos 组织制定的跨平台、低开销的**图形与计算 API**。除了渲染，它也提供**计算管线（Compute
Pipeline）**，让程序可以在 GPU 上运行通用计算着色器（Compute Shader）。**Vulkan Compute
的最大优势是几乎所有现代 GPU 都支持**：NVIDIA、AMD、Intel 的桌面与集成显卡，以及手机上的 Arm
Mali、Qualcomm Adreno 等，因此被一些推理框架用作跨厂商的通用后端。其他 GPU 编程方式见《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。

## 为什么用 Vulkan 做计算

| 优势       | 说明                                                                 |
| -------- | ------------------------------------------------------------------ |
| 跨厂商、跨平台  | Windows、Linux、Android（以及通过 MoltenVK 的 macOS / iOS），不依赖某一家厂商的专有 API |
| 驱动普遍可用   | 只要显卡能玩现代游戏，就有 Vulkan 驱动，**不需要额外安装 CUDA 等运行时**                      |
| 低开销、显式控制 | 与 Level Zero、DirectX 12 类似，显式管理内存和同步                               |
| 与图形共享    | 计算结果可以直接被渲染管线使用，不需要拷贝（如游戏里的后处理、粒子）                                 |
| 开源生态     | 许多开源项目提供 Vulkan 后端：ncnn、llama.cpp、Kompute、MNN 等                    |

表中两列：「优势」是特点，「说明」是含义。**缺点是 API 非常冗长**，一个简单的向量加法也要几百行代码，所以通常通过封装库或框架使用。

## 计算管线的工作流程

``` mermaid
flowchart LR
    GLSL["计算着色器<br/>GLSL / HLSL / Slang"] -->|glslc / dxc 编译| SPV["SPIR-V 二进制"]
    SPV --> PIPE["创建计算管线<br/>VkPipeline + 描述符布局"]
    BUF["创建缓冲区 VkBuffer<br/>分配设备内存"] --> DS["描述符集 Descriptor Set<br/>把缓冲区绑定给着色器"]
    PIPE --> CMD["录制命令缓冲<br/>绑定管线、描述符，vkCmdDispatch"]
    DS --> CMD
    CMD --> Q["提交到队列 VkQueue<br/>vkQueueSubmit"]
    Q --> FENCE["用栅栏 VkFence 等待完成"]
```

图中：

  - **计算着色器**用 GLSL 等语言编写，用 `glslc` 编译成 **SPIR-V**（与 Level Zero
    的内核格式相同）。
  - **管线**描述着色器和它需要的资源布局；**缓冲区**保存输入输出数据，通过**描述符集**绑定给着色器。
  - **命令缓冲**录制"绑定管线 → 绑定描述符 → 调度（Dispatch）"等命令，再**提交到队列**执行。
  - 最后用**栅栏（Fence）** 等待 GPU 完成，再读回结果。

## 核心概念与 CUDA 的对应

| Vulkan Compute                         | 含义                            | CUDA 对应                                      |
| -------------------------------------- | ----------------------------- | -------------------------------------------- |
| 计算着色器（Compute Shader）                  | 在 GPU 上运行的内核程序                | `__global__` 内核                              |
| `vkCmdDispatch(x, y, z)`               | 启动的工作组数量                      | Grid 大小                                      |
| 工作组（Workgroup），`local_size_x/y/z`      | 一组可共享内存和同步的线程                 | Block                                        |
| 调用（Invocation），`gl_GlobalInvocationID` | 单个线程                          | Thread，全局编号                                  |
| 子组（Subgroup）                           | 锁步执行的一组线程，有 `subgroupAdd` 等操作 | Warp，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》 |
| `shared` 变量                            | 工作组内共享的片上内存                   | `__shared__`                                 |
| 存储缓冲区（Storage Buffer）                  | 可读写的大块设备内存                    | 全局内存，见《[显存与带宽](/0391_Hardware_GPU_Memory)》   |
| 推送常量（Push Constants）                   | 少量快速传入的参数                     | 内核参数                                         |
| 屏障 `barrier()`                         | 工作组内同步                        | `__syncthreads()`                            |

表中三列：「Vulkan Compute」是概念，「含义」是解释，「CUDA 对应」是等价物。**思想与 CUDA、OpenCL、SYCL
一致，换的是名词**。

全局线程编号：

$$ i = \\text{gl\_WorkGroupID.x} \\times \\text{local\_size\_x} +
\\text{gl\_LocalInvocationID.x} $$

其中：

  - $i$：调用（线程）的全局编号，等价于 `gl_GlobalInvocationID.x`
  - $\\text{gl\_WorkGroupID.x}$：工作组在调度网格中的编号
  - $\\text{local\_size\_x}$：每个工作组的线程数，在着色器里用 `layout(local_size_x = N)`
    声明
  - $\\text{gl\_LocalInvocationID.x}$：线程在工作组内的编号

## 一个计算着色器示例

向量加法：

``` glsl
#version 450

// 每个工作组 256 个线程
layout(local_size_x = 256) in;

layout(std430, binding = 0) readonly  buffer A { float a[]; };
layout(std430, binding = 1) readonly  buffer B { float b[]; };
layout(std430, binding = 2) writeonly buffer C { float c[]; };

layout(push_constant) uniform Params { uint n; } params;

void main() {
    uint i = gl_GlobalInvocationID.x;     // 全局线程编号
    if (i < params.n)
        c[i] = a[i] + b[i];
}
```

``` bash
glslc add.comp -o add.spv                 # 编译成 SPIR-V（需要 Vulkan SDK）
```

宿主程序的调度调用（概念上）：

``` c
uint32_t groups = (n + 255) / 256;        // 向上取整，保证线程总数覆盖所有元素
vkCmdDispatch(cmdBuf, groups, 1, 1);      // 启动 groups 个工作组
```

要点：

  - `local_size_x = 256` 取 **32 的倍数**，与 NVIDIA 的 Warp 大小匹配；AMD、Intel
    的子组大小不同，256 在各家硬件上通常都是合理的。
  - 边界检查 `if (i < n)`，因为线程总数可能比数据多。
  - 完整的宿主端代码需要创建实例、选择物理设备、创建逻辑设备和队列族、分配缓冲区和内存、创建描述符集和管线等，**几百行样板代码**，通常使用封装库（如
    Kompute、vkFFT）或框架。

## 子组操作与矩阵加速

| 特性                                | 说明                                                                                                                                            |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 子组操作（`GL_KHR_shader_subgroup_*`）  | `subgroupAdd`、`subgroupBroadcast`、`subgroupBallot` 等，在子组内高效完成归约、广播，不用经过共享内存                                                                   |
| 原生 16 位 / 8 位类型                   | `GL_EXT_shader_16bit_storage`、`GL_EXT_shader_explicit_arithmetic_types`，支持 FP16、INT8，节省带宽，见《[FP16 与 BF16](/0351_Hardware_Precision_FP16BF16)》 |
| 协作矩阵（`VK_KHR_cooperative_matrix`） | 使用硬件矩阵单元（NVIDIA Tensor Core、Intel XMX 等）做矩阵乘，见《[Xe 核与 XMX](/0394_Hardware_GPU_iGPU_Xe)》                                                       |
| 计时与性能查询                           | `VK_QUERY_TYPE_TIMESTAMP` 精确测量着色器耗时                                                                                                           |

表中两列：「特性」是扩展或功能，「说明」是作用。这些功能随驱动和硬件支持情况不同，需要用 `vulkaninfo` 查询。

## 在应用中的使用

| 项目                   | 用途                                             |
| -------------------- | ---------------------------------------------- |
| llama.cpp（Vulkan 后端） | 在没有 CUDA 的 GPU 上运行大模型推理，包括集成显卡、AMD 和 Intel GPU |
| ncnn                 | 腾讯的移动端推理框架，用 Vulkan 加速，覆盖 Android 与桌面          |
| Kompute              | 简化 Vulkan 计算使用的 C++ 框架                         |
| vkFFT                | Vulkan 实现的 FFT 库                               |
| 游戏引擎                 | Unreal / Unity 的粒子、后处理、剔除等计算                   |

表中两列：「项目」是名称，「用途」是使用方式。

## 与其他计算 API 的取舍

| 对比项    | Vulkan Compute      | CUDA                   | OpenCL            | SYCL / Level Zero          |
| ------ | ------------------- | ---------------------- | ----------------- | -------------------------- |
| 硬件覆盖   | **最广**（含移动 GPU）     | 仅 NVIDIA               | 广，但驱动质量参差，部分厂商在弱化 | Intel 最佳，也支持 NVIDIA、AMD 后端 |
| 编程易用性  | 低（样板代码多）            | **高**，生态最丰富            | 中                 | 中到高（SYCL）                  |
| 性能库生态  | 较弱                  | **最强**（cuBLAS、cuDNN 等） | 一般                | oneDNN、oneMKL              |
| 与图形互操作 | **最好**              | 有，需要互操作 API            | 有限                | 有限                         |
| 适合     | 需要跨厂商、含移动端、与渲染结合的场景 | 高性能科学计算与训练             | 老项目与通用计算          | Intel 平台与跨厂商 C++           |

表中各列：「对比项」是维度，后四列是各 API 的表现。选择原则：**只面向 NVIDIA 的高性能训练用
CUDA；要覆盖更多硬件、避免安装专用运行时，可以考虑 Vulkan；Intel
平台推荐 SYCL / oneAPI**。相关库见
[OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)、[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)。

## 环境检查与调试

``` bash
vulkaninfo --summary                      # 列出 Vulkan 设备、驱动版本、API 版本
vulkaninfo | grep -i -E "deviceName|subgroup|cooperativeMatrix"   # 查询子组与协作矩阵支持
glslc --version                           # 确认 shader 编译器
```

| 工具                                                | 用途                          |
| ------------------------------------------------- | --------------------------- |
| Vulkan SDK（`vulkaninfo`、`glslc`、`spirv-tools`）    | 官方开发包与工具                    |
| Validation Layers（`VK_LAYER_KHRONOS_validation`）  | 开发期开启，检查 API 的误用，**排查错误必备** |
| RenderDoc                                         | 捕获并检查 GPU 命令与资源             |
| Nsight Graphics / Radeon GPU Profiler / Intel GPA | 各厂商的 GPU 性能分析器              |

表中两列：「工具」是名称，「用途」是功能。Linux 上如果 `vulkaninfo` 找不到设备，常见原因是
ICD（可安装客户端驱动）未安装或用户没有 GPU
设备访问权限，见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》《[Intel
GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》。

## 相关文章

  - GPU 与 CPU 的差别见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》。
  - 同类底层接口见《[Level Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。

## Reference

  - [Vulkan - Khronos Group](https://www.vulkan.org/)
  - [Vulkan Guide: Compute](https://docs.vulkan.org/guide/latest/)
  - [Vulkan - Wikipedia](https://en.wikipedia.org/wiki/Vulkan)
  - [llama.cpp - GitHub](https://github.com/ggerganov/llama.cpp)
  - [Kompute - GitHub](https://github.com/KomputeProject/kompute)
