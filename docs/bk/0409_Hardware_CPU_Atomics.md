-----

| Title     | Hardware CPU Atomics                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T13:20:33Z`                               |
| Updated @ | `2026-11-29T13:20:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/409) |

-----

# 原子操作与锁

**原子操作（Atomic Operation）**
是"不可被打断"的读-改-写：要么完整完成、要么完全没发生，其他核心永远看不到中间状态。它是所有同步原语（互斥锁、自旋锁、信号量、无锁数据结构）的硬件基础。理解原子指令在硬件上怎么实现、代价有多大，才能判断一个并发设计为什么慢。内存序见《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》，缓存一致性见《[缓存一致性
MESI](/0370_Hardware_CPU_Cache_Coherence)》。

## 为什么普通读写不行

多个线程执行 `counter++`，它实际是三步：读 → 加 1 → 写：

    线程 A：读 counter = 5
    线程 B：读 counter = 5
    线程 A：写 counter = 6
    线程 B：写 counter = 6      ← 两次自增只加了 1，丢失更新

要让"读-改-写"整体不可分割，硬件需要提供专门的原子指令。

## 硬件提供的原子原语

| 原语                        | 全称 / 含义                                                        | 代表平台与指令                                    |
| ------------------------- | -------------------------------------------------------------- | ------------------------------------------ |
| **Test-and-Set**          | 读出旧值并把位置为 1                                                    | x86 `xchg`、`lock bts`                      |
| **Fetch-and-Add**         | 原子地加上一个值并返回旧值                                                  | x86 `lock xadd`；Arm LSE `ldadd`            |
| **Compare-and-Swap（CAS）** | **仅当当前值等于期望值时才写入新值**，返回是否成功                                    | x86 `lock cmpxchg`；Arm LSE `cas`           |
| **LL/SC**                 | Load-Linked / Store-Conditional：先"链接加载"，若期间该地址未被他人修改，"条件存储"才成功 | Arm `ldxr`/`stxr`，RISC-V `lr`/`sc`，PowerPC |
| **原子交换**                  | 无条件交换内存与寄存器的值                                                  | x86 `xchg`（隐含 lock）                        |
| **事务内存**                  | 一组访存要么全部提交，要么全部回滚                                              | Intel TSX（RTM / HLE，因安全与可靠性问题已在多数产品上禁用）    |

表中三列：「原语」是名称，「全称 / 含义」是语义，「代表平台与指令」是具体实现。**CAS
是最通用的原语**：几乎所有无锁数据结构都建立在它之上。

### CAS 的典型用法

``` cpp
#include <atomic>

// 无锁的"原子最大值"：用 CAS 循环
void atomic_max(std::atomic<int>& target, int value) {
    int cur = target.load(std::memory_order_relaxed);
    while (value > cur &&
           !target.compare_exchange_weak(cur, value,
                                         std::memory_order_acq_rel,
                                         std::memory_order_relaxed)) {
        // CAS 失败时 cur 被更新为最新值，循环重试
    }
}
```

要点：CAS 失败说明有别的线程抢先修改了，**重新读取最新值再试**，这叫"CAS 循环"或"乐观并发"。

## 原子操作在硬件上怎么实现

``` mermaid
sequenceDiagram
    participant C0 as 核心 0
    participant L as 缓存行（目标地址）
    participant C1 as 核心 1
    C0->>L: 1. 获取该缓存行的独占权（Exclusive / Modified）
    Note over C0,L: 此刻其他核心的副本已失效
    C0->>C0: 2. 读 → 修改 → 写（期间不放出该缓存行）
    C0->>L: 3. 完成，释放
    C1->>L: 4. 之后核心 1 才能获得该缓存行并执行自己的原子操作
```

图中：

  - **核心 0** 先通过缓存一致性协议拿到该地址所在缓存行的**独占权**，这时其他核心的副本都被置为无效，见《[缓存一致性
    MESI](/0370_Hardware_CPU_Cache_Coherence)》。
  - 在整个读-改-写期间，核心 0 **不会响应其他核心对这一行的请求**，从而保证原子性；这种做法叫"**缓存锁（Cache
    Locking）**"，比早期锁住整个总线的方式快得多。
  - 完成后，核心 1 才能把缓存行抢走并执行自己的原子操作。
  - 因此**多个核心对同一个变量做原子操作会被硬件串行化**，缓存行在核心之间来回"乒乓"，是原子操作的主要性能代价。

