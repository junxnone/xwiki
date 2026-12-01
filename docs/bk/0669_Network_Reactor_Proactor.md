-----

| Title     | Network Reactor Proactor                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:43:22Z`                               |
| Updated @ | `2026-12-01T14:43:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/669) |

-----

# Reactor 与 Proactor

**Reactor** 和 **Proactor** 是两种**事件驱动网络服务器**的架构模式，对应 [I/O
模型](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)
中的"同步多路复用"和"异步 I/O"。理解它们能读懂 Nginx、Redis、Netty、libuv、asio
的设计。具体的 Reactor 实现见 [Reactor
模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)。

## 核心区别

  - **Reactor**（反应器）：**"就绪"事件**驱动。事件循环告诉你"fd **可以读了**"，**由应用自己去
    `read`**，再处理数据；
  - **Proactor**（前摄器）：**"完成"事件**驱动。你预先提交"读到这块缓冲"的请求，内核 /
    系统完成**读取后**才通知你"数据**已经读好**"。

<!-- end list -->

``` mermaid
sequenceDiagram
    participant App as 应用（处理器）
    participant D as 事件分发器
    participant OS as 操作系统
    Note over App,OS: Reactor：就绪通知 + 应用自己读写
    App->>D: 注册 fd + 关心的事件（可读）
    D->>OS: epoll_wait
    OS-->>D: fd 可读
    D->>App: 回调 on_readable
    App->>OS: read(fd)  ← 应用执行 I/O
    App->>App: 处理数据
    Note over App,OS: Proactor：完成通知 + 内核完成读写
    App->>OS: 提交异步读（缓冲区、完成回调）
    OS->>OS: 等待数据 + 拷贝到缓冲区
    OS-->>D: 读完成
    D->>App: 回调 on_read_complete(数据)
    App->>App: 处理数据
```

图中：Reactor 里"就绪"通知后应用自己做 `read`；Proactor 里读操作由操作系统完成，应用收到的已经是装好数据的缓冲。

| 维度      | Reactor                                  | Proactor                                              |
| ------- | ---------------------------------------- | ----------------------------------------------------- |
| 通知含义    | 可读 / 可写（就绪）                              | 读 / 写**已完成**                                          |
| 谁执行 I/O | **应用**（同步非阻塞）                            | **操作系统 / 内核**（异步）                                     |
| 底层机制    | epoll / kqueue / select                  | **IOCP**（Windows）、io\_uring、POSIX AIO                 |
| 编程复杂度   | 需要处理部分读写、`EAGAIN`、缓冲管理                   | 概念更简洁，但缓冲区生命周期要管理                                     |
| 平台      | 所有平台通用                                   | Windows 成熟；Linux 靠 io\_uring 逐步成熟                     |
| 代表      | Nginx、Redis、Netty、libevent、libuv、Node.js | Windows IOCP 服务、asio（在 Linux 上用 epoll 模拟 Proactor 接口） |

表中三列：维度、Reactor、Proactor。

## Reactor 的组成

经典结构（Doug Lea、Schmidt）：

``` mermaid
flowchart LR
    C1[连接 1] --> R
    C2[连接 2] --> R
    C3[连接 N] --> R
    R["Reactor / 事件循环<br/>(epoll_wait)"] -- 可读/可写事件 --> H["事件处理器<br/>Acceptor / Handler"]
    H --> W[业务逻辑 / 线程池]
```

图中：多个连接的事件汇聚到一个事件循环；循环把就绪事件分发给对应的处理器；耗时的业务逻辑可以交给线程池，避免阻塞循环。

  - **Synchronous Event Demultiplexer**：`epoll_wait` 等系统调用；
  - **Reactor（Dispatcher）**：循环等事件并分发；
  - **Event Handler**：为每种事件注册的回调（accept、read、write、close）；
  - **Acceptor**：专门处理新连接，创建 Handler。

### 三种 Reactor 变体

| 变体                        | 结构                                                            | 特点 / 例子                                        |
| ------------------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| **单 Reactor 单线程**         | 一个线程完成 accept、读写、业务                                           | 最简单，无锁；业务慢会卡住全部；**Redis**（6.0 前）               |
| **单 Reactor + 工作线程池**     | Reactor 线程只做 I/O，业务丢线程池                                       | 业务可并行；Reactor 仍是单点；共享数据要加锁                     |
| **主从 Reactor（多 Reactor）** | **主 Reactor** 负责 accept；**多个从 Reactor**（各一个线程 + epoll）负责连接的读写 | 水平扩展到多核；**Netty、Nginx（多 worker 进程）、Memcached** |

