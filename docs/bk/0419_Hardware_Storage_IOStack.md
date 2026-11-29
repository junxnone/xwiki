-----

| Title     | Hardware Storage IOStack                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:32:28Z`                               |
| Updated @ | `2026-11-29T13:32:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/419) |

-----

# I/O 栈

一次 `read()`
调用看起来只是读几个字节，但数据要从磁盘到达你的变量，**中间经过十几层软件和硬件**：系统调用、虚拟文件系统、页缓存、文件系统、块层、I/O
调度、设备驱动、PCIe、SSD 内部……NVMe SSD 的延迟已经降到几十微秒，**软件栈的开销占比越来越大**，所以 I/O
栈的设计与选择直接影响存储性能。本文以 Linux 为例，梳理 I/O
路径、缓存、异步接口和调优方法。设备本身见《[HDD 与
SSD](/0377_Hardware_Storage_HDDSSD)》《[NVMe](/0378_Hardware_Storage_NVMe)》，文件系统见《[文件系统与持久化](/0435_Hardware_Storage_Filesystem)》。

## 一次读操作的完整路径

``` mermaid
flowchart TB
    APP["应用程序<br/>read() / pread() / mmap"] --> SC["系统调用<br/>用户态 → 内核态"]
    SC --> VFS["VFS 虚拟文件系统<br/>统一接口"]
    VFS --> PC{"页缓存 Page Cache<br/>命中？"}
    PC -->|"命中"| MEM["直接从内存拷贝给应用<br/>约微秒级"]
    PC -->|"缺失"| FS["具体文件系统 ext4 / XFS / Btrfs<br/>文件偏移 → 磁盘块号"]
    FS --> BLK["块层 Block Layer<br/>构造 bio / request，I/O 调度"]
    BLK --> DRV["设备驱动 nvme / scsi / ahci"]
    DRV --> HW["设备：命令队列 → 控制器 → NAND"]
    HW -->|"DMA 写入内存 + 中断"| DRV
    DRV --> PC2["写入页缓存 → 唤醒应用"]
```

图中：

  - 应用通过系统调用进入内核，**VFS 提供统一的文件接口**，具体由 ext4、XFS 等文件系统实现。
  - **页缓存（Page Cache）** 是最关键的一层：**命中则直接返回，完全不碰磁盘**，所以第二次读同一文件通常快得多。
  - 缺失时才走**文件系统 → 块层 → 驱动 → 设备**，把数据读进页缓存，再拷贝给应用。
  - 设备通过 **DMA**
    把数据直接写入内存，完成后发**中断**通知内核，见《[NVMe](/0378_Hardware_Storage_NVMe)》《[PCIe
    基础](/0342_Hardware_PCIe)》。

## 每一层的延迟量级

| 层次          | 典型延迟              | 说明                                                                       |
| ----------- | ----------------- | ------------------------------------------------------------------------ |
| 系统调用        | 约 0.1\~1 μs       | 用户 / 内核切换；有侧信道缓解（如 KPTI）时更高，见《[CPU 安全与侧信道](/0418_Hardware_CPU_Security)》 |
| 页缓存命中       | 约 1 μs 以下 \~ 数 μs | 一次内存拷贝，见《[内存带宽与延迟](/0373_Hardware_Memory_Bandwidth)》                     |
| 文件系统 + 块层   | 约数 μs             | 地址映射、请求构造、调度                                                             |
| NVMe SSD 设备 | 约 10\~100 μs      | 闪存读取的物理延迟，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》                  |
| 机械硬盘        | 约 5\~15 ms        | 寻道 + 旋转                                                                  |

表中三列：「层次」是组件，「典型延迟」是数量级，「说明」是补充。**对 NVMe 来说软件栈（数 μs \~ 十余
μs）已经是设备延迟的相当比例**，所以出现了绕过内核的技术（见下文）。

## 缓冲 I/O 与直接 I/O

