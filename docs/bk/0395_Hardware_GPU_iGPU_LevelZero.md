-----

| Title     | Hardware GPU iGPU LevelZero                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:27Z`                               |
| Updated @ | `2026-11-29T12:03:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/395) |

-----

# Level Zero

**Level Zero（简称 L0）** 是 Intel 提出的、面向 oneAPI 的**底层、跨平台的加速器编程接口**，提供对
GPU（以及其他加速器）的**直接、细粒度控制**：显式管理设备、内存、命令队列和同步。它不是给应用程序员日常直接使用的，而是作为
**SYCL / DPC++、OpenCL（部分实现）、OpenVINO、PyTorch XPU 等上层框架的后端**，类似 NVIDIA
平台上的 CUDA Driver API。GPU 的整体编程模型见《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》，Intel GPU 的硬件见《[Xe 核与
XMX](/0394_Hardware_GPU_iGPU_Xe)》。

## 在软件栈中的位置

``` mermaid
flowchart TB
    APP["应用 / 框架<br/>PyTorch · OpenVINO · oneDNN · oneMKL"] --> SYCL["SYCL / DPC++ 运行时"]
    APP --> OCL["OpenCL（部分实现）"]
    SYCL --> L0["Level Zero API<br/>libze_loader"]
    OCL --> L0
    APP --> L0
    L0 --> UMD["用户态驱动 UMD<br/>intel-level-zero-gpu / compute-runtime"]
    UMD --> KMD["内核态驱动 KMD<br/>i915 / xe"]
    KMD --> HW["Intel GPU 硬件"]
```

图中：

  - 最上层是**应用和框架**，大多数用户在这一层，不直接接触 Level Zero。
  - 中间层的 **SYCL / DPC++ 运行时**把 C++ 代码翻译成对 Level Zero 的调用；OpenVINO、oneDNN
    等库也可以直接使用 Level Zero。
  - **Level Zero loader**（`libze_loader.so`）是统一入口，负责发现并加载不同厂商的实现。
  - 下面是**用户态驱动**（Intel 的
    compute-runtime）和**内核态驱动**，见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》。

## 设计特点

| 特点                   | 说明                                                               |
| -------------------- | ---------------------------------------------------------------- |
| 低开销、显式控制             | 把设备、内存、命令列表、同步的控制权交给调用者，减少驱动隐含的开销                                |
| 命令列表（Command List）模型 | 先把一串命令录制到命令列表，再一次提交给命令队列执行，类似 Vulkan / DirectX 12                |
| 以 SPIR-V 为内核格式       | 计算内核以 SPIR-V 中间表示提供，在运行时（或离线）编译成设备二进制                            |
| 统一共享内存（USM）          | 支持设备、主机、共享三种内存分配，主机与设备可以共享指针                                     |
| 跨设备类型                | 面向 GPU、也可用于 FPGA、NPU 等加速器，见《[NPU](/0367_Hardware_CPU_Intel_NPU)》 |
| 规范开放                 | 规范与 loader 开源，其他厂商也可以实现                                          |

表中两列：「特点」是设计思路，「说明」是含义。

## 核心概念

``` mermaid
flowchart LR
    DRV["驱动 Driver"] --> DEV["设备 Device<br/>一块 GPU"]
    DEV --> CTX["上下文 Context<br/>资源的容器"]
    CTX --> Q["命令队列 Command Queue<br/>向设备提交"]
    CTX --> CL["命令列表 Command List<br/>录制命令"]
    CTX --> MOD["模块 Module<br/>SPIR-V 编译结果"]
    MOD --> K["内核 Kernel"]
    CTX --> MEM["内存分配<br/>device / host / shared"]
    CTX --> EV["事件 / 栅栏<br/>同步"]
```

图中：

  - **驱动 → 设备**：先发现系统里有哪些驱动，再从驱动里枚举设备（每块 GPU 一个，也可以有子设备如 tile）。
  - **上下文（Context）** 是资源的容器：命令队列、命令列表、模块、内存分配都属于某个上下文。
  - **命令列表**用来录制命令（拷贝、启动内核、同步），**命令队列**负责把录制好的列表提交给设备执行。
  - **模块与内核**：把 SPIR-V 编译成模块，从中取出内核，设置参数，启动。
  - **内存**分为设备内存、主机内存、共享内存三类，**事件/栅栏**用于同步 CPU 与 GPU 以及命令之间的依赖。

