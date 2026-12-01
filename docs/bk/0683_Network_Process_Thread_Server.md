-----

| Title     | Network Process Thread Server                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:05Z`                               |
| Updated @ | `2026-12-01T14:55:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/683) |

-----

# 多进程 多线程服务器

[TCP
客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)
里的服务器一次只能处理一个客户端。让服务器**并发**服务多个客户端的传统方式是**多进程**和**多线程**——每个连接（或每个请求）由独立的执行流处理，代码仍可使用简单的阻塞式
I/O。当并发连接成千上万时，再转向
[事件驱动](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)。

## 并发模型总览

``` mermaid
flowchart TB
    A[并发服务器模型] --> B[迭代：一次一个，无并发]
    A --> C["多进程：fork / 预派生 prefork"]
    A --> D["多线程：每连接一线程 / 线程池"]
    A --> E["事件驱动：epoll + 单线程 / 多 Reactor"]
    A --> F["混合：多进程 × 事件循环 / 协程"]
```

图中：从简单到复杂，迭代式只能串行；多进程与多线程用阻塞 I/O
实现并发；事件驱动用少量线程处理大量连接；工业级服务器（Nginx、Netty）通常是多进程
/ 多线程与事件循环的混合。

## 多进程：fork

主进程 `accept` 后 `fork()` 一个子进程专门服务这个连接：

``` c
signal(SIGCHLD, SIG_IGN);                           // 自动回收子进程，避免僵尸进程
for (;;) {
    int c = accept(srv, NULL, NULL);
    pid_t pid = fork();
    if (pid == 0) {                                 // 子进程
        close(srv);                                 // 子进程不需要监听 socket
        handle(c);
        close(c);
        _exit(0);
    }
    close(c);                                       // 父进程关闭已连接 socket（引用计数减一）
}
```

``` python
import os, socket, signal
signal.signal(signal.SIGCHLD, signal.SIG_IGN)
srv = socket.socket(); srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("0.0.0.0", 9000)); srv.listen(128)
while True:
    conn, _ = srv.accept()
    if os.fork() == 0:
        srv.close()
        with conn:
            while (d := conn.recv(4096)): conn.sendall(d)
        os._exit(0)
    conn.close()
```

优缺点：

  - **隔离性好**：子进程崩溃不影响其他连接；内存独立，没有共享数据竞争；
  - **稳定**：可利用多核；
  - 创建进程**开销大**（fork 复制页表，虽然有写时复制 COW）；进程间通信需要管道 / 共享内存 / socket；
  - 并发数受进程数限制（几百到几千）。

### 预派生（prefork）

启动时**预先创建**一组工作进程，**共享同一个监听 socket**，各自 `accept`：

``` python
srv.listen(1024)
for _ in range(os.cpu_count() * 2):
    if os.fork() == 0:
        while True:                                 # 每个子进程自己 accept
            conn, _ = srv.accept()
            handle(conn)
```

避免了为每个连接 fork 的开销。\*\*Apache prefork MPM、Gunicorn（sync
worker）、PHP-FPM、PostgreSQL（每连接一进程）、Nginx（worker 进程 +
事件循环）\*\*都是这类设计。

## 多线程

### 每连接一线程

``` python
import threading
def handle(conn):
    with conn:
        while (d := conn.recv(4096)): conn.sendall(d)
while True:
    conn, _ = srv.accept()
    threading.Thread(target=handle, args=(conn,), daemon=True).start()
```

线程比进程轻（共享地址空间），创建快，通信容易（共享内存）；但：

  - 共享数据需要**加锁**，易出竞态和死锁；
  - 一个线程崩溃（段错误）会拖垮整个进程；
  - 每个线程有栈（Linux 默认约 8 MB 虚拟空间，实际按需提交）；成千上万线程时调度和内存开销显著；
  - Python 的 **GIL** 使 CPU 密集型任务无法多线程并行（I/O 密集仍有效）。

### 线程池

用**固定数量**的工作线程处理任务队列，限制并发度，避免线程爆炸：

``` python
from concurrent.futures import ThreadPoolExecutor
pool = ThreadPoolExecutor(max_workers=64)
while True:
    conn, _ = srv.accept()
    pool.submit(handle, conn)                       # 超出的连接在队列里等待
```

``` mermaid
flowchart LR
    L[监听线程 accept] --> Q[(任务队列)]
    Q --> W1[工作线程 1]
    Q --> W2[工作线程 2]
    Q --> W3[工作线程 N]
```

图中：监听线程把新连接放入队列；固定数量的工作线程从队列取连接处理。**线程池大小决定同时服务的连接数**，其余连接要排队；线程池满了而连接大量处于空闲状态（如长连接），会导致"明明没负载却新连接被拖住"的现象。

线程池设计要点：

  - **大小**：CPU 密集型 ≈ 核数；I/O 阻塞型可以更大，估算 $N\_{\\text{threads}} \\approx
    N\_{\\text{cores}}\\times\\left(1+\\dfrac{T\_{\\text{wait}}}{T\_{\\text{cpu}}}\\right)$，其中
    $T\_{\\text{wait}}$ 是任务等待 I/O 的时间，$T\_{\\text{cpu}}$ 是 CPU 计算时间；
  - **队列有界**并设置**拒绝策略**（排队、拒绝、降级），防止内存无限增长；
  - 为每次读写设置**超时**，防止慢客户端占住线程（Slowloris 攻击就是利用这一点）；
  - 避免在线程里做长时间阻塞调用而不设超时。

