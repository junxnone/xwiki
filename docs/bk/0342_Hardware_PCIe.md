-----

| Title     | Hardware PCIe                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:15:22Z`                               |
| Updated @ | `2026-11-29T11:15:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/342) |

-----

# PCIe 基础

PCIe（Peripheral Component Interconnect Express）是现代电脑里**连接 CPU 与显卡、NVMe
SSD、网卡、加速卡的主要高速串行总线**。它取代了早期的 PCI/AGP 并行总线，特点是**点对点连接、按 lane
数量线性扩展带宽、每一代速率翻倍**。

## 基本概念

  - **Lane（通道）**：一对发送差分线 + 一对接收差分线，可以**同时双向**传输，是 PCIe 的最小带宽单位。
  - **Link（链路）**：由 1、2、4、8、16 条 lane 捆绑而成，记作 x1、x4、x8、x16。
  - **点对点**：每个设备独占自己的链路，不像 PCI 那样共享总线，因此带宽不会被其他设备抢占（经过 Switch 汇聚的链路除外）。
  - **串行 + 差分**：用高速串行信号代替并行信号，抗干扰、频率高，布线简单。

## 拓扑结构

``` mermaid
flowchart TB
    CPU[CPU<br/>Root Complex] -->|x16| GPU[显卡 Endpoint]
    CPU -->|x4| SSD1[NVMe SSD Endpoint]
    CPU -->|DMI| PCH[PCH]
    PCH -->|x4| SSD2[NVMe SSD]
    PCH -->|x1| NIC[网卡]
    CPU -->|x8| SW[PCIe Switch]
    SW -->|x4| ACC1[加速卡 1]
    SW -->|x4| ACC2[加速卡 2]
```

图中：

  - **Root Complex（RC）**：位于 CPU 内，是整个 PCIe 树的根，负责把 CPU 的访存请求转换成 PCIe 事务。
  - **Endpoint（EP）**：终端设备，如显卡、SSD、网卡、加速卡。
  - **Switch**：把一条上行链路扩展成多条下行链路，下行设备共享上行带宽。
  - 连线旁的 x16、x4、x8、x1 表示链路宽度；越靠近 CPU，设备越可能拥有独立的通道。
  - 经过 PCH 的设备共享 CPU 与 PCH 之间的 DMI 链路带宽，见《[主板
    芯片组与总线](/0341_Hardware_Board_Chipset)》。

## 分层结构

PCIe 协议分为三层，每层都有自己的职责：

| 层                     | 职责                  | 典型内容                                      |
| --------------------- | ------------------- | ----------------------------------------- |
| 事务层 Transaction Layer | 生成和解析事务包 TLP，做流控、排序 | 内存读写、配置读写、消息、完成包                          |
| 数据链路层 Data Link Layer | 保证包的可靠传输            | 序号、ACK/NAK、重传、CRC                         |
| 物理层 Physical Layer    | 把包编码成电信号            | 编码（8b/10b、128b/130b、PAM4）、均衡、链路训练、lane 绑定 |

表中三列：「层」是协议层名，「职责」是本层负责的事，「典型内容」是该层处理的对象。数据从上到下逐层封装，接收端反向解封装。

## 各代速率与带宽

PCIe 每代把传输速率翻一倍；Gen3 起编码效率提高，所以带宽不是简单翻倍之外再损耗。

| 代际   | 单 lane 传输速率 | 编码          | 单 lane 单向带宽（约） | x16 单向带宽（约） |
| ---- | ----------- | ----------- | -------------- | ----------- |
| Gen1 | 2.5 GT/s    | 8b/10b      | 0.25 GB/s      | 4 GB/s      |
| Gen2 | 5 GT/s      | 8b/10b      | 0.5 GB/s       | 8 GB/s      |
| Gen3 | 8 GT/s      | 128b/130b   | 0.985 GB/s     | 15.8 GB/s   |
| Gen4 | 16 GT/s     | 128b/130b   | 1.97 GB/s      | 31.5 GB/s   |
| Gen5 | 32 GT/s     | 128b/130b   | 3.94 GB/s      | 63 GB/s     |
| Gen6 | 64 GT/s     | PAM4 + FLIT | 约 7.5 GB/s     | 约 121 GB/s  |