## 内存分配类型（USM）

| 类型   | API                | 可访问方               | 特点                       |
| ---- | ------------------ | ------------------ | ------------------------ |
| 设备内存 | `zeMemAllocDevice` | 仅设备（主机不能直接访问）      | 性能最好，需要显式拷贝              |
| 主机内存 | `zeMemAllocHost`   | 主机与设备（设备经 PCIe 访问） | 适合需要主机频繁访问的数据            |
| 共享内存 | `zeMemAllocShared` | 主机与设备              | 数据按需在两端迁移，使用方便，性能取决于访问模式 |

表中四列：「类型」是名称，「API」是分配函数，「可访问方」是谁能访问，「特点」是性能与用法。这与 SYCL 的 `malloc_device`
/ `malloc_host` / `malloc_shared` 一一对应，见
[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)，内存层次见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

## 典型流程

以向量加法为例，用 Level Zero 的 C API 做的主要步骤（省略错误检查）：

``` c
#include <ze_api.h>

ze_result_t r;
zeInit(0);                                            // 1. 初始化

uint32_t n = 1;
ze_driver_handle_t driver;
zeDriverGet(&n, &driver);                             // 2. 获取驱动
ze_device_handle_t device;
zeDeviceGet(driver, &n, &device);                     //    获取设备

ze_context_desc_t cdesc = {ZE_STRUCTURE_TYPE_CONTEXT_DESC};
ze_context_handle_t ctx;
zeContextCreate(driver, &cdesc, &ctx);                // 3. 创建上下文

ze_command_queue_desc_t qdesc = {ZE_STRUCTURE_TYPE_COMMAND_QUEUE_DESC};
ze_command_queue_handle_t queue;
zeCommandQueueCreate(ctx, device, &qdesc, &queue);    // 4. 创建命令队列

ze_command_list_desc_t ldesc = {ZE_STRUCTURE_TYPE_COMMAND_LIST_DESC};
ze_command_list_handle_t list;
zeCommandListCreate(ctx, device, &ldesc, &list);      // 5. 创建命令列表

// 6. 加载 SPIR-V，创建模块与内核（spirv 为已读入内存的二进制）
ze_module_desc_t mdesc = {ZE_STRUCTURE_TYPE_MODULE_DESC};
mdesc.format = ZE_MODULE_FORMAT_IL_SPIRV;
mdesc.inputSize = spirv_size;  mdesc.pInputModule = spirv;
ze_module_handle_t module;
zeModuleCreate(ctx, device, &mdesc, &module, NULL);
ze_kernel_desc_t kdesc = {ZE_STRUCTURE_TYPE_KERNEL_DESC};
kdesc.pKernelName = "vec_add";
ze_kernel_handle_t kernel;
zeKernelCreate(module, &kdesc, &kernel);

// 7. 分配共享内存并设置参数
ze_device_mem_alloc_desc_t dd = {ZE_STRUCTURE_TYPE_DEVICE_MEM_ALLOC_DESC};
ze_host_mem_alloc_desc_t   hd = {ZE_STRUCTURE_TYPE_HOST_MEM_ALLOC_DESC};
float *a, *b, *c;
zeMemAllocShared(ctx, &dd, &hd, bytes, 64, device, (void**)&a);   // b、c 同理
zeKernelSetArgumentValue(kernel, 0, sizeof(a), &a);               // 设置内核参数 0~2

// 8. 录制命令：设置线程组大小、启动内核
zeKernelSetGroupSize(kernel, 256, 1, 1);
ze_group_count_t groups = {(n_elems + 255) / 256, 1, 1};
zeCommandListAppendLaunchKernel(list, kernel, &groups, NULL, 0, NULL);
zeCommandListClose(list);

// 9. 提交并等待完成
zeCommandQueueExecuteCommandLists(queue, 1, &list, NULL);
zeCommandQueueSynchronize(queue, UINT64_MAX);
```

