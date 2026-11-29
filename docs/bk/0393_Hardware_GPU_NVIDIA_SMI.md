-----

| Title     | Hardware GPU NVIDIA SMI                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T12:03:21Z`                               |
| Updated @ | `2026-11-29T12:03:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/393) |

-----

# nvidia-smi

**`nvidia-smi`（NVIDIA System Management Interface）** 是随 NVIDIA
驱动一起安装的命令行工具，用来查看和管理 NVIDIA GPU
的状态：型号、驱动版本、温度、功耗、显存占用、GPU
利用率、正在使用 GPU 的进程等。排查"程序为什么没用上 GPU""显存被谁占了""GPU
为什么降频"，第一个要用的就是它。显存概念见《[显存与带宽](/0391_Hardware_GPU_Memory)》，编程模型见《[CUDA
编程模型](/0392_Hardware_GPU_NVIDIA_CUDA)》。

## 基本输出

直接运行：

``` bash
nvidia-smi
```

典型输出（节选并简化）：

    +-----------------------------------------------------------------------------+
    | NVIDIA-SMI 550.54   Driver Version: 550.54   CUDA Version: 12.4             |
    |-------------------------------+----------------------+----------------------|
    | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
    | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
    |===============================+======================+======================|
    |   0  NVIDIA RTX 4090     Off  | 00000000:01:00.0 Off |                  Off |
    | 30%   45C    P2   120W / 450W |   8192MiB / 24564MiB |     72%      Default |
    +-----------------------------------------------------------------------------+
    | Processes:                                                                  |
    |  GPU   PID   Type   Process name                                GPU Memory  |
    |    0  12345    C    python                                         8000MiB  |
    +-----------------------------------------------------------------------------+

### 字段说明

| 字段                   | 含义                  | 说明                                                      |
| -------------------- | ------------------- | ------------------------------------------------------- |
| Driver Version       | 驱动版本                | 决定支持的最高 CUDA 版本                                         |
| CUDA Version         | 驱动支持的**最高** CUDA 版本 | **不是**已安装的 CUDA Toolkit 版本；查 Toolkit 用 `nvcc --version` |
| Persistence-M        | 持久模式                | 开启后驱动常驻，避免每次启动程序重新初始化 GPU 的延迟                           |
| Bus-Id               | PCIe 总线地址（BDF）      | 对应 `lspci` 输出，见《[PCIe 基础](/0342_Hardware_PCIe)》         |
| Fan / Temp           | 风扇转速百分比 / 温度（摄氏度）   | 温度过高会触发降频                                               |
| Perf                 | 性能状态 P0\~P12        | P0 最高性能，P8 空闲，P12 最低                                    |
| Pwr:Usage/Cap        | 当前功耗 / 功耗上限         | 达到上限会被限制频率                                              |
| Memory-Usage         | 已用显存 / 总显存          | 排查显存不足（OOM）的第一手资料                                       |
| GPU-Util             | GPU 利用率             | 过去一个采样周期内，**有内核在执行的时间比例**，不等于算力利用率                      |
| Volatile Uncorr. ECC | 未纠正的 ECC 错误数        | 数据中心 GPU 才有                                             |
| Compute M.           | 计算模式                | Default（共享）、Exclusive\_Process（独占）、Prohibited（禁用）       |
| Processes            | 正在使用 GPU 的进程        | Type：C=计算，G=图形，C+G=两者                                   |

表中三列：「字段」是输出里的项目，「含义」是它表示的内容，「说明」补充注意事项。

**GPU-Util 的含义要小心**：它是"采样周期内至少有一个内核在运行的时间占比"，哪怕内核只用了很少的 SM，利用率也可能显示
100%。**真正的算力利用率要用 Nsight 或 `dcgm` 的 SM 活跃度等指标衡量**，见《[GPU
Metrics](/0280_Hardware_GPU_Metrics)》。

## 常用命令

