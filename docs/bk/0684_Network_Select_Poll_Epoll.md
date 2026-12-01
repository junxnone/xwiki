-----

| Title     | Network Select Poll Epoll                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:08Z`                               |
| Updated @ | `2026-12-01T14:55:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/684) |

-----

# select poll epoll

`select`、`poll`、`epoll` 是 Linux 上 **I/O
多路复用**的三代接口：让**一个线程同时等待多个文件描述符**（socket、管道、定时器……）中任意一个就绪。它们是高并发网络服务器的基石。概念背景见
[阻塞 非阻塞
多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)。

## 它们解决什么问题

一个线程管理 10000 个连接，如果逐个阻塞 `read`，只要一个没数据就卡住全部；逐个非阻塞轮询又浪费
CPU。**多路复用**让内核告诉你"哪些 fd 已经就绪"，应用只处理有事件的。

## select

``` c
#include <sys/select.h>
fd_set rfds; FD_ZERO(&rfds);
FD_SET(srv, &rfds); FD_SET(c1, &rfds); FD_SET(c2, &rfds);
int maxfd = max(srv, max(c1, c2));
struct timeval tv = {5, 0};
int n = select(maxfd + 1, &rfds, NULL, NULL, &tv);       // 阻塞直到有 fd 可读或超时
if (FD_ISSET(srv, &rfds)) { /* accept */ }
```

  - 用**位图** `fd_set`，每次调用都要重新设置（会被内核修改）；
  - 上限 **`FD_SETSIZE` = 1024**（编译期固定）；
  - 每次调用 **把整个集合从用户态拷贝到内核**，内核**线性扫描**每个 fd，返回后应用又要线性扫描位图找就绪者：$O(n)$；
  - 跨平台最好（Windows、BSD、Linux 都有）。

## poll

``` c
#include <poll.h>
struct pollfd fds[N];
fds[0] = (struct pollfd){ .fd = srv, .events = POLLIN };
int n = poll(fds, nfds, 5000);                           // 超时 5000 ms
for (int i = 0; i < nfds; i++)
    if (fds[i].revents & POLLIN) { /* 可读 */ }
    else if (fds[i].revents & (POLLERR | POLLHUP)) { /* 出错 / 挂起 */ }
```

  - 用 `pollfd` **数组**，没有 1024 上限；输入 `events` 与输出 `revents` 分开，不必每次重置；
  - 但仍是每次全量拷贝 + 线性扫描：$O(n)$；
  - 与 select 一样，**每次调用要传入全部关注的 fd**。

## epoll（Linux 2.6+）

epoll 把"关注列表"**留在内核**，只在变化时更新；就绪的事件放在一个**就绪链表**里，`epoll_wait` 只返回就绪者：

``` c
#include <sys/epoll.h>
int ep = epoll_create1(EPOLL_CLOEXEC);                   // 创建 epoll 实例（内核里的红黑树 + 就绪链表）

struct epoll_event ev = { .events = EPOLLIN, .data.fd = srv };
epoll_ctl(ep, EPOLL_CTL_ADD, srv, &ev);                  // 注册一次

struct epoll_event events[1024];
for (;;) {
    int n = epoll_wait(ep, events, 1024, -1);            // 只返回就绪的 fd，数量 n 通常远小于总连接数
    for (int i = 0; i < n; i++) {
        int fd = events[i].data.fd;
        if (fd == srv) {
            int c = accept4(srv, NULL, NULL, SOCK_NONBLOCK);
            struct epoll_event e = { .events = EPOLLIN | EPOLLRDHUP, .data.fd = c };
            epoll_ctl(ep, EPOLL_CTL_ADD, c, &e);
        } else if (events[i].events & (EPOLLHUP | EPOLLERR | EPOLLRDHUP)) {
            epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL); close(fd);
        } else if (events[i].events & EPOLLIN) {
            /* 读数据，处理 */
        }
    }
}
```

三个系统调用：

| 调用              | 作用                                     |
| --------------- | -------------------------------------- |
| `epoll_create1` | 创建 epoll 实例，返回一个 fd                    |
| `epoll_ctl`     | 增 / 改 / 删关注的 fd 与事件（`ADD`、`MOD`、`DEL`） |
| `epoll_wait`    | 等待就绪事件，返回就绪列表                          |

表中两列：调用、作用。**事件开销与"就绪的 fd 数"相关，与"总 fd 数"无关**：1 万个空闲连接 + 10 个活跃连接，epoll
只处理 10 个。

## 复杂度与差异

| 特性        | select             | poll        | epoll                                    |
| --------- | ------------------ | ----------- | ---------------------------------------- |
| fd 数量上限   | 1024（`FD_SETSIZE`） | 无（受 ulimit） | 无（受 ulimit 与内存）                          |
| 每次调用传入    | 位图（全量）             | 数组（全量）      | **不需要**（已注册）                             |
| 用户 / 内核拷贝 | 每次全量               | 每次全量        | **一次注册**，返回时仅拷贝就绪事件                      |
| 内核查找就绪    | 线性扫描 $O(n)$        | 线性扫描 $O(n)$ | 回调驱动，$O(1)$（就绪链表）                        |
| 获知就绪      | 遍历位图 $O(n)$        | 遍历数组 $O(n)$ | 直接得到就绪列表 $O(k)$                          |
| 触发模式      | 水平                 | 水平          | **水平 + 边缘**                              |
| 平台        | 全平台                | POSIX       | **仅 Linux**（BSD 用 kqueue，Windows 用 IOCP） |

