-----

| Title     | Hardware CPU HT                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-10-30T08:24:55Z`                               |
| Updated @ | `2026-11-29T11:37:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/295) |

-----

# Hyper-Threading 超线程

**超线程（Hyper-Threading）是 Intel 对 SMT
技术的命名**：一个物理核心对外表现为两个逻辑核心，**让两个线程共享同一套执行资源**，在其中一个线程因为缓存缺失、分支预测失败或依赖而停顿时，另一个线程可以利用空闲的执行单元，从而提高核心的整体利用率。

  - SMT - `Simultaneous Multi-Threading`
  - Architectural State `x2`
      - General-purpose Registers
      - Control Registers
      - APIC Registers
      - Machine state Registers
  - Execution Resources `x1`

![image](media/b2b67576b45dc7727430ab83f50813c769af92b7.png)

## 为什么需要 SMT

超标量乱序核心的发射宽度很宽（每周期 4\~8
个微操作），但**单个线程很难持续喂满**：它会因为缓存缺失、分支预测失败、依赖链而出现大量空闲槽位，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》。SMT
的思路是**用另一个线程来填补这些空闲槽位**，所需额外的硬件很少，却能明显提升吞吐。

## 哪些资源是复制的，哪些是共享的

``` mermaid
flowchart TB
    subgraph CORE["一个物理核心"]
        subgraph T0["逻辑核心 0"]
            S0[架构状态 0<br/>通用寄存器 · 控制寄存器 · APIC]
        end
        subgraph T1["逻辑核心 1"]
            S1[架构状态 1<br/>通用寄存器 · 控制寄存器 · APIC]
        end
        SH["共享资源<br/>执行单元 · 缓存 L1/L2 · 分支预测器 · TLB · 部分流水线队列"]
        S0 --> SH
        S1 --> SH
    end
```

图中：

  - 每个**逻辑核心**拥有自己独立的**架构状态**（一套寄存器、中断控制器状态等），所以对操作系统来说它们就是两个完整的
    CPU，可以独立调度线程。
  - 两个逻辑核心**共享**执行单元、缓存（L1/L2）、分支预测器、TLB 等微架构资源，所以**不会获得两倍的性能**。
  - 复制架构状态的代价很小（Intel 称在最初的 Pentium 4 实现中增加的芯片面积不到 5%），这是 SMT 性价比高的原因。

| 资源                  | 处理方式           |
| ------------------- | -------------- |
| 通用寄存器、控制寄存器、APIC 状态 | 复制（每线程一份）      |
| 执行单元、ALU、FPU、向量单元   | 共享             |
| L1 / L2 缓存、TLB      | 共享（可能被另一线程挤占）  |
| 分支预测器、BTB           | 共享（预测表可能相互干扰）  |
| 重排序缓冲、调度队列、加载存储队列   | 共享或静态切分，视微架构而定 |

表中两列：「资源」是核心部件，「处理方式」是复制还是共享。**共享部分既带来收益也带来争抢**。

## 性能收益

SMT 的收益取决于单个线程自身"留了多少空隙"：

| 负载类型                                | 开启 SMT 的效果                |
| ----------------------------------- | ------------------------- |
| 访存密集、分支多、有较多停顿的程序（Web 服务、数据库、编译）    | 通常提升 10%\~30%，甚至更多        |
| 计算密集、已经让执行单元接近满载的程序（密集矩阵乘、AVX 向量代码） | 提升很小，甚至因为缓存和执行单元争抢而**下降** |
| 延迟敏感的单线程任务                          | 与另一个线程共享资源，延迟抖动变大         |
| 对线程私有缓存依赖强的程序                       | 两个线程互相挤占缓存，缓存命中率下降        |

表中两列：「负载类型」是场景，「开启 SMT 的效果」是典型表现。粗略地说：

$$ \\text{吞吐提升} = \\frac{IPC\_{\\text{两线程合计}}}{IPC\_{\\text{单线程}}} - 1
$$

其中：

  - $IPC\_{\\text{单线程}}$：该核心只运行一个线程时的每周期指令数
  - $IPC\_{\\text{两线程合计}}$：两个逻辑核心同时运行时，该物理核心合计的每周期指令数
  - 比值大于 1 说明合计吞吐更高；通常在 1.1\~1.3 之间，**不会达到 2**

## 查看是否开启

``` bash
lscpu | grep -E "Thread|Core|Socket"
# Thread(s) per core: 2  -> 超线程开启
# Thread(s) per core: 1  -> 未开启

lscpu -e                     # 同一个 CORE 编号的两个 CPU 互为兄弟线程
cat /sys/devices/system/cpu/cpu0/topology/thread_siblings_list   # 如 0,16
cat /sys/devices/system/cpu/smt/active                           # 1 表示开启
```

Windows 可以在任务管理器 → 性能 → CPU 中查看"内核"与"逻辑处理器"的数量，两者之比为 2 即开启了超线程。

## 开关超线程

| 方式        | 说明                                                                       |
| --------- | ------------------------------------------------------------------------ |
| BIOS 设置   | 关闭 Hyper-Threading / SMT，永久生效，见《[BIOS 常用设置](/0344_X_BIOS_Settings)》      |
| Linux 运行时 | `echo off \| sudo tee /sys/devices/system/cpu/smt/control`，立即关闭兄弟线程，重启恢复 |
| 内核启动参数    | `nosmt`                                                                  |
| 绑核避开      | 不关闭超线程，而是把线程绑在不同的物理核心上，见《[多核与多路](/0363_Hardware_CPU_MultiCore)》          |

表中两列：「方式」是手段，「说明」是做法或影响。**不想关闭但又想独占核心**时，可以只在每个物理核心上固定一个线程。

## 什么时候关闭

  - **HPC / 密集计算**：执行单元已经饱和，SMT 帮助不大，关闭后每个线程拥有完整的核心资源，性能更稳定。
  - **延迟敏感的实时任务**：避免兄弟线程带来的抖动。
  - **性能测试**：需要稳定、可复现的结果时，常固定线程并关闭 SMT。
  - **安全隔离**：见下节。

## 安全考虑

两个逻辑核心共享缓存和微架构状态，因此可能被侧信道利用（如 L1TF、MDS / ZombieLoad
等漏洞）。云环境和多租户系统出于安全考虑，可能**禁止把不同租户的线程放在同一物理核心的两个逻辑核心上，甚至关闭
SMT**，这会带来一定的性能损失。

## 与 Hybrid 架构

在 Intel 的 **Hybrid 架构**（P-Core + E-Core）中：

  - **P-Core 通常支持超线程**（一个 P-Core 对应 2 个逻辑核心），**E-Core 不支持**（一个 E-Core 对应
    1 个逻辑核心），因此逻辑核心总数 = 2 × P-Core 数 + E-Core 数。
  - 操作系统调度时倾向**先使用每个 P-Core 的第一个线程，再使用 E-Core，最后才使用 P-Core
    的第二个线程**，见《[Hybrid
    架构](/0302_Hardware_CPU_Hybrid)》《[Thread
    Director](/0364_Hardware_CPU_Hybrid_ThreadDirector)》。
  - 部分较新的客户端平台（如 Lunar Lake）的 P-Core 不再提供超线程，改用其他方式提升能效。

## Reference

  - [Hyper-threading -
    wikipedia](https://en.wikipedia.org/wiki/Hyper-threading)
  - [hyper-threading.pdf](https://github.com/junxnone/xwiki/files/13202670/hyper-threading.pdf)
  - [Simultaneous multithreading -
    Wikipedia](https://en.wikipedia.org/wiki/Simultaneous_multithreading)
