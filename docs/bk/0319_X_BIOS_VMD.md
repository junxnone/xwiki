-----

| Title     | X BIOS VMD                                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-03-02T06:00:56Z`                               |
| Updated @ | `2026-11-29T15:41:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/319) |

-----

# VMD

  - VMD = `Intel Volume Management Device`（卷管理设备）
  - 英特尔 11 代酷睿及以后平台的PCIe/NVMe 存储管理技术
  - **作用**：把多块 NVMe SSD 虚拟成统一存储池，支持CPU 级 RAID、热插拔、状态监控
  - 常见于 Z690/Z790/B760 等新主板，出厂**默认常为 Enabled**

## 工作原理

NVMe SSD 直接挂在 CPU 的 PCIe 通道上。**VMD 在 CPU 的 PCIe 根复合体里加了一层"卷管理"**：开启后，这些
PCIe 通道上的 NVMe 设备不再作为普通 PCIe 设备直接暴露给操作系统，而是被 **VMD 控制器**接管，由 **Intel VMD
/ RST 驱动**统一枚举和管理。

``` mermaid
flowchart TB
    subgraph OFF["VMD 关闭"]
        CPU1["CPU PCIe 根复合体"] --> SSD1["NVMe SSD"]
        SSD1 --> OS1["OS 使用标准 nvme 驱动直接识别"]
    end
    subgraph ON["VMD 开启"]
        CPU2["CPU PCIe 根复合体"] --> VMD["VMD 控制器（接管通道）"] --> SSD2["NVMe SSD"]
        VMD --> OS2["OS 必须有 VMD/RST 驱动才能看到硬盘"]
    end
```

图中：

  - **关闭 VMD**：NVMe 是普通 PCIe 设备，系统自带的 `nvme` 驱动就能识别；
  - **开启 VMD**：设备藏在 VMD 域后面，**没有 VMD 驱动的系统（原版 Windows
    安装盘、PE）看不到硬盘**，这就是"装系统找不到硬盘"的原因；
  - 开启后才能做 **CPU 级 NVMe RAID、热插拔、LED 状态管理**（这些需要控制器参与）。

## 开启 vs 关闭：效果与场景

### ✅ 开启 VMD（Enabled）

  - 适用：**多NVMe组RAID、服务器/工作站、需要热插拔**
  - 优点：支持NVMe RAID 0/1/5/10、热插拔、状态监控、稳定性更好
  - 缺点：
      - 原版Windows/PE**无驱动时找不到硬盘**
      - 装系统需**手动加载Intel RST VMD驱动**
      - 可能导致**蓝屏（INACCESSIBLE\_BOOT\_DEVICE）**

#### ❌ 关闭 VMD（Disabled）

  - 适用：**单NVMe做系统盘、普通家用/游戏、重装系统找不到硬盘**
  - 优点：
      - 系统/PE直接识别NVMe，**无需额外驱动**
      - 兼容性更好，**避免安装/启动蓝屏**
  - 缺点：**无法使用NVMe RAID、热插拔、VMD管理功能**

-----

## BIOS 里怎么找 VMD（常见路径）

1.  开机按 **Del / F2** 进BIOS
2.  按 **F7** 切到**高级模式（Advanced Mode）**
3.  常见路径：
      - 华硕：Advanced → VMD setup menu → Enable VMD Controller
      - 微星：Settings → Advanced → PCI Subsystem Settings → VMD
        Configuration
      - 技嘉：Settings → IO Ports → VMD Setup
      - 戴尔/惠普：System Configuration → Storage Options → Enable VMD
        Controller
4.  改为 **Disabled** → F10保存重启

BIOS 的一般操作见《[BIOS
设置](/0344_X_BIOS_Settings)》《[BIOS/UEFI](/0343_X_BIOS_UEFI)》。

-----

## 最可能遇到的问题

### 1\. 装系统找不到硬盘 / PE不认盘

→ 进BIOS **关闭VMD** 即可解决

### 2\. 开机蓝屏 INACCESSIBLE\_BOOT\_DEVICE

→ 进BIOS **切换VMD状态**（开→关 或 关→开）

**原因**：系统安装时使用的存储驱动（标准 NVMe 或 VMD/RST）与当前 BIOS
设置不一致，启动时找不到系统盘。**在已装好系统的机器上改动
VMD 状态之前，建议先备份数据，并准备好驱动**。

### 3\. 想组NVMe RAID

→ 必须**开启VMD**，并在BIOS/Intel RST里配置RAID

## 在 Linux 下

  - Linux 内核有 **`vmd` 驱动**（`CONFIG_VMD`），启用后 NVMe 设备出现在 VMD
    域下，**通常可被识别**；使用 CPU 级 RAID（Intel VROC/RST）则要用
    **mdadm** 配合 IMSM 元数据；
  - 排查时：

<!-- end list -->

``` bash
lspci -nn | grep -i "volume management\|VMD"   # 是否存在 VMD 控制器
lsblk                                          # 是否能看到 NVMe 盘
dmesg | grep -i vmd                            # 驱动加载信息
```

  - **仅有单块系统盘、没有 RAID 需求**时，关闭 VMD 是最省事的选择。

## 相关主题

  - NVMe 与 RAID
    基础：《[NVMe](/0378_Hardware_Storage_NVMe)》《[RAID](/0379_Hardware_Storage_RAID)》；
  - PCIe 通道与拓扑：《[板级互连](/0444_Hardware_Board_Interconnect)》；
  - 存储 I/O 路径：《[存储 I/O 栈](/0419_Hardware_Storage_IOStack)》。
