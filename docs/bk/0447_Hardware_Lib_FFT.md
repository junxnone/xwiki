-----

| Title     | Hardware Lib FFT                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:54Z`                               |
| Updated @ | `2026-11-29T15:32:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/447) |

-----

# FFT 库

**FFT（Fast Fourier Transform，快速傅里叶变换）**
是信号处理、图像处理、卷积加速、偏微分方程求解和科学计算中最常用的算法之一。**FFT
的性能往往受限于内存带宽而非算力**，因此高度依赖**库的实现质量与使用方式**（计划、批处理、布局、精度）。本文说明 FFT
的原理与复杂度、主流库（FFTW、oneMKL
DFT、cuFFT、rocFFT、KissFFT/pocketfft）、使用模式（plan/execute）和性能要点。GPU
软件栈整体见《[GPU 计算库](/0446_Hardware_Lib_GPU)》，CPU
数学库见《[oneMKL](/0403_X_BLAS_oneMKL)》。

## 原理与复杂度

**离散傅里叶变换（DFT）** 把长度为 $N$ 的序列变换到频域：

$$ X\_k = \\sum\_{n=0}^{N-1} x\_n , e^{-2\\pi i, kn/N}, \\qquad k = 0,
1, \\dots, N-1 $$

其中：

  - $x\_n$：输入序列第 $n$ 个采样点（实数或复数）；
  - $X\_k$：第 $k$ 个频率分量（复数），其模表示该频率的强度，辐角表示相位；
  - $N$：序列长度；
  - $i$：虚数单位；$e^{-2\\pi i,kn/N}$ 称为**旋转因子**。

直接按定义计算需要 $O(N^2)$ 次运算。**FFT 利用旋转因子的对称性与周期性，把长度为 $N$ 的 DFT 递归分解成较小的
DFT**（经典的 Cooley–Tukey 算法在 $N$ 为 2 的幂时把序列分为偶数项和奇数项），复杂度降为：

$$ T(N) = O(N \\log N) $$

其中：

  - $T(N)$：运算次数随长度的增长规律；
  - 例：$N = 2^{20}$ 时，直接 DFT 需约 $10^{12}$ 次运算，而 FFT 约 $2\\times 10^{7}$
    次，**相差几万倍**。

**应用举例**：

| 应用       | 说明                                    |
| -------- | ------------------------------------- |
| **频谱分析** | 音频、雷达、通信的频域分析                         |
| **快速卷积** | 卷积定理：时域卷积 = 频域逐点乘；大卷积核时 FFT 卷积比直接卷积更快 |
| **图像处理** | 频域滤波、相位相关配准                           |
| **科学计算** | 泊松方程、分子动力学（PME 方法）、流体模拟               |
| **深度学习** | FFT 卷积、部分长序列/频域模型（如 FNO）              |

表中两列：「应用」，「说明」。

## 主流库

| 库                          | 平台            | 特点                                                                         |
| -------------------------- | ------------- | -------------------------------------------------------------------------- |
| **FFTW**                   | CPU           | 事实标准的开源库；**用「计划（plan）」在运行时测量并选择最快的算法组合**，支持任意尺寸与多维                         |
| **Intel oneMKL DFT（DFTI）** | Intel CPU/GPU | 针对 Intel 处理器优化，提供 FFTW 兼容接口，多线程与 SIMD 优化好，见《[oneMKL](/0403_X_BLAS_oneMKL)》 |
| **cuFFT**                  | NVIDIA GPU    | CUDA 官方库，支持批处理、多 GPU、半精度；有 FFTW 风格接口                                       |
| **rocFFT / hipFFT**        | AMD GPU       | ROCm 官方库，hipFFT 是跨 NVIDIA/AMD 的封装                                          |
| **pocketfft**              | CPU（轻量）       | 小巧、许可宽松，NumPy/SciPy 使用的实现                                                  |
| **KissFFT**                | 嵌入式/小型        | 极简，适合资源受限场景                                                                |

表中三列：「库」，「平台」，「特点」。

## 使用模式：Plan → Execute

大部分 FFT 库采用**两步式接口**，把一次性开销与重复开销分开：

``` mermaid
flowchart LR
    P["创建 Plan<br/>(尺寸 · 类型 · 布局 · 批量数)"] --> E["多次 Execute<br/>(复用 plan)"] --> D["销毁 Plan"]
```

图中：

  - **创建 Plan**：库根据尺寸、数据类型（实/复、单/双精度）、内存布局、批量数，选择算法并分配内部工作区，**有一定开销（FFTW
    的测量模式甚至可能耗时较长）**；
  - **Execute**：对不同数据**反复调用**，开销很低；
  - **所以：一次创建、多次执行**，不要在循环里反复创建 plan。