## 原子操作的代价

| 场景                | 典型代价                        | 说明                                             |
| ----------------- | --------------------------- | ---------------------------------------------- |
| 单线程、数据在 L1、无竞争    | 约 15\~25 个周期（x86 `lock` 指令） | 比普通读写贵，因为含全屏障语义                                |
| 同一核心的两个超线程竞争      | 数十周期                        | 共享 L1，缓存行不用迁移                                  |
| 同一 Socket 的不同核心竞争 | 约 50\~150 个周期               | 缓存行要在核心间迁移                                     |
| 跨 Socket（NUMA 远端） | 数百周期                        | 缓存行要经过 UPI / 互联，见《[NUMA](/0158_Hardware_NUMA)》 |
| 高争用下的吞吐           | 随线程数增加**不升反降**              | 所有线程在争同一缓存行                                    |

表中三列：「场景」是情形，「典型代价」是数量级，「说明」是原因。具体数值随微架构和测试方法而异，这里只给数量级。

## 锁的实现

锁是用原子原语加上"等待策略"构造的：

| 锁类型                       | 实现思路                                        | 优点               | 缺点                                 |
| ------------------------- | ------------------------------------------- | ---------------- | ---------------------------------- |
| **自旋锁（Spinlock）**         | 用原子操作抢一个标志，抢不到就在用户态循环重试                     | 无上下文切换，临界区很短时延迟低 | 空转浪费 CPU，争用高时严重浪费，容易被抢占导致"锁持有者被换出" |
| **互斥锁（Mutex）**            | 先自旋一小会儿，失败后进入内核**睡眠**，由持有者唤醒（Linux `futex`） | 争用大时不浪费 CPU      | 睡眠/唤醒开销大（微秒级）                      |
| **读写锁**                   | 多个读者并发，写者独占                                 | 读多写少时扩展性好        | 写者可能饥饿，读者计数本身也是原子争用点               |
| **票据锁 / MCS 锁**           | 排队：每个等待者在自己的缓存行上自旋                          | **公平、没有缓存行乒乓**   | 实现复杂                               |
| **RCU（Read-Copy-Update）** | 读者无锁读，写者复制后替换，等旧读者退出后回收                     | 读几乎零开销，内核大量使用    | 写者复杂，适用场景有限                        |

表中四列：「锁类型」是名称，「实现思路」是原理，「优点」「缺点」是取舍。

### 简单自旋锁的写法与改进

``` cpp
class SpinLock {
    std::atomic<bool> locked{false};
public:
    void lock() {
        while (true) {
            // 先用普通读"旁观"，不引起缓存行写争用（test-and-test-and-set）
            while (locked.load(std::memory_order_relaxed)) {
                __builtin_ia32_pause();            // x86 的 pause 指令：降低功耗、避免流水线冲刷
            }
            // 看起来空闲了才尝试原子抢占
            if (!locked.exchange(true, std::memory_order_acquire)) return;
        }
    }
    void unlock() { locked.store(false, std::memory_order_release); }
};
```

改进点：

  - **Test-and-Test-and-Set**：先用只读循环等待，**等到变成空闲才发起昂贵的原子写**，避免所有等待者持续争夺缓存行的独占权。
  - **`pause`
    指令**：在自旋等待时降低功耗，并让超线程兄弟获得更多资源，见《[超线程](/0295_Hardware_CPU_HT)》。
  - **acquire / release 语义**：加锁用 acquire，解锁用
    release，保证临界区内的访存不会越过锁边界，见《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》。

## 无锁与等待自由

| 类别                  | 保证                                            |
| ------------------- | --------------------------------------------- |
| **阻塞（Blocking）**    | 用锁实现，持有锁的线程被挂起会导致所有人等待                        |
| **无锁（Lock-free）**   | **总有至少一个线程能在有限步内完成**，不会因某个线程被挂起而整体停滞；个别线程可能饿死 |
| **等待自由（Wait-free）** | **每个线程都能在有限步内完成**，最强，最难实现                     |

表中两列：「类别」是进度保证等级，「保证」是含义。无锁不等于更快：在低争用时锁往往更快，无锁的价值在于**避免优先级反转、死锁和被调度器挂起时的停滞**。