表中三列：变体、结构、特点 / 例子。

## 一个最小的 Reactor（Python，epoll）

``` python
import socket, select

srv = socket.socket(); srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("0.0.0.0", 9000)); srv.listen(1024); srv.setblocking(False)
ep = select.epoll(); ep.register(srv.fileno(), select.EPOLLIN)
conns = {}                                   # fd → socket

while True:
    for fd, ev in ep.poll():                 # 同步事件分发器
        if fd == srv.fileno():               # Acceptor
            c, _ = srv.accept(); c.setblocking(False)
            ep.register(c.fileno(), select.EPOLLIN); conns[c.fileno()] = c
        elif ev & select.EPOLLIN:            # 可读 → Handler（我们自己 recv）
            data = conns[fd].recv(4096)
            if not data:
                ep.unregister(fd); conns.pop(fd).close()
            else:
                conns[fd].send(data)         # 简化：回显（生产要处理部分写和 EPOLLOUT）
```

这里 **"可读 → 自己 `recv`"** 就是 Reactor 的特征。

## Proactor：基于完成的模型

  - **Windows IOCP**：提交 `WSARecv` 并附带缓冲，完成后从**完成端口**取到完成包；
  - **Linux io\_uring**：通过共享内存环（提交队列 SQ + 完成队列
    CQ）批量提交异步操作，无需系统调用即可轮询完成，**真正的异步**网络与文件
    I/O：

<!-- end list -->

``` c
// liburing 伪代码
struct io_uring ring; io_uring_queue_init(256, &ring, 0);
struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);
io_uring_prep_recv(sqe, fd, buf, sizeof buf, 0);       // 提交异步读
io_uring_sqe_set_data(sqe, ctx);
io_uring_submit(&ring);
struct io_uring_cqe *cqe; io_uring_wait_cqe(&ring, &cqe);   // 等待完成
// cqe->res 是读到的字节数，数据已在 buf 中
io_uring_cqe_seen(&ring, cqe);
```

优势：**批量提交、减少系统调用与上下文切换**、可共享注册缓冲（零拷贝）、支持多种操作（accept、send、recv、read、write、fsync、timeout）。注意：io\_uring
曾出现较多安全漏洞，部分容器 / 发行版默认限制其使用。

## 如何选择

| 场景                   | 建议                                                           |
| -------------------- | ------------------------------------------------------------ |
| 跨平台、成熟稳定             | Reactor（epoll / kqueue）                                      |
| Windows 高性能服务        | IOCP（Proactor）                                               |
| Linux 追求极致吞吐、磁盘与网络混合 | io\_uring                                                    |
| 快速开发                 | 用成熟框架：Netty、libuv、asio、Tokio、Boost.Beast、Node.js，已封装好循环与线程模型 |

表中两列：场景、建议。**现实中大多数 Linux 高性能服务仍是 Reactor**，因为 epoll 足够快、生态成熟。

## 常见设计要点

1.  **事件循环里不要阻塞**：耗时计算、同步 DNS、磁盘 I/O 放线程池；
2.  **处理部分读写**：TCP 是字节流，一次 `read` 可能读到半条消息，见
    [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)；
3.  **写缓冲与背压**：发送缓冲满（`EAGAIN`）时暂存数据并注册
    `EPOLLOUT`；发送过快的一方需要被限速（背压），否则内存暴涨；
4.  **每个连接的状态机**：读取头 → 读取体 → 处理 → 回复；
5.  **定时器**：连接空闲超时、心跳，通常用最小堆或时间轮，见
    [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)；
6.  **线程模型选择**：每个 Reactor 线程绑核，连接分配给线程后**不再迁移**，避免锁。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节。

## 相关文章

  - [阻塞 非阻塞
    多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)
  - [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
  - [异步 IO
    框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)

## Reference

  - Douglas Schmidt - *Reactor: An Object Behavioral Pattern for
    Demultiplexing and Dispatching Handles*
  - [Scalable I/O in Java (Doug
    Lea)](https://gee.cs.oswego.edu/dl/cpjslides/nio.pdf)
  - [io\_uring - kernel.org](https://kernel.dk/io_uring.pdf)
  - [Boost.Asio - Proactor
    design](https://www.boost.org/doc/libs/release/doc/html/boost_asio/overview/core/async.html)
