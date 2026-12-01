-----

| Title     | Programing Debug TSan                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:15:52Z`                               |
| Updated @ | `2026-12-01T01:15:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/540) |

-----

# ThreadSanitizer

**数据竞争（data race）**是多线程程序最隐蔽的
bug：两个线程**同时访问同一内存地址，至少一个是写，且没有同步**。它平时不出现，换台机器、加个日志就消失，调试器很难抓到，见
[多线程调试](0531_Programing_Debug_GDB_Thread.md)。\*\*ThreadSanitizer（TSan）\*\*通过编译插桩，在运行时用
**happens-before** 分析检测竞争，**发现问题时直接给出两个冲突访问的栈**，是并发程序最有效的自动化工具。

## 使用

``` bash
gcc -fsanitize=thread -g -O1 -fPIE -pie race.c -o race -pthread
clang -fsanitize=thread -g -O1 race.cpp -o race -pthread
TSAN_OPTIONS=halt_on_error=1:history_size=7:second_deadlock_stack=1 ./race
cmake -S . -B build-tsan -DCMAKE_CXX_FLAGS="-fsanitize=thread -g -O1" -DCMAKE_EXE_LINKER_FLAGS="-fsanitize=thread"
```

``` c
// race.c
#include <pthread.h>
#include <stdio.h>
int counter = 0;
void *worker(void *arg) { for (int i = 0; i < 100000; i++) counter++; return NULL; }   // 无锁并发写
int main(void) {
    pthread_t t1, t2;
    pthread_create(&t1, NULL, worker, NULL); pthread_create(&t2, NULL, worker, NULL);
    pthread_join(t1, NULL); pthread_join(t2, NULL);
    printf("%d\n", counter);       // 期望 200000，实际常更小
}
```

``` text
WARNING: ThreadSanitizer: data race (pid=1234)
  Write of size 4 at 0x5586... by thread T2:
    #0 worker race.c:5 (race+0x...)
  Previous write of size 4 at 0x5586... by thread T1:
    #0 worker race.c:5 (race+0x...)
  Location is global 'counter' of size 4 at 0x5586... (race+0x...)
  Thread T2 (tid=1236, running) created by main thread at:
    #0 pthread_create ...
    #1 main race.c:8
SUMMARY: ThreadSanitizer: data race race.c:5 in worker
```

报告包含：**冲突的两次访问（线程、读/写、栈）**、被访问的变量位置、线程创建处——足以直接定位到哪两处代码缺少同步。

## 修复：同步原语

``` c
pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
void *worker(void *arg) { for (int i = 0; i < 100000; i++) { pthread_mutex_lock(&m); counter++; pthread_mutex_unlock(&m); } return NULL; }

// 或者原子操作（C11）：
#include <stdatomic.h>
atomic_int counter;
... atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed);
```

``` cpp
std::atomic<int> counter{0};            // C++
std::mutex m; { std::lock_guard<std::mutex> g(m); ++shared; }
```

