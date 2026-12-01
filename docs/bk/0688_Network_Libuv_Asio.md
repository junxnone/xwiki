-----

| Title     | Network Libuv Asio                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:21Z`                               |
| Updated @ | `2026-12-01T14:55:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/688) |

-----

# libuv 与 asio

**libuv**（C）和 **Asio**（C++）是两个最常用的**跨平台异步 I/O 库**：封装了 Linux
epoll、BSD/macOS kqueue、Windows IOCP 等差异，提供统一的事件循环、网络、定时器、文件、进程接口。libuv
是 **Node.js** 的底层；Asio（Boost.Asio / standalone Asio）是 C++ 网络编程的事实标准，也是
C++ 标准化网络库的基础。原理见 [Reactor
模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)、[异步
IO
框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)。

## 对比

| 维度   | libuv                                                                           | Asio（Boost.Asio / standalone）                                              |
| ---- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| 语言   | C                                                                               | C++11 起（现代 C++20 协程）                                                       |
| 核心抽象 | `uv_loop_t` + **handle**（长期对象：tcp、timer、pipe）+ **request**（一次性操作：write、connect） | `io_context` + 对象（`tcp::socket`、`steady_timer`）+ **异步操作 + 完成处理器**          |
| 模型   | **Reactor**（回调：就绪后系统调用）                                                         | **Proactor 接口**（完成回调；Linux 上内部用 epoll 模拟，可选 io\_uring）                     |
| 回调风格 | 回调函数 + `void*` 用户数据                                                             | lambda / `std::function` / `use_future` / **`co_await`** / `use_awaitable` |
| 线程池  | 内置，用于文件 I/O、DNS（`uv_queue_work`）                                                | 自己控制：多个线程 `io_context.run()`，`strand` 串行化                                  |
| 平台   | Linux、macOS、Windows、BSD……                                                       | 同上                                                                         |
| 使用者  | Node.js、Julia、Luvit、Neovim                                                      | 大量 C++ 服务端、Boost.Beast（HTTP/WebSocket）、游戏、交易系统                             |
| 学习曲线 | 低–中                                                                             | 中–高（模板、所有权与生命周期）                                                           |

表中三列：维度、libuv、Asio。

## libuv 示例：回显服务器

``` c
// echo.c  编译：gcc echo.c -luv -o echo
#include <uv.h>
#include <stdlib.h>

static void alloc_cb(uv_handle_t *h, size_t suggested, uv_buf_t *buf) {
    buf->base = malloc(suggested); buf->len = suggested;
}
static void write_done(uv_write_t *req, int status) { free(req->data); free(req); }
static void on_close(uv_handle_t *h) { free(h); }

static void on_read(uv_stream_t *client, ssize_t nread, const uv_buf_t *buf) {
    if (nread > 0) {
        uv_write_t *req = malloc(sizeof *req);
        req->data = buf->base;                                  // 写完后再释放
        uv_buf_t out = uv_buf_init(buf->base, nread);
        uv_write(req, client, &out, 1, write_done);            // 异步写
        return;
    }
    if (nread < 0) uv_close((uv_handle_t *)client, on_close);  // UV_EOF 或错误
    free(buf->base);
}

static void on_connection(uv_stream_t *server, int status) {
    if (status < 0) return;
    uv_tcp_t *client = malloc(sizeof *client);
    uv_tcp_init(server->loop, client);
    if (uv_accept(server, (uv_stream_t *)client) == 0)
        uv_read_start((uv_stream_t *)client, alloc_cb, on_read);
    else uv_close((uv_handle_t *)client, on_close);
}

int main(void) {
    uv_loop_t *loop = uv_default_loop();
    uv_tcp_t server; uv_tcp_init(loop, &server);
    struct sockaddr_in addr; uv_ip4_addr("0.0.0.0", 9000, &addr);
    uv_tcp_bind(&server, (const struct sockaddr *)&addr, 0);
    uv_listen((uv_stream_t *)&server, 1024, on_connection);
    return uv_run(loop, UV_RUN_DEFAULT);                        // 进入事件循环
}
```

要点：

  - 所有操作**非阻塞**，完成后在回调里继续；
  - **缓冲区所有权**要自己管理（`alloc_cb` 分配，`write_done` 释放）——C 版本繁琐，是出错高发区；
  - 耗时任务用 `uv_queue_work`（线程池）后回到循环线程；
  - 定时器：`uv_timer_init` /
    `uv_timer_start`；其他：`uv_fs_*`（线程池执行）、`uv_getaddrinfo`（线程池）、`uv_spawn`、`uv_signal`、`uv_async_send`（**唯一线程安全**的跨线程唤醒）。

## Asio 示例：回显服务器