| 方式                     | 做法                          | 优点                 | 缺点                                                       | 适用                      |
| ---------------------- | --------------------------- | ------------------ | -------------------------------------------------------- | ----------------------- |
| **缓冲 I/O（默认）**         | 经过页缓存；写入先进入缓存（"脏页"），由内核稍后写回 | 重复读极快；小写合并；预读      | 内存被占用；`write()` 返回不代表落盘；与应用自己的缓存重复                       | 大多数应用                   |
| **直接 I/O（`O_DIRECT`）** | **绕过页缓存**，数据直接在用户缓冲区与设备间传输  | 不污染缓存；延迟可预测；避免双重缓存 | **要求地址和长度按扇区（通常 512 B / 4 KB）对齐**；没有预读和合并，**需要应用自己管理缓存** | 数据库（自带缓冲池）、大文件顺序读写、基准测试 |
| **`mmap`**             | 把文件映射到进程地址空间，访问时按需缺页加载      | 编程简单，零拷贝           | 缺页开销；对页缓存和回写行为控制弱                                        | 随机读取大文件、只读数据            |

表中各列：「方式」是类型，「做法」是实现，「优点」「缺点」是取舍，「适用」是场景。

### 持久化：fsync

`write()` 成功只表示**数据进了页缓存**，**断电可能丢失**：

``` c
write(fd, buf, len);      // 数据在页缓存里，尚未保证落盘
fsync(fd);                // 阻塞，直到数据（和必要的元数据）写到稳定存储
fdatasync(fd);            // 只刷数据与必需的元数据，比 fsync 稍快
```

  - **`fsync` 很贵**：要等设备确认写入，延迟是 SSD 的写延迟（几十到几百 μs），HDD
    则是毫秒级；数据库的**提交延迟**主要由它决定。
  - 消费级 SSD 可能有**易失的写缓存**，需要**断电保护（电容）** 的企业级盘才能真正保证 `fsync`
    后数据安全，见《[HDD 与 SSD](/0377_Hardware_Storage_HDDSSD)》。
  - 脏页会按时间和比例由内核**后台回写**：`vm.dirty_background_ratio`、`vm.dirty_ratio`、`vm.dirty_expire_centisecs`
    控制。

## 页缓存与预读

  - **页缓存**用空闲内存缓存文件内容，**内存越多，缓存命中越高**；`free -h` 里的 `buff/cache`
    就是它，需要时可被回收，**不是"内存泄漏"**。
  - **预读（Readahead）**：检测到顺序访问时，内核**提前读取后续数据**，把磁盘延迟隐藏起来。随机访问会关闭预读。

<!-- end list -->

``` bash
cat /sys/block/nvme0n1/queue/read_ahead_kb         # 预读大小（KB）
sudo blockdev --getra /dev/nvme0n1                 # 同上（单位：512 字节扇区）
echo 3 | sudo tee /proc/sys/vm/drop_caches         # 清空页缓存（测试冷读性能用，慎用于生产）
posix_fadvise(fd, 0, 0, POSIX_FADV_SEQUENTIAL)     # 程序提示访问模式（SEQUENTIAL / RANDOM / WILLNEED / DONTNEED）
```

## 块层与 I/O 调度

现代 Linux 使用 **blk-mq（多队列块层）**：**每个 CPU
核心有自己的提交队列，映射到设备的硬件队列**，避免多核争用同一个队列的锁，与
NVMe 的多队列设计对应，见《[NVMe](/0378_Hardware_Storage_NVMe)》。

| I/O 调度器       | 行为                   | 适合                                |
| ------------- | -------------------- | --------------------------------- |
| `none`        | 不排序、不合并（只做最基本的合并）    | **NVMe SSD**（设备自己内部高度并行，调度反而增加开销） |
| `mq-deadline` | 给每个请求设置截止时间，防止饥饿；读优先 | 机械硬盘、SATA SSD、通用                  |
| `kyber`       | 以目标延迟自适应调节队列深度       | 快速设备的延迟控制                         |
| `bfq`         | 按进程公平分配带宽，交互响应好      | 桌面、多用户、机械硬盘                       |

表中三列：「I/O 调度器」是名称，「行为」是策略，「适合」是场景。

``` bash
cat /sys/block/nvme0n1/queue/scheduler            # 当前调度器，方括号内为选中项
echo none | sudo tee /sys/block/nvme0n1/queue/scheduler
cat /sys/block/nvme0n1/queue/nr_requests          # 队列深度上限
```