要点：

  - 上面的函数名对应官方 API，**结构体需要设置 `stype`**（上面的 `ZE_STRUCTURE_TYPE_*`）。
  - 命令的**录制**（步骤 8）和**提交**（步骤 9）是分开的，一个命令列表可以重复提交。
  - 这段流程冗长，说明 Level Zero 是为**框架和运行时**设计的底层接口；直接写应用通常用 SYCL 更简单。完整示例见官方仓库
    `zello_world` 等例程。

## 用 SYCL 看同一件事

``` cpp
#include <sycl/sycl.hpp>

int main() {
    sycl::queue q{sycl::gpu_selector_v};                 // 选择 GPU 设备
    int n = 1 << 20;
    float *a = sycl::malloc_shared<float>(n, q);         // 共享内存（= zeMemAllocShared）
    float *b = sycl::malloc_shared<float>(n, q);
    float *c = sycl::malloc_shared<float>(n, q);
    for (int i = 0; i < n; i++) { a[i] = 1.f; b[i] = 2.f; }

    q.parallel_for(sycl::range<1>(n), [=](sycl::id<1> i) {
        c[i] = a[i] + b[i];                               // 内核代码
    }).wait();

    sycl::free(a, q); sycl::free(b, q); sycl::free(c, q);
}
```

SYCL 运行时在背后调用 Level Zero 完成设备选择、内存分配、内核编译和启动。可以通过环境变量选择后端：

``` bash
ONEAPI_DEVICE_SELECTOR=level_zero:gpu ./a.out      # 强制使用 Level Zero 后端的 GPU
sycl-ls                                              # 列出可用设备及其后端
SYCL_PI_TRACE=2 ./a.out                              # 查看运行时调用了哪些底层 API
```

## 安装与检查

| 步骤        | 说明                                                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 安装 GPU 驱动 | Linux 上安装 Intel compute-runtime（`intel-level-zero-gpu`、`level-zero` 包）或 oneAPI 提供的版本，见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》 |
| 用户权限      | 非 root 用户需要加入 `render`（以及 `video`）组才能访问 GPU，见《[Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)》                                 |
| 验证        | `sycl-ls` 应显示 `[level_zero:gpu]` 设备；或运行 `zello_world` 示例                                                                      |
| Sysman 接口 | Level Zero 还提供 `zes*` 系列 API（System Resource Management）读取温度、频率、功耗，用于监控工具，见《[GPU 工具概览](/0153_Hardware_GPU_iGPU_Tools)》        |

表中两列：「步骤」是动作，「说明」是内容。

## 与其他底层 API 的对比

| 对比项  | Level Zero    | CUDA Driver API | OpenCL            | Vulkan Compute                                       |
| ---- | ------------- | --------------- | ----------------- | ---------------------------------------------------- |
| 厂商   | Intel 主导，规范开放 | NVIDIA          | Khronos 标准        | Khronos 标准                                           |
| 抽象级别 | 低，显式控制        | 低               | 较高，隐含管理多          | 低，显式控制                                               |
| 内核格式 | SPIR-V        | PTX / cubin     | OpenCL C / SPIR-V | SPIR-V                                               |
| 主要用途 | 作为 SYCL、框架的后端 | NVIDIA 平台的底层    | 跨平台通用计算           | 图形与计算，见《[Vulkan Compute](/0396_Hardware_GPU_Vulkan)》 |

表中各列：「对比项」是维度，后四列是各 API 的特点。

## 相关文章

  - 统一的编程模型见
    [SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[DPC++](https://junxnone.github.io/opt/#/0026_PARA_DPCPP)、[OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)。
  - 库：[oneAPI](https://junxnone.github.io/opt/#/0039_LIB_OneAPI) 中的
    [Level
    Zero](https://junxnone.github.io/opt/#/0042_LIB_OneAPI_LevelZero)。

## Reference

  - [oneAPI Level Zero
    Specification](https://oneapi-src.github.io/level-zero-spec/level-zero/latest/index.html)
  - [Level Zero - GitHub](https://github.com/oneapi-src/level-zero)
  - [Intel compute-runtime -
    GitHub](https://github.com/intel/compute-runtime)
  - [oneAPI Level Zero -
    Intel](https://www.intel.com/content/www/us/en/developer/articles/technical/oneapi-level-zero.html)
