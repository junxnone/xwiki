-----

| Title     | Hardware GPU iGPU Tools telemetry                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2018-09-27T02:18:25Z`                               |
| Updated @ | `2026-11-29T15:41:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/171) |

-----

# intel-telemetry-tool

  - CPU/GPU evaluate calculation capability Tool Kit
  - 一个用于评估 Intel CPU/GPU 运算能力的 Linux 命令行工具（具体读取的指标以工具实际输出为准）。

**遥测（Telemetry）**
指硬件在运行时持续输出的状态数据（频率、利用率、功耗、温度、计数器）；通用的方法见《[性能分析总览](/0405_Hardware_Perf)》，相关计数器与功耗读数见《[PMU
与 perf](/0410_Hardware_PMUs_Perf)》《[RAPL](/0398_Hardware_PMUs_RAPL)》。

## Build & Install

    git clone https://github.com/Xiaogang-Li/intel-telemetry-tool.git
    cd intel-telemetry-tool/build
    ./prebuild.sh
    cd ..
    ./build.sh
    sudo cp telemetry /usr/bin/

构建需要 C/C++ 编译工具链；运行需要 **root 权限**（见下方 `sudo telemetry`）。

## UseCase

    sudo telemetry

  - s : show statistics

![image](media/05935d4f9af373f24ce1f1cb5ad26674bbebdd14.png)

## 类似工具

| 工具              | 用途                                                                                   |
| --------------- | ------------------------------------------------------------------------------------ |
| `turbostat`     | CPU 频率、C-state、功耗、温度，见《[Turbostat](/0399_Hardware_PMUs_Turbostat)》                   |
| `intel_gpu_top` | Intel GPU 引擎利用率与频率，见《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》 |
| `xpu-smi`       | Intel GPU 的管理与监测，见《[XPUManager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)》           |
| `perf`          | 通用事件计数与采样                                                                            |
| `sensors`       | 温度、风扇、电压，见《[硬件信息命令](/0400_Hardware_Info)》                                            |

表中两列：「工具」，「用途」。查看 CPU/GPU
的整体监测思路见《[硬件监测与排查](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

  - [intel-telemetry-tool](https://github.com/Xiaogang-Li/intel-telemetry-tool)