内核中的对应机制见
[自旋锁与互斥锁](https://junxnone.github.io/linux/#/0407_Linux_Kernel_Sync_Lock)、[原子操作与内存屏障](https://junxnone.github.io/linux/#/0409_Linux_Kernel_Sync_Atomic)。

## 原理简述

``` mermaid
flowchart TD
    A["编译器插桩 每次内存访问 与 同步操作"] --> B["运行时记录 每个线程的向量时钟 与 每个内存位置最近访问"]
    B --> C{"两次访问 有冲突 且 无 happens-before 关系?"}
    C -->|"是"| D["报告数据竞争"]
    C -->|"否"| E["正常"]
```

图中：TSan 为每个线程维护**向量时钟**，互斥锁、原子操作、`join`、条件变量等同步点建立 **happens-before**
关系；对同一地址的两次访问，若至少一次为写且**不存在**这种顺序关系，就是竞争——即使**这一次运行没出错**也能发现，因此比"撞运气"高效得多。

## 可检测的问题

| 类型                                 | 说明                                                 |
| ---------------------------------- | -------------------------------------------------- |
| **数据竞争**                           | 主要用途                                               |
| **死锁（锁序反转）**                       | `lock-order-inversion`：线程 A 先 lock a 再 b，B 先 b 再 a |
| 释放被使用的互斥锁、未初始化锁                    | 误用                                                 |
| 线程泄漏、`join` 的问题                    |                                                    |
| 信号处理中调用非异步安全函数                     |                                                    |
| C++ `std::thread`/`atomic`/`mutex` | 支持，并理解 memory\_order                               |

## 局限与注意

| 局限               | 说明                                                                                     |
| ---------------- | -------------------------------------------------------------------------------------- |
| **开销**           | 约 5–15× 时间，5–10× 内存，不适合生产                                                              |
| 只检测**运行到**的路径与交错 | 需要足够的并发测试，压力测试配合                                                                       |
| 不能与 ASan/MSan 同时 | 分开构建，见 [AddressSanitizer](0538_Programing_Debug_ASan.md)                               |
| 要求 64 位且 ASLR 兼容 | 旧内核 `vm.mmap_rnd_bits` 过大会失败，需 `sudo sysctl vm.mmap_rnd_bits=28`                       |
| 误报               | 自制同步（无锁结构、`volatile` 自旋）TSan 不理解，需用 `std::atomic` 或加标注 `__tsan_acquire/__tsan_release` |
| 未插桩的库            | 看不到其内部同步，可能误报；用抑制文件                                                                    |

## 抑制与调优

``` bash
TSAN_OPTIONS=suppressions=tsan.supp ./race
# tsan.supp
#   race:ThirdPartyLib::*
#   deadlock:legacy_lock
#   called_from_lib:libfoo.so
TSAN_OPTIONS=report_signal_unsafe=0:second_deadlock_stack=1:history_size=5 ./race
```

``` c
__attribute__((no_sanitize("thread"))) void benign_race(void) { /* 已知良性竞争，如统计计数器 */ }
```

注意：所谓"良性竞争"在 C/C++ 内存模型里仍是 UB，尽量用 `atomic` + `memory_order_relaxed` 表达。

## 与 Valgrind Helgrind/DRD 对比

|     | TSan                       | [Valgrind](0541_Programing_Debug_Valgrind.md) Helgrind/DRD |
| --- | -------------------------- | ---------------------------------------------------------- |
| 方式  | 编译插桩                       | 二进制翻译                                                      |
| 速度  | 5–15×                      | 20–100×                                                    |
| 误报  | 较少                         | 较多                                                         |
| 重编译 | 需要                         | 不需要                                                        |
| 平台  | Linux/macOS/BSD（Clang、GCC） | Linux                                                      |

## CI 实践

``` yaml
- name: TSan
  run: |
    cmake -S . -B build-tsan -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_FLAGS="-fsanitize=thread"
    cmake --build build-tsan -j
    TSAN_OPTIONS="halt_on_error=1" ctest --test-dir build-tsan --output-on-failure --repeat until-fail:5     # 重复运行增加交错
```

见
[CTest](0547_Programing_test_CTest.md)、[矩阵构建](0484_Tools_Github_actions_Matrix.md)、[GitHub
Actions](0122_Tools_Github_actions.md)。

## 常见问题

1.  **`FATAL: ThreadSanitizer: unexpected memory mapping`**：ASLR 熵过高，降低
    `vm.mmap_rnd_bits`，或在容器/新内核上使用最新 TSan。
2.  **报告里"Previous write"栈缺失**：增大
    `history_size`（`TSAN_OPTIONS=history_size=7`）。
3.  **覆盖不足**：加大线程数与迭代次数，插入 `sched_yield`/随机睡眠增加交错。
4.  **与 GDB**：TSan 程序可在调试器中运行，对 `__tsan_report` 下断点，见 [GDB
    断点](0528_Programing_Debug_GDB_Breakpoint.md)。
5.  **想检测 Rust/Go**：Rust 用 `-Zsanitizer=thread`（nightly），Go 用 `go test
    -race`。

## 相关文章

  - [AddressSanitizer](0538_Programing_Debug_ASan.md)
  - [多线程调试](0531_Programing_Debug_GDB_Thread.md)
  - [Valgrind](0541_Programing_Debug_Valgrind.md)
  - [UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)