## 同步与异步 I/O

| 接口                       | 机制                                                                            | 特点                                         |
| ------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------ |
| **同步（`read` / `write`）** | 调用线程**阻塞**直到完成                                                                | 简单；要靠多线程获得并发                               |
| **POSIX AIO（glibc）**     | 用线程池模拟异步                                                                      | 不是真异步，性能一般                                 |
| **libaio（`io_submit`）**  | 内核原生异步，**但仅对 `O_DIRECT` 真正异步**                                                | 数据库常用，有局限                                  |
| **io\_uring**            | **一对共享内存环形队列**（提交队列 SQ、完成队列 CQ），用户态与内核共享，**一次系统调用可提交一批请求，甚至零系统调用**（SQPOLL 模式） | 缓冲与直接 I/O、文件、网络都支持；**低开销、高并发**，Linux 5.1 起 |

表中三列：「接口」是名称，「机制」是实现，「特点」是性能与限制。

``` mermaid
sequenceDiagram
    participant A as 应用
    participant SQ as 提交队列 SQ（共享内存）
    participant K as 内核
    participant CQ as 完成队列 CQ（共享内存）
    A->>SQ: 1. 写入 N 个 I/O 请求（无系统调用）
    A->>K: 2. 一次 io_uring_enter()（或内核线程轮询，连这一步都省掉）
    K->>K: 3. 并发执行这些 I/O
    K->>CQ: 4. 完成后写入结果条目
    A->>CQ: 5. 直接从共享内存读取完成结果（无系统调用）
```

图中：

  - 应用在**共享内存**里批量提交请求，**用一次系统调用通知内核**；内核完成后把结果写入完成队列，应用直接读取，**避免每个请求一次系统调用**。
  - 这与 NVMe 自身的提交 / 完成队列模型类似，因此 **io\_uring + NVMe** 能达到很高的 IOPS。

### 队列深度决定吞吐

SSD 内部有多个闪存通道并行，需要足够多的并发请求才能打满：

$$ \\text{IOPS} \\approx \\frac{\\text{QD}}{\\text{Latency}} $$

其中 $\\text{QD}$ 是同时在途的请求数（队列深度），$\\text{Latency}$
是单个请求的延迟，见《[NVMe](/0378_Hardware_Storage_NVMe)》。**同步
I/O 每个线程的 QD = 1**，要达到几十万 IOPS 需要数十个线程，或者用 io\_uring / libaio
在一个线程里保持较高的 QD。

## 绕过内核：用户态 I/O

当内核栈的数 μs 开销成为瓶颈时：

| 技术                               | 做法                                                                                    | 代价                                  |
| -------------------------------- | ------------------------------------------------------------------------------------- | ----------------------------------- |
| **SPDK**                         | **用户态 NVMe 驱动**，轮询模式，零拷贝，绕过内核                                                         | 独占设备，**CPU 核心 100% 轮询**，无文件系统，需自己管理 |
| **io\_uring + SQPOLL / polling** | 内核线程或应用轮询完成，不依赖中断                                                                     | 消耗 CPU 换低延迟                         |
| **NVMe 直通 / SR-IOV 虚拟机**         | 设备直接交给虚拟机，见《[虚拟化硬件支持](/0417_Hardware_CPU_Virtualization)》                             | 需要 IOMMU 支持                         |
| **DAX（直接访问）**                    | 对**持久内存 / CXL 内存**绕过页缓存，直接用 load / store 访问，见《[CXL 与内存扩展](/0422_Hardware_Memory_CXL)》 | 需要硬件支持                              |

表中三列：「技术」是名称，「做法」是机制，「代价」是限制。

## 观察与诊断