## 三种模型对比

| 维度        | 多进程（fork / prefork）                | 多线程（每连接 / 线程池）                | 事件驱动（epoll）               |
| --------- | ---------------------------------- | ----------------------------- | ------------------------- |
| 隔离性       | **强**（独立地址空间）                      | 弱（共享内存，一崩全崩）                  | 弱（单线程崩溃则全挂）               |
| 创建成本      | 高                                  | 中                             | **极低**                    |
| 通信 / 共享状态 | 需要 IPC                             | 方便（加锁）                        | 方便（单线程无锁）                 |
| 并发连接数     | 数百–数千                              | 数千–数万                         | **数十万+**                  |
| 编程难度      | 低（阻塞式）                             | 中（同步问题）                       | 高（回调 / 状态机 / 协程）          |
| CPU 多核利用  | 好                                  | 好                             | 需多 Reactor                |
| 阻塞操作影响    | 只阻塞自己                              | 只阻塞自己（线程池可能耗尽）                | **会阻塞整个循环**               |
| 典型        | Apache prefork、Gunicorn、PostgreSQL | Tomcat（BIO/线程池）、Apache worker | Nginx、Redis、Node.js、Netty |

表中四列：维度、多进程、多线程、事件驱动。

## 惊群（Thundering Herd）

多个进程 / 线程同时阻塞在**同一个监听 socket** 的 `accept`
上，一个连接到来时可能**唤醒所有等待者**，只有一个成功，其余白白被唤醒。

  - Linux 2.6 起 `accept` 已解决（只唤醒一个）；
  - 但 **`epoll` 多进程共享监听 fd**
    时仍可能出现，解决：`EPOLLEXCLUSIVE`（4.5+）、`SO_REUSEPORT`（3.9+）；
  - **`SO_REUSEPORT`**：多个进程各自创建监听 socket
    绑定同一端口，**内核按四元组哈希分发**连接，没有惊群、负载更均匀、可热升级（Nginx
    `listen ... reuseport`）；
  - Nginx 默认用 `accept_mutex` 串行化（新版本默认关）。

<!-- end list -->

``` python
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEPORT, 1)         # 每个进程各自 bind 同一端口
```

## 共享 socket：fork 之后的文件描述符

  - `fork` 后父子进程**共享同一个打开的连接**（引用计数 2），任一方 `close`
    并不会真正关闭，直到所有引用都关闭；因此父进程**必须关闭**已连接
    fd，子进程**必须关闭**监听 fd，否则连接无法正常结束（对端迟迟收不到 FIN）；
  - 设置 `FD_CLOEXEC` / `SOCK_CLOEXEC`，避免 `exec` 的子进程继承；
  - 线程共享同一个 fd 表，需避免两个线程同时对同一 fd 做不协调的读写。

## 观察与排错

``` bash
ps -ef --forest | grep server                     # 进程树
ps -eLf | grep server | wc -l                      # 线程数
top -H -p <PID>                                    # 按线程查看 CPU
ls /proc/<PID>/fd | wc -l; cat /proc/<PID>/status | grep -E "Threads|VmRSS"
ss -tnp | grep <PID>                               # 连接归属
ulimit -u                                          # 单用户最大进程/线程数
cat /proc/sys/kernel/threads-max /proc/sys/vm/max_map_count
sudo strace -f -p <PID> -e trace=accept4,clone,fork,read,write
jstack <PID>                                       # Java 线程栈：查看线程是否都在阻塞等待
py-spy dump --pid <PID>                            # Python
```

常见问题：

1.  **僵尸进程**：父进程没有 `wait`/忽略 SIGCHLD；
2.  **线程池耗尽**：全部线程被慢连接 / 阻塞调用占住，新请求排队，需要超时与限流；
3.  **连接数上去后内存暴涨**：每线程栈、每进程内存；调小栈（`ulimit
    -s`、`pthread_attr_setstacksize`）；
4.  **文件描述符泄漏**：异常路径未 `close`；
5.  **`Resource temporarily unavailable`（fork / pthread\_create
    失败）**：达到进程数限制（`ulimit -u`、cgroup pids.max）；
6.  **共享状态的竞态**：用锁、线程安全的数据结构，或避免共享（消息传递）。

## 选择建议

  - **连接数少（几十–几百）、请求处理偏计算、要求隔离或用阻塞库**：多进程 / 多线程池即可，简单可靠；
  - **大量并发长连接、I/O 密集**：事件驱动 + 协程 / Reactor，见 [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)；
  - **混合**：事件循环处理网络 I/O，线程池处理阻塞或 CPU 密集任务；多进程 + `SO_REUSEPORT` 用满多核；
  - 语言运行时的选择：Go（goroutine）、Erlang、Java 虚拟线程（Loom）让"每连接一个执行流"的写法重新变得可行。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [select poll
    epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)
  - [阻塞 非阻塞
    多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)
  - [Reactor
    模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)

## Reference

  - W. Richard Stevens - *UNIX Network Programming, Volume 1*, Chapter
    30: Client/Server Design Alternatives
  - [The C10K problem](http://www.kegel.com/c10k.html)
  - [socket(7) -
    SO\_REUSEPORT](https://man7.org/linux/man-pages/man7/socket.7.html)
  - [Nginx - Socket
    Sharding](https://www.nginx.com/blog/socket-sharding-nginx-release-1-9-1/)
