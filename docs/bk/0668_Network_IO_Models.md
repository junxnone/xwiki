-----

| Title     | Network IO Models                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:19Z`                               |
| Updated @ | `2026-12-01T14:43:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/668) |

-----

# 阻塞 非阻塞 多路复用

写网络服务器时，核心问题是：**一个线程如何同时服务成千上万个连接？** 答案取决于 **I/O 模型**。本文区分同步 / 异步、阻塞 /
非阻塞，并讲清 `select`/`poll`/`epoll` 多路复用的位置。具体接口细节见 [select poll
epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)，架构模式见
[Reactor 与
Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)。

## 一次读操作的两个阶段

`read(fd)` 的耗时分为两步：

1.  **等待数据就绪**：数据到达网卡并进入内核 socket 缓冲；
2.  **拷贝数据**：把内核缓冲中的数据**拷贝**到用户缓冲。

各种 I/O 模型的区别，就在于**这两个阶段谁等、怎么等**。

## 五种 I/O 模型（Stevens）

``` mermaid
sequenceDiagram
    participant A as 应用
    participant K as 内核
    Note over A,K: 1 阻塞 I/O
    A->>K: read（线程挂起，等待 + 拷贝都阻塞）
    K-->>A: 数据返回
    Note over A,K: 2 非阻塞 I/O（轮询）
    A->>K: read → EAGAIN（立即返回，没数据）
    A->>K: read → EAGAIN
    A->>K: read → 数据（拷贝时阻塞）
    Note over A,K: 3 I/O 多路复用
    A->>K: epoll_wait（阻塞等"多个 fd 中任一个就绪"）
    K-->>A: fd 可读
    A->>K: read（拷贝，很快）
    Note over A,K: 5 异步 I/O
    A->>K: 提交 aio / io_uring 请求，立刻返回
    K-->>A: 完成通知（数据已拷贝到用户缓冲）
```

图中：阻塞 I/O 整个过程线程都在等；非阻塞靠应用反复轮询；多路复用让**一个线程等多个 fd**，就绪后再读；异步 I/O
则连数据拷贝都由内核完成，完成后才通知应用。

| 模型                          | 等待数据                                    | 拷贝数据       | 同步 / 异步 | 说明                           |
| --------------------------- | --------------------------------------- | ---------- | ------- | ---------------------------- |
| **阻塞 I/O**                  | 阻塞                                      | 阻塞         | 同步      | 默认；简单，一连接一线程                 |
| **非阻塞 I/O**                 | 轮询（不阻塞，返回 `EAGAIN`）                     | 阻塞         | 同步      | 需要配合多路复用，单独用会空转 CPU          |
| **I/O 多路复用**                | 阻塞在 `select`/`poll`/`epoll` 上，**一次等多个** | 阻塞（但很快）    | 同步      | Nginx、Redis、Node.js 的基础      |
| 信号驱动 I/O（SIGIO）             | 内核发信号通知                                 | 阻塞         | 同步      | 很少使用                         |
| **异步 I/O（AIO / io\_uring）** | 不阻塞                                     | **内核完成拷贝** | **异步**  | 真正的异步，Linux 上 io\_uring 逐步成熟 |

表中五列：模型、等待数据、拷贝数据、同步 / 异步、说明。

### 同步与异步，阻塞与非阻塞

  - **阻塞 / 非阻塞**描述的是**调用线程**在等待结果时是否被挂起；
  - **同步 / 异步**描述的是**数据拷贝阶段**由谁完成：POSIX 定义，同步 I/O 会在拷贝阶段阻塞调用者；异步 I/O
    由内核完成整个操作并通知；
  - 因此：阻塞、非阻塞、多路复用、信号驱动**都是同步 I/O**；只有 AIO / io\_uring
    是异步（"完成型"）。常说的"异步非阻塞"服务器（Nginx）严格来说是"同步非阻塞
    + 事件驱动"。

## 为什么需要多路复用

**一连接一线程**（阻塞模型）：

  - 线程栈内存（默认 8 MB 虚拟 / 实际几十 KB）与调度开销，几千个线程后性能急剧下降；
  - 上下文切换成本高；
  - 著名的 **C10K 问题**（1 万并发连接，1999）。

**多路复用**：用**一个（或少数几个）线程**监听大量 socket，只处理有事件的，把线程数与连接数解耦，可达到
**C10M**。大部分连接大部分时间是**空闲**的（等待数据），多路复用正好利用这一点。

$$ T\_{\\text{线程模型}} \\propto N\_{\\text{连接}},\\qquad T\_{\\text{事件驱动}}
\\propto N\_{\\text{活跃事件}} $$

其中：$N\_{\\text{连接}}$ 是总连接数；$N\_{\\text{活跃事件}}$
是单位时间内真正就绪的事件数。线程模型的内存与调度成本随总连接数线性增长，而事件驱动只与活跃部分有关。

## 多路复用：select、poll、epoll

