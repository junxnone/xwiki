-----

| Title     | Hardware GPU iGPU ResizableBAR                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2025-05-29T02:33:26Z`                               |
| Updated @ | `2026-11-29T15:41:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/313) |

-----

# Resizable BAR

  - Resizable BAR(Base Address
    Register)：可调整大小的BAR（基地址寄存器）是一种PCIe功能，它能让PCIe设备（如独立显卡）协商BAR大小，从而优化系统资源，启用该功能可提升性能。

## 背景：BAR 是什么

PCIe 设备通过 **BAR（基地址寄存器）** 把自己的寄存器或内存**映射到 CPU 的物理地址空间**，CPU
才能读写它。传统上，GPU 显存只通过一个**固定 256 MB 的窗口**映射给 CPU，CPU
想访问整块显存（如 8 GB、16 GB）必须**分多次移动窗口**，效率低。

``` mermaid
flowchart LR
    subgraph OLD["传统：256 MB 窗口"]
        C1["CPU"] -->|"每次只能看到 256 MB"| W1["BAR 窗口"] --> V1["显存 (如 16 GB)"]
    end
    subgraph NEW["Resizable BAR：整块映射"]
        C2["CPU"] -->|"可直接访问全部显存"| V2["显存 (如 16 GB)"]
    end
```

图中：

  - 左边：BAR 固定 256 MB，CPU 访问显存要**反复切换窗口**，带来额外开销；
  - 右边：启用 Resizable BAR 后，设备与主机协商，把 BAR 扩展到**接近整个显存**，CPU 可以直接访问；
  - **效果**：减少 CPU 与 GPU
    之间的数据传输开销，对**游戏中大量纹理/资源上传**、部分计算负载有提升，不同负载收益差别大（常见为个位数百分比，个别场景更高，也可能几乎没有变化）。

要点：

  - 它让 **CPU 访问显存更高效**，**不改变** GPU 自身的显存带宽；
  - 它是 PCIe 标准功能（PCIe Resizable BAR 扩展能力）；AMD 称为 **Smart Access
    Memory（SAM）**，部分厂商称 Clever Access Memory，本质相同；
  - 对 **Intel Arc 独显**，官方强烈建议开启，**关闭时性能可能明显下降**，见《[Intel
    Xe](/0394_Hardware_GPU_iGPU_Xe)》；
  - BAR 相关的 PCIe
    拓扑背景见《[板级互连](/0444_Hardware_Board_Interconnect)》《[PCIe](/0342_Hardware_PCIe)》。

## 启用可调整大小的BAR的步骤

  - **更新主板固件**：使用系统最新的支持Resizable BAR的主板固件。
  - **进入BIOS/UEFI配置菜单**：在系统启动时按DEL键进入（不同系统制造商的按键可能不同，必要时需向制造商查询具体说明）。
  - **调整启动模式相关设置**：禁用兼容性支持模块（CSM）或传统模式，并启用UEFI启动模式。
  - **开启特定设置**：确保“Above 4G Decoding”和“Re-Size BAR
    Support”设置为“Enabled”（若没有“Enabled”选项，则设为“Auto” ）。

**为什么需要这些条件**：

  - **Above 4G Decoding**：允许设备把 BAR 映射到 **4 GB 以上的地址空间**，大 BAR 必须依赖它；
  - **UEFI 启动、关闭 CSM**：传统 BIOS 模式无法分配 4 GB 以上的地址，所以需要纯
    UEFI，见《[BIOS/UEFI](/0343_X_BIOS_UEFI)》《[BIOS
    设置](/0344_X_BIOS_Settings)》；
  - 此外 **CPU、主板芯片组、GPU 固件和驱动**都需要支持。

## 确认是否启用成功

使用英特尔驱动和支持助手（Intel DSA）确认系统已启用Resizable BAR。该选项可能还有“Smart Access
Memory”或“Clever Access Memory”等不同名称，具体可联系系统制造商了解。

### 在 Linux 下查看

``` bash
sudo lspci -vv -s <GPU的BDF> | grep -i -A2 "Resizable BAR"   # 能力与当前大小
sudo lspci -vv -s <GPU的BDF> | grep -i "Region"               # 各 BAR 的大小
```

  - 查看 `Region` 行里显存对应的 BAR 大小：**接近显存总容量（如 `[size=16G]`）** 表示已启用，仍为
    `[size=256M]` 表示未启用；
  - `Resizable BAR` 能力行会列出支持的大小（`current size` 为当前选择的大小）；
  - NVIDIA 用户也可用 `nvidia-smi -q | grep -A3 BAR1`，查看 BAR1 的总大小（Total）；
  - 在 Windows 下，可通过 GPU 厂商控制面板或 GPU-Z 之类的工具查看。

## 常见问题

| 现象             | 可能原因                                                |
| -------------- | --------------------------------------------------- |
| BIOS 里没有该选项    | 固件版本过旧；平台/CPU 不支持；需要先更新 BIOS                        |
| 开启后无法启动 / 黑屏   | 之前以 Legacy/CSM 方式安装系统；需要 UEFI + GPT 磁盘，切换前注意数据与引导修复 |
| 已设置但仍是 256 MB  | CSM 未关闭、Above 4G 未开启、GPU 固件或驱动不支持                   |
| 多 GPU 或设备很多时失败 | 4 GB 以上的地址空间或 MMIO 资源分配不足，需要调整 BIOS 的 MMIO 相关设置     |

表中两列：「现象」，「可能原因」。**更改启动模式会影响现有系统能否启动**，操作前先备份并确认磁盘分区格式，故障排查见《[启动流程](/0424_Hardware_Boot)》《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

  - [What Is Resizable BAR and How Do I Enable
    It?](https://www.intel.com/content/www/us/en/support/articles/000090831/graphics.html)