### ABA 问题

CAS 只比较值，不知道值有没有"变过再变回来"：线程 1 读到 A，被打断；线程 2 把 A 改成 B 再改回 A；线程 1 的 CAS
成功了，但**结构已经被改变**（如链表节点被释放又重用）。常见解决方案：

  - 给指针附加**版本号**（双字 CAS，x86 的 `cmpxchg16b`）；
  - 使用**危险指针（Hazard Pointer）** 或 **epoch 回收**避免节点过早重用。

## 减少原子争用的方法

| 方法            | 做法                                                                            | 例子                                        |
| ------------- | ----------------------------------------------------------------------------- | ----------------------------------------- |
| **分片 / 线程局部** | 每个线程用自己的计数器，需要时再汇总                                                            | 每核计数器，`std::atomic` 分片；Linux 的 per-CPU 变量 |
| **批量更新**      | 本地累加，攒一批再原子提交                                                                 | 统计信息每 N 次才写一次共享计数                         |
| **避免伪共享**     | 不同线程的原子变量放在不同缓存行，`alignas(64)`，见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》 | 每个计数器占满一个缓存行                              |
| **缩小临界区**     | 持锁时间尽量短，不做 I/O 或内存分配                                                          | 把重计算移到锁外                                  |
| **读写分离**      | 读多写少用 RCU、读写锁、或"写时复制"                                                         | 配置信息、路由表                                  |
| **NUMA 感知**   | 锁和数据放在使用它的节点附近，分层锁                                                            | 先竞争节点内的锁，再竞争全局锁                           |
| **用更弱的内存序**   | 能证明安全时用 `relaxed` / `acquire`/`release`                                       | 计数器用 `relaxed`                            |

表中三列：「方法」是策略，「做法」是具体操作，「例子」是典型应用。

## 原子操作与 Arm 的 LSE

早期 Arm 只有 LL/SC（`ldxr/stxr`），在高争用时重试多、扩展性差；**ARMv8.1 引入了 LSE（Large
System Extensions）原子指令**（`ldadd`、`cas`、`swp`
等），把读-改-写交给缓存/内存系统在近处执行，**在多核服务器上争用性能显著提升**。编译时需要打开：

``` bash
gcc -O2 -march=armv8.1-a foo.c           # 或 -moutline-atomics，运行时选择 LSE 或 LL/SC
```

见《[指令集 x86 与 ARM](/0355_Hardware_CPU_ISA)》。

## 观察与诊断

``` bash
perf stat -e cycles,instructions,cache-misses ./app     # IPC 偏低、缓存缺失多可能是争用的表现
perf c2c record ./app && perf c2c report                # 找到被多核争抢的缓存行（真共享 / 伪共享）
perf lock record ./app && perf lock report              # 内核 / 用户态锁的争用统计
```

  - 争用严重时，热点常集中在 `lock cmpxchg`、`lock xadd` 指令上，见《[perf
    使用实战](/0410_Hardware_PMUs_Perf)》。
  - TMA 会把等待缓存行的时间归入"后端受限 →
    内存受限"，见《[前端与后端](/0361_Hardware_CPU_FrontBack)》。

## 相关文章

  - 内存序与屏障见《[内存模型与内存序](/0408_Hardware_CPU_MemoryModel)》。
  - 缓存行与伪共享见《[Cache Line](/0369_Hardware_CPU_Cache_Line)》。
  - 多核并行的整体介绍见《[多核与多路](/0363_Hardware_CPU_MultiCore)》，并行编程见
    [OpenMP](https://junxnone.github.io/opt/#/0032_PARA_OpenMP)、[opt 的
    RoadMap](https://junxnone.github.io/opt/#/0077_RoadMap)。

## Reference

  - [Compare-and-swap -
    Wikipedia](https://en.wikipedia.org/wiki/Compare-and-swap)
  - [Load-link/store-conditional -
    Wikipedia](https://en.wikipedia.org/wiki/Load-link/store-conditional)
  - [Spinlock - Wikipedia](https://en.wikipedia.org/wiki/Spinlock)
  - [Is Parallel Programming Hard, And, If So, What Can You Do About It?
    (Paul
    McKenney)](https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html)
  - [std::atomic -
    cppreference](https://en.cppreference.com/w/cpp/atomic/atomic)
