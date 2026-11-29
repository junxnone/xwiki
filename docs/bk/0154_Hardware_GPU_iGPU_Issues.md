-----

| Title     | Hardware GPU iGPU Issues                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-12-13T11:35:28Z`                               |
| Updated @ | `2026-11-29T12:03:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/154) |

-----

# Intel GPU 常见问题

本页收集使用 Intel 集成显卡 /
独立显卡时遇到的常见问题与解决办法。驱动安装见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》，编程栈见《[Level
Zero](/0395_Hardware_GPU_iGPU_LevelZero)》。

### Ubuntu Cannot Access iGPU

  - 非 root 用户无法访问 iGPU

<!-- end list -->

    sudo usermod -aG video $UserName

加入用户组后需要**重新登录**（或重启）才会生效。较新的系统里，GPU 计算节点 `/dev/dri/renderD*` 属于
**`render`** 组，建议同时加入：

``` bash
sudo usermod -aG video,render $USER
ls -l /dev/dri/                       # 查看设备节点的所属组：card* 常属 video，renderD* 属 render
groups                                # 重新登录后确认已在这些组里
```

## 快速排查流程

``` mermaid
flowchart TB
    A["程序没有用上 Intel GPU"] --> B{"设备节点存在？<br/>ls /dev/dri"}
    B -->|否| B1["驱动未加载：检查内核驱动 i915 / xe<br/>lsmod, dmesg"]
    B -->|是| C{"用户有访问权限？"}
    C -->|否| C1["加入 video / render 组，重新登录"]
    C -->|是| D{"用户态驱动与运行时已安装？<br/>clinfo, sycl-ls, vulkaninfo"}
    D -->|否| D1["安装 compute-runtime、Level Zero 等"]
    D -->|是| E{"应用选择了 GPU 设备？"}
    E -->|否| E1["设置设备选择，如 ONEAPI_DEVICE_SELECTOR<br/>OpenVINO 指定 GPU"]
    E -->|是| F["用 intel_gpu_top 观察是否有负载"]
```

图中：

  - 从上到下逐步检查：**内核驱动 → 设备节点 → 权限 → 用户态驱动/运行时 → 应用设备选择 → 实际负载**。
  - 每一步的失败对应不同的修复动作，列在右侧分支里。

## 常见问题

| 问题                           | 现象                  | 原因与处理                                                                                                                                      |
| ---------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 没有 `/dev/dri`                | `ls /dev/dri` 报错    | 内核驱动没有加载，或内核/固件太旧，**检查 `dmesg \| grep -i -E "i915\|xe"`**，升级内核，见《[驱动](/0244_Hardware_GPU_iGPU_Drivers)》                                    |
| 权限不足                         | 普通用户运行程序提示打不开设备     | 加入 `video` / `render` 组，见上文                                                                                                                |
| `clinfo` / `sycl-ls` 看不到 GPU | 只显示 CPU 设备          | 未安装 compute-runtime（OpenCL / Level Zero 实现）；容器里没有挂载 `/dev/dri`                                                                             |
| 容器里无法使用 GPU                  | Docker 内找不到设备       | 启动容器时加 `--device=/dev/dri`，并保证用户组 ID 一致（`--group-add`）                                                                                     |
| 独立显卡（Arc）性能很低                | 帧率或计算速度远低于预期        | **没有开启 Resizable BAR**，见《[Resizable BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》；PCIe 链路降速，见《[PCIe 基础](/0342_Hardware_PCIe)》                |
| 双显卡（iGPU + dGPU）使用了错误的 GPU   | 应用跑在集显上             | 在驱动/系统里设置首选 GPU；或程序里显式选择设备                                                                                                                 |
| 驱动安装后黑屏 / 卡在启动               | 图形界面起不来             | 内核与 Mesa / 驱动版本不匹配；回退驱动或升级内核，查看 `journalctl -b`                                                                                            |
| GPU 利用率显示为 0                 | `intel_gpu_top` 无负载 | 程序实际没有用 GPU；编译或运行时选择了 CPU 后端                                                                                                               |
| 视频编解码没有硬件加速                  | CPU 占用高             | 未安装 VAAPI 驱动（`intel-media-va-driver`）或 FFmpeg 未启用 `vaapi` / `qsv`，见《[FFmpeg](https://junxnone.github.io/aiwiki/#/0774_Media_Tools_FFmpeg)》 |

表中三列：「问题」是类别，「现象」是看到的情况，「原因与处理」是根源与做法。

## 常用诊断命令

``` bash
ls -l /dev/dri/                                  # 设备节点与权限
lspci -nn | grep -i -E "VGA|Display"             # GPU 型号与设备 ID，对照《Intel GPU 列表》
lsmod | grep -E "i915|xe"                        # 内核驱动是否加载
sudo dmesg | grep -i -E "i915|xe|drm"            # 驱动日志与错误
clinfo | grep -E "Device Name|Version"           # OpenCL 设备
sycl-ls                                          # SYCL / Level Zero 设备
vulkaninfo --summary                             # Vulkan 设备
sudo intel_gpu_top                               # 实时利用率
```

  - 设备 ID 可对照《[Intel GPU 列表](/0224_Hardware_GPU_iGPU_table)》确认具体型号。
  - 工具介绍见《[GPU
    工具概览](/0153_Hardware_GPU_iGPU_Tools)》《[intel-gpu-tools](/0169_Hardware_GPU_iGPU_Tools_intelgputools)》。

## 提交问题时需要提供的信息

| 信息           | 获取方式                                                                  |
| ------------ | --------------------------------------------------------------------- |
| 系统与内核版本      | `uname -a`、`cat /etc/os-release`                                      |
| GPU 型号与设备 ID | `lspci -nn`                                                           |
| 驱动与运行时版本     | `dpkg -l \| grep -i -E "intel-opencl\|level-zero\|igc\|gmmlib\|mesa"` |
| 日志           | `dmesg`、`journalctl -b` 中与 `i915` / `xe` 相关的行                         |
| 复现步骤与环境变量    | 如 `ONEAPI_DEVICE_SELECTOR`、`SYCL_PI_TRACE=2` 的输出                      |

表中两列：「信息」是要提供的内容，「获取方式」是命令。