Python 中的体验：

``` python
import numpy as np
x = np.random.rand(1 << 20).astype(np.float32)
X = np.fft.rfft(x)            # 实数输入用 rfft，只返回非冗余的 N/2+1 个频率点
y = np.fft.irfft(X, n=x.size) # 反变换
```

GPU 端 PyTorch 的 `torch.fft.rfft` 底层调用 cuFFT，类似地，CuPy 的 `cupy.fft` 也使用
cuFFT。

## 性能要点

| 要点                   | 说明                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------- |
| **实数输入用 R2C**        | 实数序列的 DFT 具有共轭对称性，R2C 变换只需计算一半输出，**省约一半时间与内存**                                          |
| **尺寸选「平滑数」**         | $N$ 的素因子越小（2、3、5、7）越快；大素数尺寸性能显著变差，可通过**补零到 2 的幂**或平滑数加速                                 |
| **批处理（Batched FFT）** | 一次变换很多条短序列，**占满 GPU**，远好于逐条调用                                                           |
| **原地 / 非原地**         | 原地（in-place）节省内存，但可能要求特定布局与填充                                                           |
| **内存布局与对齐**          | 数据对齐、步长（stride）影响向量化与合并访存，见《[数据对齐](/0429_Hardware_Data_Alignment)》                      |
| **精度选择**             | FP32 通常够用；半精度更快但精度有限，**误差随 $\\log N$ 缓慢增长**，见《[MX 与低精度格式](/0428_Hardware_Precision_MX)》 |
| **线程/并行**            | CPU 上设置线程数与亲和性，见《[NUMA](/0158_Hardware_NUMA)》；GPU 上使用多 Stream 重叠传输与计算                   |
| **避免 H2D/D2H 往返**    | GPU 上多次 FFT 与逐点运算应**保持数据驻留显存**，必要时合并成回调（callback）融合                                     |

表中两列：「要点」，「说明」。

### 为什么 FFT 是带宽受限的

FFT 的运算次数约 $5N\\log\_2 N$（浮点运算量，复数 FFT 的常用估计），而数据量是 $N$
个复数。其**算术强度**（每字节访存对应的运算次数）为：

$$ I \\approx \\frac{5N\\log\_2 N}{2\\cdot 8N} = \\frac{5\\log\_2
N}{16}\\ \\text{FLOP/Byte} $$

其中：

  - $I$：算术强度，单位 FLOP/Byte；
  - 分子：约 $5N\\log\_2 N$ 次浮点运算；
  - 分母：一次读 + 一次写，每个单精度复数 8 字节，所以总共 $2\\times 8N$ 字节（理想情况，所有数据只访问一次）；
  - 例：$N = 2^{20}$ 时 $I\\approx 6.25$ FLOP/Byte，**低于大多数 CPU/GPU
    的屏脊点**，所以按 Roofline 模型，FFT
    落在**带宽受限区**，见《[Roofline](/0406_Hardware_Perf_Roofline)》。

结论：**减少内存往返（融合、数据驻留、批处理）比提升运算速度更能提高 FFT 性能**。

## 简单基准

``` bash
# FFTW 自带 bench
./bench -o measure 1048576          # 测量模式
# GPU：cuFFT 示例或 PyTorch
python -c "import torch,time;x=torch.randn(64,1<<20,device='cuda');torch.cuda.synchronize();t=time.time();[torch.fft.rfft(x) for _ in range(20)];torch.cuda.synchronize();print((time.time()-t)/20)"
```

计时 GPU 时必须在前后调用 `torch.cuda.synchronize()`，否则只测到了异步提交时间；首次调用包含 plan
创建开销，需要预热。方法论见《[性能分析总览](/0405_Hardware_Perf)》。

## 小结

  - FFT 把 DFT 的 $O(N^2)$ 降到 $O(N\\log N)$，是**带宽受限**的典型算法；
  - CPU 用 **FFTW / oneMKL**，NVIDIA 用 **cuFFT**，AMD 用 **rocFFT**；
  - **一次创建 plan，多次执行**，实数输入用 R2C，尺寸选平滑数，批处理 + 数据驻留；
  - 评估性能时区分首次（含 plan）与稳态，GPU 需同步计时。

## Reference

  - [FFTW](https://www.fftw.org/)
  - [NVIDIA cuFFT](https://docs.nvidia.com/cuda/cufft/)
  - [ROCm rocFFT](https://rocm.docs.amd.com/projects/rocFFT/en/latest/)
