-----

| Title     | Hardware Memory DDR                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T11:45:42Z`                               |
| Updated @ | `2026-11-29T11:45:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/372) |

-----

# DDR 与通道

**DDR SDRAM（Double Data Rate Synchronous DRAM，双倍数据速率同步动态内存）**
是电脑主存的主流类型。内存的大致分类（RAM、ROM、DRAM、SRAM）见《[Memory](/0004_Hardware_Memory)》，本文讲**DRAM
如何存储数据、DDR 各代的区别、通道与内存条的组织方式**，以及如何计算带宽和延迟。

## DRAM 如何存储一个比特

一个 DRAM 存储单元由 **1 个晶体管 + 1 个电容**组成（1T1C）：电容里有电荷表示 1，没有电荷表示 0。

  - 电容会**漏电**，所以必须定期**刷新（Refresh）**：每隔几十毫秒（典型 64
    ms）读出再写回，刷新期间该区域不能访问，造成性能抖动。
  - 读取是**破坏性**的：读出后电容电荷被放掉，需要立刻写回。
  - 对比 SRAM（缓存使用）：SRAM 每比特用 6 个晶体管，不需要刷新，速度快但面积大、成本高，见《[L1 L2 L3
    缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。

## 内存条的物理层次

``` mermaid
flowchart TB
    CH[通道 Channel<br/>一条独立的 64 位数据总线] --> DIMM[内存条 DIMM]
    DIMM --> RK[Rank<br/>一组同时被选中的芯片]
    RK --> BG[Bank Group / Bank<br/>可以并行操作的存储阵列]
    BG --> ROW[行 Row<br/>激活后进入行缓冲]
    ROW --> COL[列 Column<br/>读写具体数据]
```

图中：

  - **通道（Channel）**：CPU 内存控制器与内存条之间的一条独立总线，传统 DIMM 的数据位宽为 64 位（8
    字节）。多通道可以并行传输。
  - **内存条（DIMM）**：插在主板插槽上的一块内存模块，一个通道可以连一条或多条。
  - **Rank**：同时响应一次访问的一组 DRAM 芯片，一条内存条可以有 1 个、2 个或更多 rank（单面/双面）。
  - **Bank / Bank Group**：每颗芯片内部分成多个 bank，**不同 bank 可以交错并行**，隐藏行激活的延迟。
  - **行与列**：访问时先\*\*激活（Activate）\*\*某一行，把整行读入行缓冲；再对行缓冲读写某一列。**命中已打开的行（row
    hit）很快，需要换行（row miss）则要先预充电再激活，慢得多**。

## DDR 各代对比

| 代际   | 典型数据速率（MT/s）             | 工作电压             | 预取  | 备注                                            |
| ---- | ------------------------ | ---------------- | --- | --------------------------------------------- |
| DDR  | 266\~400                 | 2.5 V            | 2n  | 早期                                            |
| DDR2 | 533\~800                 | 1.8 V            | 4n  |                                               |
| DDR3 | 1066\~2133               | 1.5 V（低压 1.35 V） | 8n  |                                               |
| DDR4 | 2133\~3200（超频可达 4000+）   | 1.2 V            | 8n  | 引入 Bank Group                                 |
| DDR5 | 4800 起（目前常见 5600\~8000+） | 1.1 V            | 16n | 每条内存条含两个独立的 32 位子通道，片内 ECC，电源管理芯片（PMIC）移到内存条上 |

表中各列：「代际」是类型，「典型数据速率」是常见规格，「工作电压」是标准电压，「预取」是每次内部读出的位数倍数，「备注」是关键变化。**各代之间不兼容**，插槽的防呆缺口位置不同。

## MT/s 与 MHz

内存标注常见"DDR5-4800"或"4800 MHz"，其实是**数据速率 4800 MT/s**（每秒 4800 百万次传输）。因为 DDR
在时钟的**上升沿和下降沿各传输一次**，所以实际时钟频率只有数据速率的一半：

$$ f\_{\\text{clk}} = \\frac{R}{2} $$

其中：

  - $f\_{\\text{clk}}$：内存的真实 I/O 时钟频率，单位 MHz
  - $R$：数据速率，单位 MT/s

例如 DDR5-4800：真实时钟 2400 MHz。很多商品标"4800 MHz"，严格说应当写 MT/s。

## 带宽的计算

理论峰值带宽：

$$ BW = N\_{\\text{ch}} \\times W \\times R $$

其中：

  - $BW$：理论带宽，单位 MB/s（或除以 1000 得 GB/s）
  - $N\_{\\text{ch}}$：通道数
  - $W$：每个通道的位宽，**单位字节**（传统 64 位 = 8 字节）
  - $R$：数据速率，单位 MT/s

例如 DDR5-4800 双通道：$2 \\times 8 \\times 4800 = 76800$ MB/s $= 76.8$
GB/s。DDR4-3200 双通道：$2 \\times 8 \\times 3200 = 51.2$
GB/s。**实际可达带宽通常只有理论值的 70%\~90%**，受行切换、刷新、访问模式影响。

DDR5 一条内存条有两个 32 位子通道，总位宽仍是 64 位，所以按"每个 64 位通道"计算结果一致，但并发度更高。

## 时序与真实延迟

内存条上标注的 "CL40-40-40-77" 等就是**时序（Timings）**，以**时钟周期**为单位：

| 参数      | 全称               | 含义                        |
| ------- | ---------------- | ------------------------- |
| CL（tCL） | CAS Latency      | 发出列地址后到数据返回所需的周期数，最常提到的数字 |
| tRCD    | RAS to CAS Delay | 激活一行后，到可以读写该行的列所需周期       |
| tRP     | Row Precharge    | 关闭当前行（预充电）所需周期            |
| tRAS    | Row Active Time  | 一行从激活到可以预充电的最短周期          |

表中三列：「参数」是缩写，「全称」是英文名，「含义」是用途。

时序是**周期数**，真实延迟要除以时钟频率：

$$ t\_{\\text{CL}},\[\\text{ns}\] = \\frac{CL}{f\_{\\text{clk}}} =
\\frac{CL \\times 2000}{R} $$

其中：

  - $t\_{\\text{CL}}$：CAS 延迟对应的真实时间，单位 ns
  - $CL$：时序中的 CL 周期数
  - $R$：数据速率（MT/s），$f\_{\\text{clk}} = R/2$（MHz）

例如 DDR4-3200 CL16：$16 \\times 2000 / 3200 = 10$ ns；DDR5-4800 CL40：$40
\\times 2000 / 4800 \\approx 16.7$ ns。可见**新一代内存的数据速率更高，但 CL 周期数也更大，真实
CAS 延迟不一定更低**，主要优势在带宽。

## 内存条类型

| 类型      | 说明                      | 使用场景                                                            |
| ------- | ----------------------- | --------------------------------------------------------------- |
| UDIMM   | 无缓冲，直接连接                | 台式机                                                             |
| SO-DIMM | 小尺寸 DIMM                | 笔记本、迷你主机                                                        |
| RDIMM   | 带寄存器缓冲，提高可扩展的容量         | 服务器                                                             |
| LRDIMM  | 带负载缩减缓冲                 | 大容量服务器                                                          |
| LPDDR   | 低功耗 DDR，通常焊在主板上         | 手机、轻薄本                                                          |
| ECC     | 带纠错码，能纠正 1 位错误、检测 2 位错误 | 服务器、工作站，见《[Xeon 与 Core 的区别](/0366_Hardware_CPU_Intel_XeonCore)》 |

表中两列：「类型」是名称，「说明」是特点；「使用场景」补充典型用途。

## 内存配置建议

  - **尽量插满所有通道**：双通道平台至少插两条，每个通道一条；插一条只有一半带宽。服务器要按手册的插法平衡各通道。
  - **同型号、同容量成对**：避免降频和不对称。
  - **打开 XMP / EXPO**：内存条出厂标称的频率与时序，在 BIOS 里载入，否则默认只运行在 JEDEC
    标准频率，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》。
  - **多 Rank / 多条会降低可稳定运行的频率**：同样的平台，插 4 条往往比 2 条频率低。

## 查看当前内存配置

``` bash
sudo dmidecode -t memory | grep -E "Size|Type:|Speed|Locator|Manufacturer|Rank"
lshw -short -C memory
```

  - `Speed` 是内存条标称速率，`Configured Memory Speed` 是实际运行速率。
  - Windows 可以用任务管理器 → 性能 → 内存，查看速度、已用插槽；或用 CPU-Z。
  - 通道与插槽的物理对应关系见主板手册，NUMA 节点见《[NUMA](/0158_Hardware_NUMA)》。

## 相关文章

  - 带宽与延迟的实测见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》。
  - 更高带宽的堆叠内存见《[HBM](/0376_Hardware_Memory_HBM)》。

## Reference

  - [DDR SDRAM - Wikipedia](https://en.wikipedia.org/wiki/DDR_SDRAM)
  - [DDR5 SDRAM - Wikipedia](https://en.wikipedia.org/wiki/DDR5_SDRAM)
  - [Dynamic random-access memory -
    Wikipedia](https://en.wikipedia.org/wiki/Dynamic_random-access_memory)
  - [What Every Programmer Should Know About Memory
    (Drepper)](https://www.akkadia.org/drepper/cpumemory.pdf)
