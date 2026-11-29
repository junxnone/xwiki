-----

| Title     | Hardware Memory                                    |
| --------- | -------------------------------------------------- |
| Created @ | `2021-11-11T12:14:04Z`                             |
| Updated @ | `2026-11-29T11:46:54Z`                             |
| Labels    | \`\`                                               |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/4) |

-----

# Memory

![image](media/bb53e057210eda774a9af1f8c9ab4681680772f9.png)
![image](media/180cc1d5ce93820a83335594956feec0bfd65b4b.png)

**内存（Memory）泛指计算机中存放程序和数据的存储器**。CPU
要处理的所有指令和数据，都要先放进内存，而内存的速度和容量直接决定了程序能跑多快、能处理多大的数据。上面两张图展示了存储器的层次结构：越靠近
CPU 越快、越小、越贵。

  - Access Methods
      - Random Access
      - Sequential Access
      - Direct Access
  - Main Memory
      - RAM: Random Access Memory
          - DRAM: Dynamic RAM
          - SRAM: Static RAM
          - NVRAM: Non-Volatile RAM
      - ROM: Read Only Memory

## 访问方式

| 方式                      | 含义                    | 例子                  |
| ----------------------- | --------------------- | ------------------- |
| 随机访问（Random Access）     | 访问任何一个位置的时间基本相同，与位置无关 | 内存 RAM、SSD          |
| 顺序访问（Sequential Access） | 必须按顺序经过前面的数据才能到达目标    | 磁带                  |
| 直接访问（Direct Access）     | 先直接定位到大致区域，再在区域内顺序查找  | 机械硬盘（磁头先寻道，再等待扇区转到） |

表中三列：「方式」是类型，「含义」是特点，「例子」是典型设备。**主存叫"随机访问存储器"，是因为访问时间与地址无关**，而不是"随机"访问。

## 主存的类型

| 类型    | 全称               | 易失性      | 特点                           | 用途                                            |
| ----- | ---------------- | -------- | ---------------------------- | --------------------------------------------- |
| DRAM  | Dynamic RAM      | 易失（断电丢失） | 每比特一个晶体管加一个电容，需要定期刷新，密度大、便宜  | 主存（内存条）、显存、HBM                                |
| SRAM  | Static RAM       | 易失       | 每比特约 6 个晶体管，不需要刷新，速度快、面积大、昂贵 | CPU 缓存、寄存器堆                                   |
| NVRAM | Non-Volatile RAM | **非易失**  | 断电后数据保留，如闪存、MRAM、相变存储        | 固件存储、持久内存                                     |
| ROM   | Read Only Memory | 非易失      | 只读或极少写入（现多为可擦写的闪存）           | 存放固件，如 BIOS/UEFI，见《[UEFI](/0343_X_BIOS_UEFI)》 |

表中各列：「类型」「全称」是名称，「易失性」指断电后数据是否保留，「特点」说明原理，「用途」是典型位置。

## 存储层次与各层的速度

| 层次          | 技术      | 典型容量           | 典型延迟         |
| ----------- | ------- | -------------- | ------------ |
| 寄存器         | 触发器     | 几百字节           | \< 1 ns      |
| 缓存 L1/L2/L3 | SRAM    | KB \~ 数百 MB    | 约 1\~20 ns   |
| 主存          | DRAM    | GB \~ TB       | 约 70\~100 ns |
| 固态硬盘        | NAND 闪存 | 数百 GB \~ 数十 TB | 约 10\~100 μs |
| 机械硬盘        | 磁盘      | TB 级           | 约 5\~15 ms   |

表中四列：「层次」是存储级别，「技术」是实现方式，「典型容量」「典型延迟」是数量级。**每往下一层，容量大约增加 10~~1000
倍，延迟也增加 10~~1000 倍**，程序的性能很大程度上取决于数据落在哪一层，详见《[L1 L2 L3
缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)》。

## 内存系统的组成

``` mermaid
flowchart LR
    CPU[CPU 核心] --> CACHE[缓存 L1/L2/L3]
    CACHE --> MC[内存控制器<br/>集成在 CPU 内]
    MC -->|通道 0| DIMM0[内存条]
    MC -->|通道 1| DIMM1[内存条]
    CPU -.->|虚拟地址 → 物理地址| MMU[MMU + TLB]
```

图中：

  - 核心的访存请求先经过**缓存**，缺失后才到达**内存控制器**；内存控制器现已集成在 CPU 内部。
  - 内存控制器通过**多个通道**连接内存条，通道越多，总带宽越高。
  - 程序使用的是**虚拟地址**，由 **MMU 和 TLB** 翻译成物理地址后才能访问内存，见《[虚拟内存与
    TLB](/0374_Hardware_Memory_VirtualMemory)》。

## 深入阅读

| 主题                   | 文章                                                                                                                                                                                              |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| DRAM 原理、DDR 各代、通道、时序 | [DDR 与通道](/0372_Hardware_Memory_DDR)                                                                                                                                                            |
| 带宽、延迟与内存级并行          | [内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)                                                                                                                                                      |
| 虚拟地址、页表、TLB          | [虚拟内存与 TLB](/0374_Hardware_Memory_VirtualMemory)                                                                                                                                                |
| 大页与 TLB 覆盖范围         | [大页](/0375_Hardware_Memory_HugePage)                                                                                                                                                            |
| 堆叠式高带宽内存             | [HBM](/0376_Hardware_Memory_HBM)                                                                                                                                                                |
| 缓存层次、缓存行、一致性、替换      | [L1 L2 L3 缓存层次](/0368_Hardware_CPU_Cache_Hierarchy)、[Cache Line](/0369_Hardware_CPU_Cache_Line)、[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)、[缓存替换策略](/0371_Hardware_CPU_Cache_Replacement) |
| 多路服务器的内存             | [NUMA](/0158_Hardware_NUMA)                                                                                                                                                                     |
| 持久存储                 | [存储](/0312_Hardware_Storage)                                                                                                                                                                    |

表中两列：「主题」是内容方向，「文章」是对应的链接。

## Reference

  - [What Every Programmer Should Know About
    Memory](https://www.akkadia.org/drepper/cpumemory.pdf)
  - [Computer memory -
    Wikipedia](https://en.wikipedia.org/wiki/Computer_memory)
  - [Memory hierarchy -
    Wikipedia](https://en.wikipedia.org/wiki/Memory_hierarchy)