| 目的         | 命令                                                                                                  |
| ---------- | --------------------------------------------------------------------------------------------------- |
| 每秒刷新一次     | `nvidia-smi -l 1`，或 `watch -n 1 nvidia-smi`                                                         |
| 简洁的 GPU 列表 | `nvidia-smi -L`                                                                                     |
| 详细的全部信息    | `nvidia-smi -q`                                                                                     |
| 只看某个 GPU   | `nvidia-smi -i 0`                                                                                   |
| 查看运行中的进程   | `nvidia-smi pmon -s um`（持续显示每个进程的 SM / 显存利用率）                                                       |
| 滚动监控设备指标   | `nvidia-smi dmon -s pucvmet`（功耗、利用率、时钟、显存、温度等逐行输出）                                                  |
| GPU 之间的拓扑  | `nvidia-smi topo -m`（NVLink / PCIe 连接关系，判断多卡通信路径）                                                   |
| 自定义字段输出    | `nvidia-smi --query-gpu=name,temperature.gpu,utilization.gpu,memory.used,memory.total --format=csv` |

表中两列：「目的」是使用场景，「命令」是写法。

### 自定义查询输出

``` bash
# 每 2 秒以 CSV 记录到文件，用于画图或长期监控
nvidia-smi --query-gpu=timestamp,index,name,utilization.gpu,utilization.memory,memory.used,power.draw,temperature.gpu,clocks.sm \
           --format=csv -l 2 > gpu_log.csv

# 查看所有可查询字段
nvidia-smi --help-query-gpu
```

## 多卡拓扑

``` bash
nvidia-smi topo -m
```

输出的矩阵表示每两块 GPU 之间的连接类型：

| 标记     | 含义                      | 通信性能 |
| ------ | ----------------------- | ---- |
| `NV#`  | 通过 NVLink 直连（\# 为链路数）   | 最快   |
| `PIX`  | 同一个 PCIe 交换芯片下          | 较快   |
| `PXB`  | 经过多个 PCIe 交换芯片          | 中    |
| `PHB`  | 经过 PCIe 主桥（CPU 根复合体）    | 较慢   |
| `NODE` | 同一 NUMA 节点内经过 CPU 互联    | 慢    |
| `SYS`  | 跨 NUMA 节点（经过 UPI / QPI） | 最慢   |

表中三列：「标记」是连接类型，「含义」是拓扑关系，「通信性能」是相对速度。多卡训练要尽量把通信密集的 GPU 放在连接更近的位置；与 CPU
的亲和性见矩阵里的 CPU Affinity 和 NUMA Affinity
列，见《[NUMA](/0158_Hardware_NUMA)》《[多核与多路](/0363_Hardware_CPU_MultiCore)》。

## 管理操作（需要 root）

| 目的        | 命令                                     | 说明                            |
| --------- | -------------------------------------- | ----------------------------- |
| 开启持久模式    | `sudo nvidia-smi -pm 1`                | 降低每次启动应用的初始化延迟                |
| 限制功耗      | `sudo nvidia-smi -pl 250`              | 把功耗上限设为 250 W，降低发热            |
| 锁定 GPU 时钟 | `sudo nvidia-smi -lgc 1500,1500`       | 固定频率，用于获得稳定的性能测试结果            |
| 恢复默认时钟    | `sudo nvidia-smi -rgc`                 | 取消锁频                          |
| 设置计算模式    | `sudo nvidia-smi -c EXCLUSIVE_PROCESS` | 一个 GPU 只允许一个进程使用              |
| 重置 GPU    | `sudo nvidia-smi --gpu-reset -i 0`     | 需要没有进程占用；仅部分平台支持              |
| MIG 管理    | `nvidia-smi mig -lgip` 等               | 在支持的数据中心 GPU 上把一块 GPU 切分为多个实例 |

表中三列：「目的」是操作意图，「命令」是写法，「说明」是效果。**这些命令会改变设备行为，生产环境操作前要确认影响**。锁频和限功耗在性能测试中很常用，与
CPU 侧的做法类似，见《[主频 睿频与功耗](/0358_Hardware_CPU_Frequency)》。

