-----

| Title     | Network Reactor Pattern                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:11Z`                               |
| Updated @ | `2026-12-01T14:55:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/685) |

-----

# Reactor 模型

[Reactor 与
Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)
讲了两种模式的区别。本文**动手实现一个 Reactor**：从最小的单线程事件循环，到带写缓冲、定时器、多线程的完整结构，体会
Nginx、Redis、Netty、libuv 内部在做什么。底层机制见 [select poll
epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)。

## 组成部件

``` mermaid
flowchart TB
    EL["EventLoop<br/>epoll_wait + 分发"] --> CH["Channel（每个 fd 一个）<br/>关注事件 + 回调"]
    CH --> CN["Connection<br/>读缓冲 / 写缓冲 / 状态 / 帧解码"]
    EL --> TM["定时器<br/>最小堆 / 时间轮"]
    EL --> WK["唤醒机制 eventfd<br/>其他线程投递任务"]
    ACC["Acceptor"] --> EL
```

图中：**EventLoop** 是核心，循环调用 `epoll_wait` 并把事件分发给对应的 **Channel**（封装
fd、关注的事件和回调）；**Connection**
管理每个连接的读写缓冲与状态；**定时器**处理超时与心跳；**eventfd**
用于从别的线程唤醒循环；**Acceptor** 专门处理监听 fd。

## 最小实现（Python）

``` python
import socket, selectors, types

sel = selectors.DefaultSelector()                 # Linux 上即 epoll

class Conn:
    def __init__(self, sock):
        self.sock = sock
        self.rbuf = b""
        self.wbuf = bytearray()                    # 待发送数据

def accept(srv):
    c, addr = srv.accept(); c.setblocking(False)
    sel.register(c, selectors.EVENT_READ, Conn(c))

def on_read(conn):
    try:
        data = conn.sock.recv(4096)
    except BlockingIOError:
        return
    if not data:                                    # 对端关闭
        close(conn); return
    conn.wbuf += data                               # 业务：回显
    update_interest(conn)

def on_write(conn):
    try:
        n = conn.sock.send(conn.wbuf)               # 非阻塞：可能只发出一部分
    except BlockingIOError:
        return
    del conn.wbuf[:n]
    update_interest(conn)

def update_interest(conn):                          # 有数据待发才关注可写，避免忙循环
    ev = selectors.EVENT_READ | (selectors.EVENT_WRITE if conn.wbuf else 0)
    sel.modify(conn.sock, ev, conn)

def close(conn):
    sel.unregister(conn.sock); conn.sock.close()

srv = socket.socket(); srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("0.0.0.0", 9000)); srv.listen(1024); srv.setblocking(False)
sel.register(srv, selectors.EVENT_READ, None)

while True:                                          # 事件循环
    for key, mask in sel.select(timeout=1):
        if key.data is None:
            accept(key.fileobj)
        else:
            if mask & selectors.EVENT_READ:  on_read(key.data)
            if mask & selectors.EVENT_WRITE and key.fileobj.fileno() != -1: on_write(key.data)
```

这个 40 行的程序已经具备 Reactor 的全部要素：**非阻塞 socket、事件注册、回调分发、写缓冲、按需关注可写事件**。

## 必须处理好的几个问题

### 1\. 部分写与写缓冲

非阻塞 `send` 可能只发出一部分，剩下的存入**写缓冲**，注册 `EPOLLOUT` 等可写时继续发，**写完后取消
`EPOLLOUT`**（否则水平触发会一直返回）。

### 2\. 读缓冲与分帧

一次读到的数据可能是半条消息或多条消息，需要**每连接的读缓冲 + 解码器**，见
[粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)。

### 3\. 背压（Backpressure）

如果对端读得慢，写缓冲会无限增长耗尽内存。策略：写缓冲超过**高水位线**就**暂停读取**该连接（或上游），降到**低水位线**再恢复；超过硬上限则断开连接。

``` text
if len(conn.wbuf) > HIGH_WATER:  暂停读取（不再注册 EVENT_READ）
if len(conn.wbuf) < LOW_WATER:   恢复读取
```

### 4\. 不要阻塞事件循环

循环里任何**阻塞 / 耗时**操作（同步 DNS 解析、磁盘读写、`time.sleep`、重计算、锁等待）都会让所有连接停摆。解决：

  - 耗时任务丢给**线程池**，完成后通过 **eventfd / 管道 / `call_soon_threadsafe`**
    把结果投递回循环；
  - 使用异步版本的库（异步 DNS、异步数据库驱动）；
  - 监控**循环延迟**（每圈耗时），超过阈值告警。

### 5\. 定时器

连接空闲超时、心跳、重试、限速都需要定时器。数据结构：

| 结构                    | 插入 / 删除      | 取最近到期        | 适用                              |
| --------------------- | ------------ | ------------ | ------------------------------- |
| **最小堆**               | $O(\\log n)$ | $O(1)$       | 通用（libuv、Python asyncio、Go）     |
| **时间轮（Timing Wheel）** | $O(1)$       | $O(1)$       | 大量固定精度的超时（Netty、Linux 内核、Kafka） |
| 红黑树                   | $O(\\log n)$ | $O(\\log n)$ | Nginx                           |

