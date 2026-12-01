-----

| Title     | Network Async IO Framework                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:14Z`                               |
| Updated @ | `2026-12-01T14:55:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/686) |

-----

# 异步 IO 框架

手写 epoll 事件循环既繁琐又容易出错，实际开发中几乎都使用**异步 I/O
框架**：它们封装了事件循环、缓冲、定时器、线程模型，并提供更易用的编程接口（回调、Future
/ Promise、`async/await`、协程）。本文梳理编程模型的演进与主流框架。具体框架见 [libuv 与
asio](https://junxnone.github.io/xwiki/#/0688_Network_Libuv_Asio)、[Python
socket 与
asyncio](https://junxnone.github.io/xwiki/#/0689_Network_Python_Socket_Asyncio)、[Go
net 包](https://junxnone.github.io/xwiki/#/0690_Network_Go_Net)。

## 编程模型的演进

同一个任务——"读请求、查数据库、写响应"——在不同模型下的写法：

``` text
# 1. 同步阻塞（每连接一个线程）
def handle(conn):
    req = conn.read()
    row = db.query(req)            # 阻塞线程
    conn.write(render(row))

# 2. 回调（Callback）
conn.on_read(lambda req:
    db.query(req, lambda row:
        conn.write(render(row), lambda: conn.close())))      # 回调地狱

# 3. Future / Promise（链式）
read(conn).then(db.query).then(render).then(write)

# 4. async / await（协程）
async def handle(conn):
    req  = await conn.read()
    row  = await db.query(req)     # 挂起当前协程，让出事件循环
    await conn.write(render(row))
```

| 模型                                             | 优点                    | 缺点                            |
| ---------------------------------------------- | --------------------- | ----------------------------- |
| 同步阻塞 + 线程                                      | 直观，易于调试               | 线程开销大，并发受限                    |
| **回调**                                         | 无额外抽象，性能好             | 代码分散、错误处理困难（回调地狱）、控制流难读       |
| **Future / Promise**                           | 可组合、统一错误处理            | 仍然是链式写法，调试栈不直观                |
| **async / await（协程）**                          | **看起来像同步**，易读易写，运行时调度 | "函数染色"问题（async 会传染）、需要整个调用链异步 |
| **绿色线程 / 轻量协程**（Go goroutine、Erlang、Java 虚拟线程） | 保持同步写法，运行时自动调度        | 依赖运行时，需要库感知（阻塞 syscall 处理）    |

表中三列：模型、优点、缺点。

## 异步 I/O 的核心：事件循环 + 任务调度

``` mermaid
flowchart LR
    T1[协程 / 任务 A] -- await I/O --> L["事件循环<br/>(epoll / kqueue / io_uring)"]
    T2[协程 / 任务 B] -- await 定时器 --> L
    L -- 就绪 / 完成 --> R["就绪队列"]
    R --> S["调度器：恢复协程执行"]
    S --> T1
    S --> T2
```

图中：协程遇到 `await` 就**挂起**，把"我在等什么"登记到事件循环；事件循环等待 I/O
事件，就绪后把对应协程放入就绪队列；调度器恢复它继续执行。**一个线程里可以交错运行成千上万个协程**，只有在真正等待时才让出
CPU。

关键约束：**协程内不能做阻塞调用**（`time.sleep`、同步 DB 驱动、同步
HTTP、`requests`、大文件同步读），否则整个循环被卡住。需要时用
`run_in_executor` / `spawn_blocking` 丢给线程池。

## 主流框架一览

| 语言              | 框架 / 运行时                                                           | 模型                              | 说明                                              |
| --------------- | ------------------------------------------------------------------ | ------------------------------- | ----------------------------------------------- |
| C               | **libevent、libev、libuv**                                           | 回调 + 事件循环                       | 底层库；libuv 为 Node.js 所用                          |
| C++             | **Boost.Asio / standalone Asio**、**muduo**、**Seastar**、**folly**   | 回调 / 协程（C++20）/ Proactor 接口     | Asio 是 C++ 标准网络库提案的基础；Seastar 极致 shared-nothing |
| C++20           | `co_await` + asio / libunifex                                      | 协程                              | 无栈协程                                            |
| Java            | **Netty**、**Vert.x**、**Project Reactor**、**虚拟线程（JDK 21）**          | Reactor + Pipeline / 响应式 / 虚拟线程 | Netty 是事实标准                                     |
| Python          | **asyncio**、**uvloop**、**Trio**、**gevent**                         | 协程 / 绿色线程（gevent 猴子补丁）          | uvloop 用 libuv 加速                               |
| Node.js         | **libuv**                                                          | 回调 / Promise / async            | 单线程事件循环 + 线程池                                   |
| Go              | **runtime netpoller**（goroutine）                                   | 轻量协程，同步写法                       | 无需 async 关键字                                    |
| Rust            | **Tokio、async-std、smol、mio、io\_uring（tokio-uring、monoio、glommio）** | `async/await`（Future 由 poll 驱动） | 零成本抽象                                           |
| C\#             | **async/await + SocketAsyncEventArgs / Kestrel**                   | 任务（Task）                        | Windows 上基于 IOCP                                |
| Erlang / Elixir | **BEAM 进程**                                                        | Actor                           | 轻量进程 + 消息传递                                     |
| Kotlin          | **coroutines + Ktor / Netty**                                      | 协程                              | JVM                                             |

表中四列：语言、框架 / 运行时、模型、说明。

## 协程的两种实现

  - **有栈协程**（stackful）：每个协程有自己的栈，可以在任意深度挂起（Go goroutine、Java
    虚拟线程、Lua、libco）；栈初始很小并动态增长；调用链无需标记 async；
  - **无栈协程**（stackless）：编译器把函数变成**状态机**（Python、Rust、C++20、JS、C\#、Kotlin）；开销极小，但只能在
    `async` 函数里挂起，产生"函数染色"。

## 多核利用

单个事件循环只用一个核，扩展方式：

  - **每核一个事件循环**（thread-per-core / shared-nothing）：Seastar、Tokio
    多线程运行时（工作窃取）、Netty `EventLoopGroup`、Nginx 多进程；
  - **多进程**：Python（`uvicorn --workers
    N`、gunicorn）、Node.js（`cluster`、PM2）绕过 GIL / 单线程限制；
  - **`SO_REUSEPORT`** 让内核把连接分配到各进程 / 线程。

## 并发控制与背压

异步不等于"无限并发"：

  - **限制并发度**：`asyncio.Semaphore`、`tokio::sync::Semaphore`、连接池，防止同时打爆下游数据库；
  - **背压**：读写缓冲、`StreamWriter.drain()`、有界队列（`asyncio.Queue(maxsize)`）；
  - **超时与取消**：每个 I/O
    设置超时（`asyncio.wait_for`、`context.WithTimeout`），取消后要清理资源；
  - **错误处理**：任务异常不要被吞掉（`asyncio.gather(return_exceptions=True)`、`TaskGroup`）；
  - **资源清理**：`async with`、`defer`、`finally`。

<!-- end list -->

``` python
import asyncio
sem = asyncio.Semaphore(100)                        # 同时最多 100 个下游请求
async def fetch(session, url):
    async with sem:
        async with asyncio.timeout(5):              # 3.11+
            async with session.get(url) as r:
                return await r.text()
```

## 选择建议

| 场景                     | 建议                                        |
| ---------------------- | ----------------------------------------- |
| I/O 密集、高并发网关 / 代理 / 聊天 | Go、Rust（Tokio）、Java（Netty / 虚拟线程）、Node.js |
| 快速开发 Web API，并发中等      | Python asyncio（FastAPI / aiohttp）或线程模型    |
| CPU 密集 + I/O           | 事件循环 + 工作线程池 / 多进程                        |
| 极致延迟 / 吞吐的基础设施         | C++（Seastar / Asio）、Rust + io\_uring      |
| 已有同步代码库                | 先用线程池，必要时逐步异步化；虚拟线程 / gevent 可减少改造量       |

表中两列：场景、建议。

## 调试与可观测

  - 打印任务栈：`asyncio.all_tasks()`、`aiomonitor`、Go `pprof` goroutine、Tokio
    Console；
  - 事件循环延迟监控：定期调度一个定时器，测量实际与期望的差；
  - 追踪 await 点上的耗时（OpenTelemetry）；
  - 常见陷阱：忘记 `await` 导致协程从不执行（`RuntimeWarning: coroutine ... was never
    awaited`）、在 async 里调用阻塞函数、共享状态的竞态（协程切换点在 `await`）、取消传播、任务泄漏。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
  - [Reactor 与
    Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)
  - [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)

## Reference

  - [Python asyncio
    documentation](https://docs.python.org/3/library/asyncio.html)
  - [Tokio tutorial](https://tokio.rs/tokio/tutorial)
  - [Netty](https://netty.io/)
  - [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
  - [What Color is Your
    Function?](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/)
