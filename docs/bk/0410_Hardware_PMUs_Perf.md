-----

| Title     | Hardware PMUs Perf                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:37Z`                               |
| Updated @ | `2026-11-29T13:20:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/410) |

-----

# perf 使用实战

**`perf`** 是 Linux
内核自带的性能分析工具，建立在硬件性能计数器（PMU）和内核追踪点之上。**一条命令就能回答"程序慢在哪""CPU
在等什么"**：统计整体指标（IPC、缓存缺失、分支预测失败）、采样找出热点函数和指令、生成火焰图、追踪调度与系统调用。PMU
的原理见《[PMUs](/0243_Hardware_PMUs)》，本文是**实战手册**。

## 工具与权限

``` bash
# Ubuntu / Debian
sudo apt install linux-tools-common linux-tools-$(uname -r)

# 非 root 使用需要放宽限制（0 或 1：允许用户态与内核态采样；2 仅用户态；-1 无限制）
cat /proc/sys/kernel/perf_event_paranoid
sudo sysctl -w kernel.perf_event_paranoid=1
sudo sysctl -w kernel.kptr_restrict=0          # 允许解析内核符号
```

  - **perf 版本要与内核版本匹配**，否则可能缺少新 CPU 的事件定义。
  - 在**虚拟机**里，如果宿主机没有开放 PMU
    虚拟化，只能使用软件事件（`cpu-clock`、`page-faults`），硬件事件显示
    `<not supported>`。
  - 在**容器**里需要给予 `--cap-add=SYS_ADMIN`（或 `--privileged`）并放宽
    `perf_event_paranoid`。

## 常用子命令

| 子命令                           | 作用                         | 典型场景                                                         |
| ----------------------------- | -------------------------- | ------------------------------------------------------------ |
| `perf list`                   | 列出本机支持的事件与预定义指标            | 查有哪些事件可用                                                     |
| `perf stat`                   | **计数**：运行结束后输出事件总数与衍生指标    | 整体评估：IPC、缺失率                                                 |
| `perf record` + `perf report` | **采样**：定期记录当前指令与调用栈，之后汇总分析 | 找热点函数                                                        |
| `perf top`                    | 实时显示当前系统最占 CPU 的函数         | 线上快速观察                                                       |
| `perf annotate`               | 把采样结果对应到汇编 / 源码行           | 定位热点指令                                                       |
| `perf c2c`                    | 缓存行共享分析                    | 找伪共享、真共享，见《[缓存一致性 MESI](/0370_Hardware_CPU_Cache_Coherence)》 |
| `perf mem`                    | 访存采样（地址、延迟）                | 分析内存访问模式                                                     |
| `perf lock`                   | 锁争用统计                      | 排查锁热点，见《[原子操作与锁](/0409_Hardware_CPU_Atomics)》                |
| `perf sched`                  | 调度延迟分析                     | 排查唤醒延迟、调度抖动                                                  |
| `perf trace`                  | 系统调用追踪，类似 `strace` 但开销小    | 追踪系统调用耗时                                                     |
| `perf diff`                   | 对比两次采样数据                   | 优化前后对比                                                       |
| `perf script`                 | 导出原始采样记录                   | 生成火焰图、自定义处理                                                  |

表中三列：「子命令」是名称，「作用」是功能，「典型场景」是使用情境。

## 第一步：perf stat 看整体指标

``` bash
perf stat -e cycles,instructions,branches,branch-misses,\
L1-dcache-load-misses,LLC-load-misses ./app

# 更详细（-d 逐级增加指标）
perf stat -d -d -d ./app
```

示例输出：

``` 
 Performance counter stats for './app':

     5,210,432,118      cycles
     9,874,123,456      instructions              #    1.90  insn per cycle
     1,820,334,551      branches
        21,034,998      branch-misses             #    1.16% of all branches
        98,332,011      L1-dcache-load-misses
         4,120,773      LLC-load-misses

       1.732 seconds time elapsed
```

读法：

| 指标                    | 数值示例  | 判断                                                                               |
| --------------------- | ----- | -------------------------------------------------------------------------------- |
| `insn per cycle`（IPC） | 1.90  | 现代核心峰值约 4\~6，**低于 1 通常说明被访存或依赖卡住**，见《[超标量与乱序执行](/0360_Hardware_CPU_Superscalar)》 |
| `branch-misses` 占比    | 1.16% | 常见程序 1%\~3%，**超过 5% 就值得优化**，见《[分支预测](/0219_Hardware_CPU_BP)》                     |
| LLC 缺失                | 4.1M  | 结合每千条指令缺失数（MPKI）判断：4.1M / 9874M × 1000 ≈ 0.42，较低                                 |

