-----

| Title     | Hardware GPU iGPU Tools                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-12-13T11:35:31Z`                               |
| Updated @ | `2026-11-29T12:10:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/153) |

-----

# Intel iGPU Tools

  - inxi
  - lspci
  - intel\_gpu\_top
  - [Intel® GPU Occupancy
    Calculator](https://oneapi-src.github.io/oneAPI-samples/Tools/GPU-Occupancy-Calculator/index.html)
  - [Intel(R) XPU Manager and XPU System Management
    Interface](https://github.com/intel/xpumanager/tree/master)
  - gputop
  - nvtop

> i915 driver 向 xe driver 过渡过程中，一些GPU 功能支持会受影响

## 查看 iGPU 硬件信息

    inxi -G

    ls -al /dev/dri

    sudo lspci -v -s $(lspci | grep VGA | cut -d" " -f 1)

    $ lspci |grep VGA
    00:02.0 VGA compatible controller: Intel Corporation Device 9a49 (rev 01)

> 9a49 mean `Intel® Iris® Xe Graphics`, others you can found
> [here](https://dgpu-docs.intel.com/devices/hardware-table.html)

## 查看 iGPU 状态

### intel\_gpu\_top

    sudo apt install intel-gpu-tools
    sudo intel_gpu_top

#### 不用 sudo 执行 intel\_gpu\_top

    setcap cap_perfmon=+ep /usr/bin/intel_gpu_top
    sudo sh -c 'echo 2 >/proc/sys/kernel/perf_event_paranoid'

### gputop

![Image](media/5de75e875c5574e83aace12c7e6213c02db3efb9.png)

### nvtop

  - [code](https://github.com/Syllo/nvtop)

![Image](media/904eddff710640c7ecbc96f32922978bb9a12474.png)

## Reference

  - [intel-gpu-tools](https://cgit.freedesktop.org/xorg/app/intel-gpu-tools/)

## 相关文章

| 主题               | 文章                                                                     |
| ---------------- | ---------------------------------------------------------------------- |
| 数据中心 GPU 的管理与监控  | [XPU Manager](/0397_Hardware_GPU_iGPU_Tools_XPUManager)                |
| NVIDIA GPU 的对应工具 | [nvidia-smi](/0393_Hardware_GPU_NVIDIA_SMI)                            |
| 硬件信息的通用查看方法      | [硬件信息](/0400_Hardware_Info)、[lscpu 与 lspci](/0401_Hardware_Info_Lscpu) |
| GPU 常见问题         | [Intel GPU 问题](/0154_Hardware_GPU_iGPU_Issues)                         |
| GPU 性能指标         | [GPU Metrics](/0280_Hardware_GPU_Metrics)                              |