表中四列：结构、插入 / 删除、取最近到期、适用。`epoll_wait` 的超时参数设为"最近一个定时器还有多久到期"，到期后执行回调；或使用
`timerfd` 把定时器也变成 fd。

### 6\. 错误与关闭

处理 `EPOLLHUP/EPOLLERR/EPOLLRDHUP`、`ECONNRESET`、`EPIPE`；关闭前把写缓冲发完或丢弃（半关闭
`shutdown(SHUT_WR)`）；**防止回调中销毁自己的对象**导致悬空指针（延迟销毁）。

## 多线程 Reactor：主从模式

单个事件循环只能用一个核。**主从 Reactor**：

``` mermaid
flowchart LR
    M["主 Reactor（1 个线程）<br/>只处理 accept"] -->|分配连接| S1["从 Reactor 1（线程）"]
    M --> S2["从 Reactor 2（线程）"]
    M --> S3["从 Reactor N（线程）"]
    S1 --> C1[连接们]
    S2 --> C2[连接们]
    S3 --> C3[连接们]
```

图中：主线程接受连接，按轮询 / 哈希把连接**分配给某个从 Reactor**；之后该连接的所有读写、回调都在**同一个线程**里（**one
loop per thread**），**连接一旦分配就不再迁移**，因此连接状态完全不需要加锁。这是 muduo、Netty（`boss` /
`worker` EventLoopGroup）、Nginx（多 worker）的核心结构。

  - 从 Reactor 数量通常 = CPU 核数；
  - 业务计算较重时再增加**业务线程池**，I/O 线程与业务线程分离；
  - 跨线程投递任务用**无锁队列 + eventfd 唤醒**；
  - Linux 下更简单的做法：每个线程各自 `SO_REUSEPORT` 监听同一端口，由内核分配连接。

## 各语言 / 框架的 Reactor

| 框架                                  | 说明                                                                                                              |
| ----------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **libevent / libev / libuv**        | C 的事件库，libuv 是 Node.js 的基础，见 [libuv 与 asio](https://junxnone.github.io/xwiki/#/0688_Network_Libuv_Asio)         |
| **muduo**（C++）                      | "one loop per thread"，教科书式的 Reactor                                                                             |
| **Netty**（Java）                     | `EventLoopGroup`，`ChannelPipeline` + `Handler`                                                                  |
| **Tokio / mio**（Rust）               | 异步运行时，`async/await`                                                                                             |
| **asyncio**（Python）                 | 单线程事件循环 + 协程，见 [Python socket 与 asyncio](https://junxnone.github.io/xwiki/#/0689_Network_Python_Socket_Asyncio) |
| **Node.js**                         | libuv 事件循环                                                                                                      |
| **Nginx / Redis / HAProxy / Envoy** | 生产级的事件驱动服务器                                                                                                     |

表中两列：框架、说明。

## 从回调到协程

纯回调的代码容易写成"回调地狱"，状态分散在各处。现代做法是用**协程**（`async/await`、goroutine、Kotlin
coroutines）让代码看起来像顺序阻塞式，由运行时在遇到 I/O 时挂起 / 恢复，底层仍是 Reactor：

``` python
import asyncio
async def handle(reader, writer):
    while data := await reader.read(4096):         # 看似阻塞，实际让出事件循环
        writer.write(data); await writer.drain()    # drain 实现背压
    writer.close()
async def main():
    server = await asyncio.start_server(handle, "0.0.0.0", 9000)
    async with server: await server.serve_forever()
asyncio.run(main())
```

## 性能要点

1.  使用 `epoll` + 非阻塞 + `accept4(SOCK_NONBLOCK)`；
2.  批量处理事件：`epoll_wait` 一次取多个；`recvmmsg` / `sendmmsg`、`writev` 合并写；
3.  减少内存拷贝与分配：对象池、缓冲复用、零拷贝（`sendfile`、`splice`）；
4.  绑核（CPU affinity）+ NUMA 本地化；
5.  减少系统调用：合并 `epoll_ctl` 修改，io\_uring；
6.  避免锁竞争（每线程独立数据）；
7.  压测：`wrk`、`k6`、`h2load`、`iperf3`，同时观察 `perf top`、`strace -c`、`ss
    -s`、`/proc/net/softnet_stat`。

## 常见问题

1.  **CPU 100% 但没有请求**：忙循环（`EPOLLOUT` 没取消、ET 没读到 EAGAIN、已关闭 fd 的事件）；
2.  **偶发长尾延迟**：循环中混入阻塞操作；GC 暂停；定时器风暴；
3.  **连接泄漏**：没有空闲超时与关闭路径；
4.  **内存暴涨**：缺少背压、读缓冲无上限；
5.  **关闭 / 重启丢请求**：需要**优雅停机**——停止 accept，等待在途请求完成再退出；
6.  **难以调试**：给每个连接打 ID，记录状态转换，使用 `strace -f`、`bpftrace`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [Reactor 与
    Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)
  - [异步 IO
    框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)
  - [select poll
    epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)

## Reference

  - Doug Lea - *Scalable IO in Java*
  - [muduo - Chen Shuo](https://github.com/chenshuo/muduo)
  - [Netty User Guide](https://netty.io/wiki/user-guide-for-4.x.html)
  - [libuv Design overview](https://docs.libuv.org/en/v1.x/design.html)