表中三列：「指标」是名称，「数值示例」是上面输出的值，「判断」是怎么看。MPKI、CPI
等衍生指标的公式见《[PMUs](/0243_Hardware_PMUs)》。

### 常用选项

| 选项                  | 作用                                                     |
| ------------------- | ------------------------------------------------------ |
| `-p PID` / `-t TID` | 附加到已运行的进程 / 线程                                         |
| `-a`                | 统计整个系统（所有 CPU），常配合 `sleep 10`                          |
| `-C 0-3`            | 只统计指定 CPU                                              |
| `-I 1000`           | 每 1000 ms 输出一次**区间统计**，观察随时间的变化                        |
| `-r 5`              | 重复运行 5 次，输出均值与方差                                       |
| `-e event1,event2`  | 指定事件，可加修饰符 `:u`（仅用户态）、`:k`（仅内核态）                       |
| `-M TopdownL1`      | 使用预定义的指标组（如 TMA 一级分类）                                  |
| `--topdown`         | Intel 的自顶向下分析，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》 |

``` bash
# 例：观察系统 10 秒内每秒的 IPC 变化
perf stat -a -I 1000 -e cycles,instructions sleep 10

# 例：TMA 一级分类
perf stat -M TopdownL1 ./app
```

**事件数量超过硬件计数器数量时，perf 会多路复用**（输出末尾显示百分比，如
`(66.67%)`），数值是估算，需要精确时减少同时统计的事件数。

## 第二步：perf record 找热点

``` bash
# 采样 CPU 周期，记录调用栈
perf record -F 999 -g ./app
perf report                          # 交互式查看
perf report --stdio | head -50       # 文本输出
```

| 选项                       | 作用                                           |
| ------------------------ | -------------------------------------------- |
| `-F 999`                 | 采样频率，每秒约 999 次；太高会扰动程序，通常 99\~4999           |
| `-g`                     | 记录调用栈（默认使用帧指针）                               |
| `--call-graph dwarf`     | 用 DWARF 调试信息展开栈，**适用于没有帧指针的优化程序**，开销大、数据多    |
| `--call-graph lbr`       | 用 Intel LBR（分支记录）展开栈，开销低、精度好，仅部分 CPU         |
| `-e cycles:pp`           | 使用精确采样（PEBS），减少"滑移"，`:p`、`:pp`、`:ppp` 精度逐级提高 |
| `-a`                     | 全系统采样                                        |
| `-p PID --` + `sleep 30` | 对运行中的进程采样 30 秒                               |

编译时要让 perf 能看清调用关系：

``` bash
gcc -O2 -g -fno-omit-frame-pointer app.c -o app      # 保留帧指针和调试符号
```

  - 缺少符号时报告里只有地址或 `[unknown]`，需要保留符号表（不要 `strip`），并安装调试符号包。
  - **内联**会让热点函数"消失"，要看调用栈或用 `perf annotate`。

### 看懂 perf report

    Overhead  Command  Shared Object  Symbol
      38.2%   app      app            [.] matmul_kernel
      12.5%   app      libc.so.6      [.] memcpy
       6.1%   app      [kernel]       [k] clear_page_erms

  - `Overhead` 是该符号占总采样的比例，**占比最高的就是热点**；
  - `[.]` 是用户态，`[k]` 是内核态；
  - 按 `a` 对热点函数查看**汇编标注**，看哪几条指令占比最高；
  - 热点集中在**某条 `load` 指令之后**，往往说明这条 load 缺失缓存，指令本身并没有问题（采样滑移的体现）。

## 第三步：火焰图

**火焰图**把采样的调用栈汇总成一张图：横向宽度表示占用的比例，纵向是调用栈深度，**一眼看出时间花在哪条调用路径上**。

``` bash
perf record -F 99 -g -- ./app
perf script > out.perf

# 使用 Brendan Gregg 的 FlameGraph 工具（git clone https://github.com/brendangregg/FlameGraph）
./FlameGraph/stackcollapse-perf.pl out.perf | ./FlameGraph/flamegraph.pl > flame.svg
```

在浏览器里打开 `flame.svg`：

  - \*\*最宽的"平台"\*\*是热点；
  - 点击方块可以放大；
  - 也可以用图形化的 `hotspot`、`speedscope`、VTune 的调用图代替。

## perf top：实时观察

