-----

| Title     | Hardware GPU iGPU Tools intelgputools                |
| --------- | ---------------------------------------------------- |
| Created @ | `2018-09-28T06:21:47Z`                               |
| Updated @ | `2026-11-29T15:41:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/169) |

-----

# intel-gpu-tools

  - 显示 Intel iGPU/dGPU 相关信息

**intel-gpu-tools（IGT）** 是 Intel GPU 的 Linux 用户态工具与测试套件，其中最常用的是
**`intel_gpu_top`**：像 `top` 一样实时显示 GPU **各引擎的利用率、频率、功耗、RC6
空闲状态**。适合判断**任务是否真的跑在 GPU
上、哪个引擎繁忙**（如视频解码是否用了硬件）。GPU
整体架构见《[Intel
Xe](/0394_Hardware_GPU_iGPU_Xe)》，媒体引擎见《[媒体引擎](/0440_Hardware_GPU_MediaEngine)》。

## Install

    sudo apt install intel-gpu-tools

## UseCase

    sudo intel_gpu_top

``` 
intel-gpu-top: Intel Alderlake_s (Gen12) @ /dev/dri/card0 -    0/   0 MHz; 100% RC6;  0.00/33.32 W;        0 irqs/s

         ENGINES     BUSY                                      MI_SEMA MI_WAIT
       Render/3D    0.00% |                                      |      0%      0%
         Blitter    0.00% |                                      |      0%      0%
           Video    0.00% |                                      |      0%      0%
    VideoEnhance    0.00% |                                      |      0%      0%


```

### 输出字段说明

| 字段                      | 含义                                              |
| ----------------------- | ----------------------------------------------- |
| **MHz**                 | 当前/请求的 GPU 频率                                   |
| **RC6**                 | GPU 处于最深省电状态（RC6）的时间占比；**100% RC6 表示 GPU 完全空闲** |
| **W**（如 `0.00/33.32 W`） | GPU 功耗 / 封装功耗                                   |
| **irqs/s**              | 每秒中断数                                           |
| **Render/3D**           | 渲染与计算（3D、OpenCL/Level Zero 计算）引擎的忙碌比例           |
| **Blitter**             | 块拷贝/填充引擎                                        |
| **Video**               | 视频**解码/编码**引擎（对应 VA-API/QSV 硬件编解码）              |
| **VideoEnhance**        | 视频后处理引擎（缩放、色彩转换、降噪等）                            |
| **MI\_SEMA / MI\_WAIT** | 引擎因信号量/等待而停滞的比例                                 |

表中两列：「字段」，「含义」。

典型用途：

  - 验证 FFmpeg/GStreamer 是否使用了硬件编解码：运行时观察 **Video**
    引擎是否有负载，见《[媒体引擎](/0440_Hardware_GPU_MediaEngine)》；
  - 验证 AI 推理是否在 GPU 上运行：观察 **Render/3D**（计算引擎，新架构可能显示为 Compute）是否忙碌；
  - 观察空闲功耗：**RC6 比例低**说明有进程唤醒 GPU，影响续航。

### 查看特定 GPU

多 GPU（如核显 + 独显）时，需要指定设备：

    intel_gpu_top -d drm:/dev/dri/card0
    intel_gpu_top -d drm:/dev/dri/card1

可用 `ls -l /dev/dri/by-path/` 与 `lspci | grep -i vga` 对应设备与 PCI 地址。

### 不用 sudo 执行 intel\_gpu\_top

    setcap cap_perfmon=+ep /usr/bin/intel_gpu_top
    sudo sh -c 'echo 2 >/proc/sys/kernel/perf_event_paranoid'

  - 第一条给程序授予 `CAP_PERFMON` 能力，允许读取性能计数器而不需要 root；
  - 第二条把 `perf_event_paranoid` 设为 2（较严格的默认值，只允许对本用户进程做性能监控），**不要为了方便将其设为
    -1 之类的宽松值**，会降低系统安全性。

## 其他常用命令

| 命令                     | 作用                 |
| ---------------------- | ------------------ |
| `intel_gpu_top -J`     | 以 JSON 输出，便于脚本采集   |
| `intel_gpu_top -s 500` | 刷新周期 500 ms        |
| `intel_gpu_top -l`     | 以列表（CSV 风格）输出，便于记录 |
| `intel_gpu_frequency`  | 查看/设置 GPU 频率范围     |
| `intel_reg`            | 读写寄存器（调试用，需要极度谨慎）  |

表中两列：「命令」，「作用」。参数的完整列表以 `intel_gpu_top -h` 为准。更完整的 GPU
管理与指标采集见《[XPUManager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》，CPU
侧的类似工具见《[Turbostat](/0399_Hardware_PMUs_Turbostat)》。

## Reference

  - [intel-gpu-tools](https://cgit.freedesktop.org/xorg/app/intel-gpu-tools/)
