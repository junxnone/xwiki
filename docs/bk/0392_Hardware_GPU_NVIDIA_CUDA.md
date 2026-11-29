-----

| Title     | Hardware GPU NVIDIA CUDA                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:18Z`                               |
| Updated @ | `2026-11-29T12:03:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/392) |

-----

# CUDA 编程模型

**CUDA（Compute Unified Device Architecture）** 是 NVIDIA 推出的通用 GPU
并行计算平台和编程模型。程序员用扩展的 C/C++ 编写在 GPU
上运行的**内核（kernel）**，由成千上万个线程并行执行。理解 CUDA
的线程层次和内存层次，是编写任何 GPU 程序的基础，其他 GPU 编程模型（OpenCL、SYCL、Level
Zero）的概念也与之相通。执行模型见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》，NVIDIA
的硬件术语见《[NVIDIA GPU](/0006_Hardware_GPU_NVIDIA)》。

## 主机与设备

CUDA 程序由两部分组成：

| 角色         | 含义       | 职责             |
| ---------- | -------- | -------------- |
| 主机（Host）   | CPU 及其内存 | 控制流程、准备数据、启动内核 |
| 设备（Device） | GPU 及其显存 | 执行内核，进行大规模并行计算 |

表中三列：「角色」是名称，「含义」是对应硬件，「职责」是分工。典型流程：在主机上准备数据 → 拷贝到设备 → 启动内核 →
拷回结果，见《[GPU 与 CPU 的区别](/0389_Hardware_GPU_VsCPU)》。

## 线程层次：Grid、Block、Thread

内核启动时，需要指定**多少个线程**，线程被组织成三层：

``` mermaid
flowchart TB
    G["Grid 网格<br/>一次内核启动的全部线程"] --> B0["Block 0"]
    G --> B1["Block 1"]
    G --> B2["Block 2 ..."]
    B1 --> T0["Thread 0"]
    B1 --> T1["Thread 1"]
    B1 --> T2["Thread 2 ..."]
```

图中：

  - **Grid（网格）**：一次内核启动产生的所有线程，由若干个 Block 组成。
  - **Block（线程块）**：一组线程，**同一个 Block 内的线程可以通过共享内存通信、可以用 `__syncthreads()`
    同步**；不同 Block 之间不能直接同步。
  - **Thread（线程）**：最小的执行单位，每个线程运行相同的内核代码。
  - Grid 和 Block 都可以是 1 维、2 维或 3 维的，方便映射到向量、图像、体数据。

每个线程通过**内置变量**知道自己是谁：

| 内置变量              | 含义                |
| ----------------- | ----------------- |
| `threadIdx.x/y/z` | 线程在 Block 内的编号    |
| `blockIdx.x/y/z`  | Block 在 Grid 内的编号 |
| `blockDim.x/y/z`  | 每个 Block 的线程数     |
| `gridDim.x/y/z`   | Grid 内的 Block 数   |

表中两列：「内置变量」是名称，「含义」是它代表的值。线程的**全局编号**（一维情形）：

$$ i = \\text{blockIdx.x} \\times \\text{blockDim.x} +
\\text{threadIdx.x} $$

其中：

  - $i$：线程在整个 Grid 内的唯一编号，常用作数组下标
  - $\\text{blockIdx.x}$：线程所在 Block 的编号
  - $\\text{blockDim.x}$：每个 Block 的线程数
  - $\\text{threadIdx.x}$：线程在 Block 内的编号

例如 `blockDim.x = 256`，第 3 个 Block 的第 5 个线程：$i = 3 \\times 256 + 5 =
773$。

## 第一个程序：向量加法