``` cpp
// echo_asio.cpp  编译：g++ -std=c++20 echo_asio.cpp -o echo_asio -lpthread  （standalone Asio / Boost.Asio）
#include <boost/asio.hpp>
#include <iostream>
using boost::asio::ip::tcp;
namespace asio = boost::asio;

asio::awaitable<void> session(tcp::socket sock) {
    try {
        char data[4096];
        for (;;) {
            std::size_t n = co_await sock.async_read_some(asio::buffer(data), asio::use_awaitable);
            co_await asio::async_write(sock, asio::buffer(data, n), asio::use_awaitable);   // 保证全部写完
        }
    } catch (std::exception &) { /* 对端关闭 / 错误：协程结束，socket 析构 */ }
}

asio::awaitable<void> listener() {
    auto ex = co_await asio::this_coro::executor;
    tcp::acceptor acceptor(ex, {tcp::v4(), 9000});
    for (;;) {
        tcp::socket sock = co_await acceptor.async_accept(asio::use_awaitable);
        asio::co_spawn(ex, session(std::move(sock)), asio::detached);              // 每个连接一个协程
    }
}

int main() {
    asio::io_context io(1);                                                          // 并发提示：1 个线程
    asio::co_spawn(io, listener(), asio::detached);
    io.run();                                                                        // 事件循环
}
```

要点：

  - **协程（`co_await`）** 让异步代码看起来像同步，避免回调地狱；也可使用回调风格 `async_read_some(buf,
    [](error_code, size_t){...})`；
  - **对象生命周期**是回调风格的主要陷阱：回调执行时对象可能已销毁，用 `std::shared_ptr` +
    `enable_shared_from_this`；协程由协程帧自动保持；
  - **多线程**：多个线程同时调用 `io_context.run()`，处理器可能并发执行；对同一连接的多个处理器用
    **`strand`** 保证串行；或"每线程一个 `io_context`"（one loop per thread）；
  - 定时器 `steady_timer`、信号 `signal_set`、解析
    `tcp::resolver`、串口、TLS（`asio::ssl`）、Unix socket、UDP、组播；
  - Boost.Beast 在 Asio 之上提供 HTTP / WebSocket。

## Node.js 与 libuv

Node.js 的事件循环 = libuv 的 `uv_run`，分阶段（timers → pending → poll → check →
close），I/O 由 epoll 驱动，文件系统 / DNS / crypto 在线程池（默认 4
个，`UV_THREADPOOL_SIZE` 调整）。因此 **Node 单线程 JS 只能用一个核**，CPU 密集会阻塞所有请求：

``` bash
UV_THREADPOOL_SIZE=16 node server.js        # 增大线程池（影响 fs、dns.lookup、crypto）
node --cpu-prof server.js                   # 找到阻塞循环的热点
```

## 选择与使用建议

| 场景                                    | 建议                                                   |
| ------------------------------------- | ---------------------------------------------------- |
| C 项目，需要跨平台事件循环                        | libuv（或 libevent / libev）                            |
| C++ 服务端，高性能、需要 TLS / WebSocket / HTTP | Asio + Beast（C++20 协程）                               |
| 极致 shared-nothing 吞吐                  | Seastar                                              |
| 嵌入到脚本语言 / 编辑器                         | libuv（Neovim、Julia）                                  |
| Linux-only 且追求最新特性                    | 直接用 epoll / io\_uring（liburing）或 Asio 的 io\_uring 后端 |

表中两列：场景、建议。

## 常见问题

1.  **回调里对象已释放（use-after-free）**：Asio 用 `shared_from_this`；libuv 在
    `uv_close` 回调里再释放；
2.  **在循环线程里做阻塞调用**：卡死所有连接，移到线程池；
3.  **`uv_write` 缓冲区过早释放**：写完成回调之前缓冲必须保持有效；
4.  **Asio：忘记保持 `io_context` 有工作**：`run()` 在没有挂起操作时直接返回，用 `work_guard` /
    保持异步操作；
5.  **多线程数据竞争**：Asio 处理器可能并发，用 strand；libuv 的 handle 只能在循环线程操作；
6.  **背压**：`uv_write` 排队过多内存暴涨，检查 `uv_stream_get_write_queue_size`；Asio
    要在 `async_write` 完成后才发下一个。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
  - [异步 IO
    框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)
  - [select poll
    epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)

## Reference

  - [libuv Documentation](https://docs.libuv.org/)
  - [An Introduction to libuv (Nikhil
    Marathe)](https://nikhilm.github.io/uvbook/)
  - [Boost.Asio](https://www.boost.org/doc/libs/release/doc/html/boost_asio.html)
  - [Asio C++ library](https://think-async.com/Asio/)