| 接口                                                     | 原理                                                    | 问题                             |
| ------------------------------------------------------ | ----------------------------------------------------- | ------------------------------ |
| `select`                                               | 传入 fd 位图，返回就绪位图，每次**全部拷贝并线性扫描**                       | 上限 `FD_SETSIZE=1024`；$O(n)$    |
| `poll`                                                 | 传入 `pollfd` 数组                                        | 无 1024 上限，但仍每次全量拷贝、线性扫描，$O(n)$ |
| **`epoll`**（Linux）                                     | 内核维护**红黑树**保存关注的 fd，就绪的放入**就绪链表**，`epoll_wait` 只返回就绪的 | 一次注册，常数时间获取就绪；$O(1)$ 与活跃数相关    |
| `kqueue`（BSD/macOS）、IOCP（Windows）、`/dev/poll`（Solaris） | 其他平台等价机制                                              | 抽象成跨平台库：libuv、libevent、asio    |

表中三列：接口、原理、问题。详细用法见 [select poll
epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)。

## 非阻塞 socket

多路复用必须配合**非阻塞** socket：

``` c
int flags = fcntl(fd, F_GETFL, 0);
fcntl(fd, F_SETFL, flags | O_NONBLOCK);          // 或 socket(..., SOCK_NONBLOCK, ...)
n = read(fd, buf, sizeof buf);
if (n < 0 && (errno == EAGAIN || errno == EWOULDBLOCK)) { /* 暂时没数据，回到事件循环 */ }
```

``` python
import socket
s = socket.socket(); s.setblocking(False)
try: s.connect(("example.com", 80))
except BlockingIOError: pass                      # 连接进行中；等待可写事件再确认
```

非阻塞下 `connect` 立即返回 `EINPROGRESS`，需等可写事件并检查 `SO_ERROR`；`accept` 返回
`EAGAIN` 说明已取空；`write` 可能只写出一部分（要自己缓冲剩余）。

## 触发模式：水平触发与边缘触发

| 模式                                    | 含义                                       | 要求                                    |
| ------------------------------------- | ---------------------------------------- | ------------------------------------- |
| **水平触发 LT**（Level-Triggered，默认）       | 只要 fd 还有数据可读 / 缓冲可写，每次 `epoll_wait` 都会报告 | 简单安全，可以每次只读一部分                        |
| **边缘触发 ET**（Edge-Triggered，`EPOLLET`） | 只在**状态变化**时通知一次                          | 必须**循环读到 `EAGAIN`**，配合非阻塞；效率略高，易写错丢事件 |
| `EPOLLONESHOT`                        | 触发一次后自动停用                                | 多线程避免同一 fd 被多个线程同时处理                  |

表中三列：模式、含义、要求。

## 与线程池结合

纯单线程事件循环只能用一个核。常见组合：

  - **多进程 / 多 Reactor 线程**：每个线程一个 epoll，`SO_REUSEPORT` 让内核分发连接（Nginx
    worker）；
  - **事件循环 + 工作线程池**：I/O 线程做网络读写，计算 / 阻塞型任务交给线程池，避免阻塞事件循环；
  - 注意**事件循环里不能做阻塞或耗时操作**（读文件、DNS 同步解析、重计算），否则所有连接卡住。

## 选择建议

| 场景                    | 推荐模型                                                         |
| --------------------- | ------------------------------------------------------------ |
| 少量连接、逻辑简单             | 阻塞 + 线程（每连接一线程 / 线程池）                                        |
| 大量并发、I/O 密集（代理、网关、聊天） | **epoll 事件驱动**（Reactor）                                      |
| 需要极致性能 / 磁盘与网络混合      | io\_uring、DPDK                                               |
| 高层语言                  | asyncio、Node.js、Go goroutine（运行时内部使用 epoll）、Java NIO / Netty |

表中两列：场景、推荐模型。Go 的 goroutine 对开发者呈现为"阻塞式"写法，但运行时用网络轮询器 + epoll
做到非阻塞，兼顾易用与并发。

## 观察与调试

``` bash
ls /proc/<PID>/fd | wc -l                    # 进程打开的 fd 数
ulimit -n; cat /proc/<PID>/limits | grep "open files"
sudo strace -p <PID> -e trace=epoll_wait,epoll_ctl,accept4,read,write -f -tt     # 看事件循环行为
sudo ss -tnp | grep <PID> | wc -l
cat /proc/sys/fs/file-max; cat /proc/sys/fs/file-nr          # 系统级 fd 使用
```

常见问题：`Too many open files` 要同时调高 `ulimit -n`、`LimitNOFILE`（systemd）与
`fs.file-max`；惊群（多个进程同时被唤醒 accept）用 `EPOLLEXCLUSIVE` 或 `SO_REUSEPORT`
缓解。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [select poll
    epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)
  - [Reactor 与
    Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)
  - [多进程
    多线程服务器](https://junxnone.github.io/xwiki/#/0683_Network_Process_Thread_Server)

## Reference

  - W. Richard Stevens - *UNIX Network Programming, Volume 1*, Chapter
    6: I/O Multiplexing
  - [epoll(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/epoll.7.html)
  - [The C10K problem](http://www.kegel.com/c10k.html)
  - [io\_uring - Lord of the io\_uring](https://unixism.net/loti/)