表中各列：「传输速率」的单位 GT/s 是每秒传输的符号数（Giga Transfers per
second）；「编码」决定有多少比例的数据是有效载荷；后两列是换算成字节后的理论单向带宽，实际吞吐还会被包头、流控、协议开销拉低。

带宽的计算公式：

$$ B = N\_{\\text{lane}} \\times R \\times \\eta \\div 8 $$

其中：

  - $B$：单方向理论带宽，单位 GB/s
  - $N\_{\\text{lane}}$：lane 数量，取 1、2、4、8、16
  - $R$：单 lane 的传输速率，单位 GT/s（每次传输 1 bit）
  - $\\eta$：编码效率，8b/10b 为 $0.8$，128b/130b 为 $128/130 \\approx 0.985$
  - 除以 8：把 bit 换算为 byte

例如 Gen4 x4 NVMe SSD：$4 \\times 16 \\times 0.985 \\div 8 \\approx 7.9$
GB/s，与市面 Gen4 SSD 约 7 GB/s 的顺序读速度相符。

## 链路协商与向下兼容

PCIe 设备上电后通过**链路训练**自动协商速率和宽度：

  - 双方先以最低速率 (Gen1) 建立连接，再逐步提升到双方都支持的**最高代际**。
  - 宽度协商为双方都支持的**最大 lane 数**。
  - 因此 Gen4 的显卡插到 Gen3 的插槽上也能工作，只是按 Gen3 速率运行；x16 的卡插到 x8
    的插槽（如果机械上能插入）则只用 8 条 lane。

实际生效的速率和宽度可以用下面的命令查看：

``` bash
sudo lspci -vv -s <BDF> | grep -E "LnkCap|LnkSta"
```

输出中 `LnkCap` 是设备**能力**（最大速率/宽度），`LnkSta` 是**当前状态**，两者不一致说明被降速或降宽（如
`Speed 8GT/s (downgraded)`）。

## 设备寻址与配置空间

  - **BDF**：`Bus:Device.Function`，如 `01:00.0`，唯一标识一个 PCIe 功能。
  - **配置空间**：每个功能有 256 字节（PCIe 扩展到 4 KB）的配置寄存器，包含 Vendor ID、Device
    ID、Class Code、BAR 等。
  - **BAR（Base Address Register）**：设备声明自己需要多大的地址空间，系统把它映射进 CPU 的地址空间，CPU
    就能像访问内存一样访问设备（MMIO）。显存很大时，BAR 大小受限会影响性能，见《[Resizable
    BAR](/0313_Hardware_GPU_iGPU_ResizableBAR)》。
  - **枚举**：系统启动时由固件和操作系统沿 PCIe 树递归扫描，为每个设备分配总线号和地址空间。

## 中断与 DMA

  - **MSI / MSI-X**：设备通过向特定内存地址写数据来触发中断，取代了传统的引脚中断，支持多队列和绑核。NVMe、网卡都依赖它。
  - **DMA**：设备可以直接读写系统内存，不经过 CPU 搬运，是高速 I/O 的基础。IOMMU（如 Intel VT-d）负责对
    DMA 做地址转换和隔离。

## 常见问题与排查

| 现象              | 可能原因                       | 排查方式                                        |
| --------------- | -------------------------- | ------------------------------------------- |
| 显卡/SSD 速度低于预期   | 链路降速或降宽                    | `lspci -vv` 对比 LnkCap 与 LnkSta              |
| NVMe SSD 系统里找不到 | 插槽与 SATA 共享通道被禁用、VMD 未加载驱动 | 查看主板手册、BIOS 的 VMD 设置                        |
| 加速卡显存映射失败       | Above 4G Decoding 未开启      | 开启 BIOS 的 Above 4G Decoding / Resizable BAR |
| 设备掉线            | 信号完整性、供电、转接线               | 检查 `dmesg` 中的 AER 错误报告                      |

表中各列：「现象」是看到的问题，「可能原因」是常见根源，「排查方式」是对应的检查手段。

## Reference

  - [PCI Express - Wikipedia](https://en.wikipedia.org/wiki/PCI_Express)
  - [PCI-SIG Specifications](https://pcisig.com/specifications)
  - [lspci(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/lspci.8.html)