``` cuda
#include <cstdio>
#include <cuda_runtime.h>

// __global__：在设备上执行，由主机调用的内核函数
__global__ void vecAdd(const float* a, const float* b, float* c, int n) {
    int i = blockIdx.x * blockDim.x + threadIdx.x;   // 全局线程编号
    if (i < n) c[i] = a[i] + b[i];                   // 边界检查，线程总数可能多于 n
}

int main() {
    int n = 1 << 20;
    size_t bytes = n * sizeof(float);

    float *h_a = (float*)malloc(bytes), *h_b = (float*)malloc(bytes), *h_c = (float*)malloc(bytes);
    for (int i = 0; i < n; i++) { h_a[i] = 1.0f; h_b[i] = 2.0f; }

    float *d_a, *d_b, *d_c;
    cudaMalloc(&d_a, bytes);  cudaMalloc(&d_b, bytes);  cudaMalloc(&d_c, bytes);   // 在显存分配
    cudaMemcpy(d_a, h_a, bytes, cudaMemcpyHostToDevice);                           // 主机 → 设备
    cudaMemcpy(d_b, h_b, bytes, cudaMemcpyHostToDevice);

    int threads = 256;                                  // 每个 Block 256 个线程（32 的倍数）
    int blocks = (n + threads - 1) / threads;           // 向上取整，保证覆盖所有元素
    vecAdd<<<blocks, threads>>>(d_a, d_b, d_c, n);      // 启动内核：<<<Block 数, 每 Block 线程数>>>

    cudaMemcpy(h_c, d_c, bytes, cudaMemcpyDeviceToHost); // 设备 → 主机（隐含同步）
    printf("c[0] = %f\n", h_c[0]);

    cudaFree(d_a); cudaFree(d_b); cudaFree(d_c);
    free(h_a); free(h_b); free(h_c);
}
```

``` bash
nvcc vec_add.cu -o vec_add && ./vec_add
```

要点：

  - **`__global__`**：声明内核，由主机用 `<<<grid, block>>>` 语法启动；还有
    `__device__`（设备上调用的函数）、`__host__`（主机函数）。
  - **Block 数的计算** $\\lceil n / \\text{threads}
    \\rceil$：线程总数通常略多于数据量，所以内核里要用 `if
    (i < n)` 做边界检查。
  - **内核启动是异步的**：主机提交后立即继续；`cudaMemcpy`（同步版本）、`cudaDeviceSynchronize()`
    会等待内核完成。
  - 每一步 CUDA 调用都应检查返回值，错误处理示例见下节。

## 内存层次与关键字

| 内存        | 声明方式           | 作用域    | 位置与特点                       |
| --------- | -------------- | ------ | --------------------------- |
| 寄存器       | 普通局部变量         | 线程     | 最快，数量有限                     |
| 本地内存      | 寄存器溢出、大数组      | 线程     | 实际在显存，慢                     |
| 共享内存      | `__shared__`   | Block  | 片上，高速，**需显式管理**，Block 内线程共享 |
| 全局内存      | `cudaMalloc`   | 全 Grid | 显存，容量大，延迟高                  |
| 常量内存      | `__constant__` | 全 Grid | 只读，有专用缓存，适合所有线程读同一个值        |
| 纹理 / 只读缓存 | `__ldg`、纹理对象   | 全 Grid | 只读数据的缓存路径                   |

表中各列：「内存」是类型，「声明方式」是写法，「作用域」是可见范围，「位置与特点」是存放位置与特性。层次结构与带宽见《[显存与带宽](/0391_Hardware_GPU_Memory)》。

### 共享内存示例：块内归约

``` cuda
__global__ void blockSum(const float* in, float* out, int n) {
    __shared__ float buf[256];                     // 每个 Block 一份，256 个 float
    int tid = threadIdx.x;
    int i = blockIdx.x * blockDim.x + tid;
    buf[tid] = (i < n) ? in[i] : 0.0f;             // 每个线程搬一个元素进共享内存
    __syncthreads();                               // 等待 Block 内所有线程完成搬运

    for (int s = blockDim.x / 2; s > 0; s >>= 1) { // 折半归约
        if (tid < s) buf[tid] += buf[tid + s];
        __syncthreads();
    }
    if (tid == 0) out[blockIdx.x] = buf[0];        // 每个 Block 输出一个部分和
}
```

  - 数据只从显存读一次，之后的相加都在片上共享内存里完成。
  - `__syncthreads()` 是 Block 级的屏障，**必须被 Block 内所有线程执行到**，否则会死锁。
  - 部分和再用第二次内核或原子操作合并。

## 映射到硬件

| 软件概念        | 硬件对应             | 说明                                                                  |
| ----------- | ---------------- | ------------------------------------------------------------------- |
| Grid        | 整个 GPU           | 一次启动的所有线程                                                           |
| Block       | **一个 SM（流多处理器）** | 一个 Block 被分配给某个 SM，整个生命周期不迁移；一个 SM 可以同时驻留多个 Block                   |
| Warp（32 线程） | SM 内的调度单位        | Block 被切成 Warp，由 Warp 调度器调度，见《[SIMT 执行模型](/0390_Hardware_GPU_SIMT)》 |
| Thread      | CUDA Core 的一个通道  | 一条指令在 32 个通道同时执行                                                    |