表中四列：特性、select、poll、epoll。

$$ T\_{\\text{select/poll}} = O(N),\\qquad T\_{\\text{epoll}} = O(K) $$

其中：$N$ 是监听的 fd 总数；$K$ 是本次真正就绪的 fd 数。连接数很大但活跃比例低（典型的长连接场景）时，epoll
的优势极为明显。少量连接（\< 几十）且大部分活跃时，三者差别不大，select/poll 反而更简单。

## 水平触发与边缘触发

``` c
ev.events = EPOLLIN;                // 水平触发 LT（默认）：只要缓冲里还有数据，每次 epoll_wait 都通知
ev.events = EPOLLIN | EPOLLET;      // 边缘触发 ET：仅在"状态变化"（新数据到达）时通知一次
```

  - **LT**：简单安全。可以只读一部分，下次仍会通知；
  - **ET**：必须配合**非阻塞** fd，**一次通知后循环读到 `EAGAIN`**，否则剩余数据不会再通知，连接"卡住"：

<!-- end list -->

``` c
for (;;) {
    ssize_t n = read(fd, buf, sizeof buf);
    if (n > 0) { process(buf, n); continue; }
    if (n == 0) { close_conn(fd); break; }
    if (errno == EAGAIN || errno == EWOULDBLOCK) break;      // 读空了
    if (errno == EINTR) continue;
    close_conn(fd); break;
}
```

对 **`accept`** 也一样：ET 下要循环 `accept` 到 `EAGAIN`。

其他标志：`EPOLLONESHOT`（触发一次后停用，需要 `EPOLL_CTL_MOD` 重新启用，用于多线程避免同一 fd
被两个线程处理）、`EPOLLEXCLUSIVE`（多个 epoll 实例监听同一 fd
时只唤醒一个，缓解惊群）、`EPOLLRDHUP`（对端关闭写端）、`EPOLLOUT`（可写，**只在有待发送数据时才关注**，否则水平触发会一直返回造成忙循环）。

## Python 与 Go 中的体现

``` python
import select, socket
ep = select.epoll()
ep.register(srv.fileno(), select.EPOLLIN)
for fd, ev in ep.poll(timeout=1):
    ...
# 更高层：selectors 模块自动选择 epoll / kqueue / poll
import selectors
sel = selectors.DefaultSelector()
sel.register(srv, selectors.EVENT_READ, data=accept_cb)
for key, mask in sel.select(): key.data(key.fileobj)
```

`asyncio`、Node.js（libuv）、Go 运行时的网络轮询器、Java
NIO（`Selector`）、Netty、Nginx、Redis 在 Linux 上底层全部用 epoll，见
[libuv 与
asio](https://junxnone.github.io/xwiki/#/0688_Network_Libuv_Asio)。

## 与其他机制的关系

  - **`io_uring`**：基于完成的新接口（提交队列 / 完成队列共享内存），可批量提交、减少系统调用，见 [Reactor 与
    Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)；
  - **kqueue**（BSD / macOS）、**IOCP**（Windows）、**event
    ports**（Solaris）：各平台等价物；
  - **普通文件不支持 epoll**（总是就绪），磁盘 I/O 需要线程池 / io\_uring / AIO；
  - **`signalfd`、`timerfd`、`eventfd`、`inotify`、`pidfd`**：把信号、定时器、唤醒、文件事件变成
    fd，纳入同一个 epoll 循环。

## 观察与调试

``` bash
strace -f -e trace=epoll_create1,epoll_ctl,epoll_wait,accept4 -p <PID>
ls -l /proc/<PID>/fd | grep eventpoll
cat /proc/<PID>/fdinfo/<epoll_fd>                 # 列出该 epoll 注册的 fd 与事件
ulimit -n; cat /proc/sys/fs/epoll/max_user_watches   # 单用户可注册的 fd 数
ss -tn | wc -l
```

## 常见问题

1.  **忙循环、CPU 100%**：对 `EPOLLOUT` 水平触发却没有待发送数据；对已关闭 fd 未移除；
2.  **ET 下连接卡住**：没有读到 `EAGAIN` 就返回；
3.  **fd 复用 / 关闭后事件仍到达**：关闭 fd 前先 `EPOLL_CTL_DEL`（关闭会自动移除，但 dup 过的 fd
    不会）；注意 fd 号被新连接复用导致的陈旧事件；
4.  **惊群**：多进程共享监听 fd，用 `SO_REUSEPORT` 或 `EPOLLEXCLUSIVE`；
5.  **`epoll_wait` 返回后做耗时操作**：阻塞整个事件循环，把重活放线程池；
6.  **普通文件放进 epoll**：返回 `EPERM`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [阻塞 非阻塞
    多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)
  - [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
  - [多进程
    多线程服务器](https://junxnone.github.io/xwiki/#/0683_Network_Process_Thread_Server)

## Reference

  - [epoll(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/epoll.7.html)
  - [select(2)](https://man7.org/linux/man-pages/man2/select.2.html) /
    [poll(2)](https://man7.org/linux/man-pages/man2/poll.2.html)
  - [The C10K problem](http://www.kegel.com/c10k.html)
  - [Epoll is fundamentally broken
    (讨论)](https://idea.popcount.org/2017-02-20-epoll-is-fundamentally-broken-12/)