``` bash
sudo perf top                         # 系统级实时热点
sudo perf top -p $(pidof app)         # 只看某个进程
sudo perf top -e cache-misses         # 按缓存缺失排序
```

适合线上快速确认"现在什么在吃 CPU"，不适合精细分析。

## 几个常见问题的排查配方

| 问题           | 命令                                                           | 观察                                              |
| ------------ | ------------------------------------------------------------ | ----------------------------------------------- |
| 程序整体慢，不知道为什么 | `perf stat -d ./app`                                         | IPC 低 + LLC 缺失高 → 访存受限；IPC 低 + 分支缺失高 → 分支问题     |
| 想知道时间花在哪个函数  | `perf record -g` → `perf report`                             | 占比最高的函数                                         |
| 怀疑伪共享 / 锁争用  | `perf c2c record` → `perf c2c report`                        | 被多核争抢的缓存行与代码位置                                  |
| 怀疑页缺失 / TLB  | `perf stat -e dTLB-load-misses,page-faults`                  | 缺失多考虑大页，见《[大页](/0375_Hardware_Memory_HugePage)》 |
| 怀疑调度延迟 / 抖动  | `perf sched record` → `perf sched latency`                   | 唤醒到运行的延迟                                        |
| 优化前后对比       | `perf record -o before.data` / `-o after.data` → `perf diff` | 各函数占比的变化                                        |
| 想知道系统调用耗时    | `perf trace -s ./app`                                        | 各系统调用的次数与耗时汇总                                   |
| 估算程序的能耗      | `perf stat -e power/energy-pkg/ ./app`                       | 见《[RAPL 功耗](/0398_Hardware_PMUs_RAPL)》          |

表中三列：「问题」是需求，「命令」是方法，「观察」是看什么。

## 事件名与微架构

  - 通用事件（`cycles`、`instructions`、`branch-misses`）在多数平台都可用；
  - **平台特定的事件**（如 Intel 的 `mem_load_retired.l3_miss`、AMD 的对应事件）用 `perf
    list` 查看，不同微架构名称不同；
  - 事件含义以 Intel SDM、`perfmon` 事件库（<https://perfmon-events.intel.com>）为准；
  - 想用 Intel 预定义的指标，可以安装 `pmu-tools` 的 `toplev`，或使用 `perf stat -M`。

## 局限与陷阱

| 陷阱          | 说明                                                   | 对策                                                                                        |
| ----------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 采样滑移（skid）  | 中断时指令已多执行几条，热点可能落在"下一条"指令上                           | 使用 `:pp` / `:ppp` 精确事件                                                                    |
| 观测者效应       | 采样频率过高扰动程序                                           | 99\~999 Hz 通常足够                                                                           |
| 内联与优化       | 热点函数被内联、被尾调用优化，栈不完整                                  | `-fno-omit-frame-pointer`、`--call-graph dwarf`                                            |
| JIT / 解释型语言 | 符号不在二进制里                                             | 使用 `perf-<pid>.map` 或语言自带的 perf 支持（如 Python 3.12 的 perf trampoline，Java 的 perf-map-agent） |
| 多路复用        | 事件太多时数值为估算                                           | 减少事件、分多次测                                                                                 |
| 超线程         | 两个线程共享计数器，部分事件按物理核统计，见《[超线程](/0295_Hardware_CPU_HT)》 | 绑核到物理核或关闭 SMT 对比                                                                          |
| 频率变化        | 周期数受频率影响，不等于时间                                       | 同时记录频率，见《[turbostat](/0399_Hardware_PMUs_Turbostat)》                                      |

表中三列：「陷阱」是问题，「说明」是原因，「对策」是做法。

## 相关工具与资料

  - Intel VTune 提供图形化的同类分析，见
    [VTune](https://junxnone.github.io/opt/#/0006_Tools_Vtune)、[TMA](https://junxnone.github.io/opt/#/0047_OPT_TMA)。
  - Linux 系统性能全局观测与排错见 [Linux
    RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)
    的"性能与排错"一章。
  - 性能分析的整体流程见《[性能分析与基准](/0405_Hardware_Perf)》，程序优化路线见 [opt 的
    RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)。

## Reference

  - [perf Wiki](https://perf.wiki.kernel.org/)
  - [Brendan Gregg: perf
    Examples](https://www.brendangregg.com/perf.html)
  - [FlameGraph - GitHub](https://github.com/brendangregg/FlameGraph)
  - [perf(1) - man
    page](https://man7.org/linux/man-pages/man1/perf.1.html)
  - [Intel perfmon events](https://perfmon-events.intel.com/)