表中三列：「软件概念」是编程层面，「硬件对应」是执行单元，「说明」是对应关系。**Block 之间相互独立，因此程序可以不修改地运行在 SM
数量不同的 GPU 上**，这是 CUDA 的可扩展性基础。

## 选择启动配置

| 参数            | 建议                                                  |
| ------------- | --------------------------------------------------- |
| 每个 Block 的线程数 | 取 **32 的倍数**（常用 128、256、512），避免半满的 Warp             |
| Block 总数      | 远大于 SM 数量（至少数倍），使所有 SM 都有工作，并能在 Block 切换时隐藏延迟       |
| 占用率           | 控制每线程寄存器、共享内存用量，使每个 SM 驻留足够多的 Warp                  |
| 工具辅助          | `cudaOccupancyMaxPotentialBlockSize` 给出推荐的 Block 大小 |

表中两列：「参数」是配置项，「建议」是经验做法。

## 异步与流（Stream）

CUDA 用\*\*流（Stream）\*\*表示按顺序执行的一串操作，**不同流之间可以并发**，实现传输与计算的重叠：

``` cuda
cudaStream_t s1, s2;
cudaStreamCreate(&s1);  cudaStreamCreate(&s2);

cudaMemcpyAsync(d_a1, h_a1, bytes, cudaMemcpyHostToDevice, s1);   // 需要主机使用锁页内存才能真正异步
kernel<<<blocks, threads, 0, s1>>>(d_a1, d_c1, n);
cudaMemcpyAsync(d_a2, h_a2, bytes, cudaMemcpyHostToDevice, s2);
kernel<<<blocks, threads, 0, s2>>>(d_a2, d_c2, n);
```

这样流 1 的内核计算时，流 2 的数据可以同时在 PCIe 上传输，隐藏传输时间，见《[PCIe
基础](/0342_Hardware_PCIe)》。

## 错误检查

``` cuda
#define CUDA_CHECK(call) do {                                         \
    cudaError_t err = (call);                                         \
    if (err != cudaSuccess) {                                         \
        fprintf(stderr, "CUDA error %s:%d: %s\n", __FILE__, __LINE__, \
                cudaGetErrorString(err));                             \
        exit(1);                                                      \
    }                                                                 \
} while (0)

CUDA_CHECK(cudaMalloc(&d_a, bytes));
vecAdd<<<blocks, threads>>>(d_a, d_b, d_c, n);
CUDA_CHECK(cudaGetLastError());          // 检查内核启动错误
CUDA_CHECK(cudaDeviceSynchronize());     // 检查内核执行中的错误
```

内核启动本身不返回错误，要用 `cudaGetLastError()` 和同步后的返回值检查。

## 工具与调试

| 工具                              | 用途                                                       |
| ------------------------------- | -------------------------------------------------------- |
| `nvcc`                          | CUDA 编译器，`-arch=sm_80` 指定目标架构                            |
| `nvidia-smi`                    | 查看 GPU 状态，见《[nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)》 |
| `compute-sanitizer`             | 检查越界、竞争、未初始化访问                                           |
| Nsight Systems / Nsight Compute | 时间线与内核级性能分析                                              |
| `cuda-gdb`                      | 调试器                                                      |

表中两列：「工具」是名称，「用途」是功能。

## 与其他编程模型的对应

| CUDA   | OpenCL       | SYCL            | Level Zero  |
| ------ | ------------ | --------------- | ----------- |
| Grid   | NDRange      | nd\_range       | Group Count |
| Block  | Work-group   | work-group      | Group       |
| Thread | Work-item    | work-item       | Thread      |
| Warp   | Sub-group    | sub-group       | Sub-group   |
| 共享内存   | Local memory | local\_accessor | SLM         |

表中各列是同一概念在不同编程模型里的名称。**换一个平台，主要是术语变化，思想相同**。更多见
[NDRange](https://junxnone.github.io/opt/#/0018_PARA_NDRange)、[SYCL](https://junxnone.github.io/opt/#/0031_PARA_SYCL)、[OpenCL](https://junxnone.github.io/opt/#/0033_PARA_OpenCL)、《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。

## Reference

  - [CUDA C++ Programming Guide -
    NVIDIA](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
  - [CUDA C++ Best Practices Guide -
    NVIDIA](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
  - [CUDA - Wikipedia](https://en.wikipedia.org/wiki/CUDA)
  - [An Even Easier Introduction to CUDA - NVIDIA Developer
    Blog](https://developer.nvidia.com/blog/even-easier-introduction-cuda/)