## 排查常见问题

| 现象          | 用 nvidia-smi 怎么看               | 可能原因                                                                                        |
| ----------- | ------------------------------ | ------------------------------------------------------------------------------------------- |
| 程序没有使用 GPU  | Processes 里没有该进程；GPU-Util 为 0  | 代码在 CPU 上运行；`CUDA_VISIBLE_DEVICES` 设置不对；驱动/CUDA 版本不匹配                                       |
| 显存不足（OOM）   | Memory-Usage 接近满               | 模型/批大小太大；有残留进程占用；估算显存需求见《[显存与带宽](/0391_Hardware_GPU_Memory)》                                |
| 显存被占但找不到进程  | Processes 为空                   | 容器内看不到宿主机进程；僵尸进程；可用 `fuser -v /dev/nvidia*` 查找                                              |
| 速度突然变慢      | Perf 状态下降、`clocks.sm` 降低       | 过热降频、功耗墙、PCIe 链路降速                                                                          |
| 查看降频原因      | `nvidia-smi -q -d PERFORMANCE` | 字段 `Clocks Event Reasons`（以前叫 Throttle Reasons）会显示 `SW Power Cap`、`HW Slowdown`、`Thermal` 等 |
| PCIe 链路速度不对 | `nvidia-smi -q -d PCIE`        | 链路被降到 Gen3 或 x8，见《[PCIe 基础](/0342_Hardware_PCIe)》                                           |
| 出现 ECC 错误   | `nvidia-smi -q -d ECC`         | 显存硬件问题，持续增加需要更换                                                                             |

表中三列：「现象」是观察到的问题，「用 nvidia-smi 怎么看」是排查入口，「可能原因」是常见根源。

## 在容器和远程环境中

  - **Docker**：需要安装 NVIDIA Container Toolkit，并以 `--gpus all` 启动，容器里才能运行
    `nvidia-smi`；容器内看到的进程列表可能不完整。
  - **多用户共享服务器**：`nvidia-smi` 可以看到所有进程占用的显存，但通常看不到其他用户进程的命令行；用 `ps -fp
    <pid>` 辅助。
  - **Windows**：`nvidia-smi.exe` 位于驱动目录（如 `C:\Windows\System32` 或
    `C:\Program Files\NVIDIA Corporation\NVSMI`）。

## 更丰富的监控

| 工具                                   | 说明                                                            |
| ------------------------------------ | ------------------------------------------------------------- |
| `nvtop`                              | 类似 `htop` 的 GPU 监控终端界面                                        |
| NVIDIA DCGM（Data Center GPU Manager） | 数据中心级的监控和健康检查，可输出 SM 活跃度、Tensor Core 利用率等细粒度指标，并集成 Prometheus |
| `NVML` / `pynvml`                    | `nvidia-smi` 底层的 C 库 / Python 绑定，可以在程序里直接读取                   |
| Nsight Systems / Compute             | 应用级时间线与内核级性能分析                                                |

表中两列：「工具」是名称，「说明」是用途。Intel GPU 上的对应工具见《[GPU
工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。

``` python
# 用 pynvml 在程序里读取显存使用
import pynvml
pynvml.nvmlInit()
h = pynvml.nvmlDeviceGetHandleByIndex(0)
info = pynvml.nvmlDeviceGetMemoryInfo(h)
print(f"used {info.used / 2**20:.0f} MiB / total {info.total / 2**20:.0f} MiB")
```

## Reference

  - [nvidia-smi - NVIDIA System Management Interface
    文档](https://docs.nvidia.com/deploy/nvidia-smi/index.html)
  - [NVML API
    Reference](https://docs.nvidia.com/deploy/nvml-api/index.html)
  - [NVIDIA DCGM](https://developer.nvidia.com/dcgm)
  - [nvtop - GitHub](https://github.com/Syllo/nvtop)