``` bash
iostat -x 1                           # 设备级：r/s w/s、await、aqu-sz（平均队列长度）、%util
iotop -o                              # 按进程显示 I/O 带宽
pidstat -d 1                          # 每进程的 I/O
sudo biolatency-bpfcc                 # eBPF：块 I/O 延迟直方图（bcc 工具）
sudo biosnoop-bpfcc                   # 逐个 I/O 的进程、延迟
sudo blktrace -d /dev/nvme0n1 -o - | blkparse -i -     # 块层事件追踪
vmstat 1                              # 观察 b（阻塞进程）、wa（I/O 等待）
cat /proc/pressure/io                 # PSI：I/O 压力
```

`iostat -x` 的关键列：

| 列                              | 含义                   | 判断                                         |
| ------------------------------ | -------------------- | ------------------------------------------ |
| `r/s`、`w/s`                    | 每秒读写请求数（IOPS）        | 与设备能力对比                                    |
| `rkB/s`、`wkB/s`                | 读写吞吐                 | 与设备带宽对比                                    |
| `await`（或 `r_await`、`w_await`） | **每个请求的平均响应时间（含排队）** | SSD 上超过几 ms 就要注意                           |
| `aqu-sz`                       | 平均队列长度               | 反映并发度                                      |
| `%util`                        | 设备繁忙时间占比             | **对 NVMe 这类高并行设备，100% 不代表饱和**，因为它能同时处理多个请求 |

表中三列：「列」是字段，「含义」是说明，「判断」是怎么看。系统整体观测方法见 [Linux
RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap) 的"性能与排错
→ 磁盘与 I/O"，工具如
[iostat](https://junxnone.github.io/linux/#/0045_Tools_OS_iostat)。

## 基准与调优

``` bash
# fio：随机读，4 KB，队列深度 32，直接 I/O，4 个作业
fio --name=randread --filename=/dev/nvme0n1 --rw=randread --bs=4k \
    --ioengine=io_uring --iodepth=32 --numjobs=4 --direct=1 \
    --runtime=30 --time_based --group_reporting
```

| 问题              | 可能原因                   | 做法                                                           |
| --------------- | ---------------------- | ------------------------------------------------------------ |
| 顺序读写慢           | 预读太小、块大小太小、单线程         | 增大 `read_ahead_kb`；块大小 128 KB\~1 MB；多线程 / 提高队列深度             |
| 随机 IOPS 低       | 队列深度不足；调度器不合适；中断集中在少数核 | 提高 `iodepth` / 作业数；NVMe 用 `none`；检查中断亲和性（`/proc/interrupts`） |
| `fsync` 慢、提交延迟大 | 设备写延迟高、无掉电保护缓存         | 换企业级 SSD；批量提交（组提交）；关注文件系统日志模式                                |
| 延迟抖动            | 垃圾回收、回写风暴、页缓存回收        | 限制脏页比例；留出 SSD 过度预留；IO 隔离                                     |
| CPU 占用高但吞吐上不去   | 内核栈开销、中断、拷贝            | io\_uring、大块 I/O、`O_DIRECT`、绑核；评估 SPDK                       |
| 缓存命中率低          | 内存不足、工作集太大             | 增加内存；应用层缓存；检查 `free` 的 `buff/cache`                          |
| 容器 / 虚拟机里 I/O 差 | 共享设备争用、虚拟化开销           | 限速与隔离（cgroup `io.max`），使用 virtio / 直通                        |

表中三列：「问题」是现象，「可能原因」是根源，「做法」是处理。

## 相关文章

  - 文件系统的选择与持久化见《[文件系统与持久化](/0435_Hardware_Storage_Filesystem)》。
  - SSD 内部机制见《[SSD 内部：FTL 与垃圾回收](/0436_Hardware_Storage_FTL)》。
  - 内核视角的文件系统与存储，见 [Linux
    RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)
    的"内核基础"一章。

## Reference

  - [Linux Storage Stack
    Diagram](https://www.thomas-krenn.com/en/wiki/Linux_Storage_Stack_Diagram)
  - [io\_uring - Efficient I/O with io\_uring (Jens
    Axboe)](https://kernel.dk/io_uring.pdf)
  - [Block layer - Linux Kernel
    Documentation](https://docs.kernel.org/block/index.html)
  - [fio - Flexible I/O Tester](https://fio.readthedocs.io/)
  - [SPDK - Storage Performance Development Kit](https://spdk.io/)
