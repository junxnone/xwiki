-----

| Title     | Programing Socket                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2021-01-12T02:13:41Z`                               |
| Updated @ | `2026-12-01T07:55:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/109) |

-----

# Socket

  - Socket - 套接字
  - Server - Client
  - TCP/IP/UDP 传输层 之上
  - UNIX
      - `Open-Read-Write-Close` - `Connect-Recv-Send-Disconnect`

**Socket（套接字）** 是应用程序访问网络的编程接口：操作系统把"一条网络通信的端点"抽象成一个**文件描述符**，应用用
`socket()` 创建、`bind/connect` 指定地址、`send/recv`（或
`read/write`）收发数据，协议栈（TCP/UDP、IP）在内核里完成。它位于**传输层之上**，网络协议背景见
[网络 RoadMap](/0569_Network_RoadMap)。

-----

| ![image](media/b08de7b1ee3d948a6c2ac948098e5f17b0bc88cc.png) | ![image](media/5af42a7e9dab675fea8d3f47566017a11277d160.png) |
| ------------------------------------------------------------ | ------------------------------------------------------------ |

## 通信流程

### TCP（面向连接）

``` mermaid
sequenceDiagram
    participant S as 服务端
    participant C as 客户端
    S->>S: socket() 创建
    S->>S: bind() 绑定地址和端口
    S->>S: listen() 开始监听
    C->>C: socket() 创建
    C->>S: connect() 发起连接（三次握手）
    S->>S: accept() 取出已完成握手的连接，返回新的 socket
    C->>S: send() 请求
    S->>C: recv() 收到后 send() 响应
    C->>C: close()
    S->>S: close()
```

图中：

  - 服务端先用 `socket → bind → listen` 准备好**监听套接字**，`accept`
    阻塞等待连接，每接受一个连接返回一个**新的已连接套接字**，原来的监听套接字继续监听；
  - 客户端只需要 `socket → connect`，操作系统自动给它分配一个临时源端口，不需要 `bind`；
  - `connect` 返回时 TCP 三次握手已经完成，之后双方用 `send/recv` 收发字节流；
  - 任何一方 `close`/`shutdown` 触发四次挥手。TCP 是**字节流**，没有消息边界，需要应用自己处理"粘包/拆包"。

### UDP（无连接）

UDP 没有 `listen/accept/connect` 的握手：服务端 `socket → bind`，然后直接 `recvfrom()`
接收并得到对端地址；客户端 `socket` 后直接 `sendto()`。每次 `sendto/recvfrom`
都是一个独立的**数据报**，保留消息边界，但**不保证可靠、不保证顺序**。

## C API

| API                                                            | Description     | Server | Client |
| -------------------------------------------------------------- | --------------- | ------ | ------ |
| socket()                                                       | 创建 socket       | ✅      | ✅      |
| bind()                                                         | 绑定地址端口          | ✅      | ❌      |
| listen()                                                       | 监听              | ✅      | ❌      |
| accept()                                                       | 接受连接            | ✅      | ❌      |
| connect()                                                      | 尝试连接            | ❌      | ✅      |
| send() <br> write() <br>writev() <br>sendmsg()<br> sendto()    | 发送数据            | ✅      | ✅      |
| recv() <br> read() <br> readv() <br> recvmsg() <br> recvfrom() | 接收数据            | ✅      | ✅      |
| close()<br> shutdown()                                         | 关闭连接            | ✅      | ✅      |
| setsockopt()<br>getsockopt()                                   | 设置/获取 socket 选项 | ✅      | ✅      |

表中四列：「API」，「Description」是作用，「Server」「Client」表示该端是否通常需要调用。辅助的字节序与地址转换函数见《[Socket
辅助函数](/0110_Programing_Socket_Function)》。

### 创建 socket

`int socket(int domain, int type, int protocol)`

  - domain

| Parameters         | Description |
| ------------------ | ----------- |
| AF\_INET           | IPv4 地址     |
| AF\_INET6          | IPv6 地址     |
| AF\_LOCAL/AF\_UNIX | 绝对路径名       |
| AF\_ROUTE          | 路由套接字       |

  - type

| Parameters      | Description                |
| --------------- | -------------------------- |
| SOCK\_STREAM    | 数据流                        |
| SOCK\_DGRAM     | 数据报                        |
| SOCK\_RAW       | 原始套接字，直接访问 IP 层（需要 root）   |
| SOCK\_PACKET    | 直接访问链路层（已被 `AF_PACKET` 取代） |
| SOCK\_SEQPACKET | 有序分组                       |

  - protocol

| Parameters    | Description                            |
| ------------- | -------------------------------------- |
| IPPROTO\_TCP  | TCP传输协议 `Transmission Control Protocl` |
| IPPTOTO\_UDP  | UDP传输协议 `Unix Datagram Protocol`       |
| IPPROTO\_SCTP | STCP传输协议                               |
| IPPROTO\_TIPC | TIPC传输协议                               |

> SOCK\_STREAM不可以跟IPPROTO\_UDP组合

实际使用时 `protocol` 常常填 `0`，由系统根据 `domain` 与 `type` 选择默认协议：`socket(AF_INET,
SOCK_STREAM, 0)` 就是 TCP，`socket(AF_INET, SOCK_DGRAM, 0)` 就是 UDP。出错返回
`-1` 并设置 `errno`。

### Bind

`int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen)`

  - 把 socket 与本机的**地址 + 端口**绑定；服务端必须绑定（客户端通常省略，由系统自动分配）；
  - 绑定 `INADDR_ANY`（0.0.0.0）表示监听本机所有网卡，绑定 `127.0.0.1` 只允许本机访问；
  - 端口 \< 1024 需要 root 权限；
  - 地址和端口要用网络字节序，见《[Socket 辅助函数](/0110_Programing_Socket_Function)》；
  - 常见错误 `Address already in use`：端口被占用，或上次连接仍处于 `TIME_WAIT`，设置
    `SO_REUSEADDR` 解决。

### Listen 与 Accept

  - `int listen(int sockfd, int backlog)`：把 socket 转为被动监听状态，`backlog`
    是**已完成握手但还没被 `accept` 取走的连接队列**长度上限（实际上限还受内核 `net.core.somaxconn`
    限制）；
  - `int accept(int sockfd, struct sockaddr *addr, socklen_t
    *addrlen)`：取出一个连接，返回新的 socket，`addr` 返回对端地址；没有连接时阻塞。

## 最小示例（TCP echo）

``` c
// server.c：回显服务器
#include <arpa/inet.h>
#include <netinet/in.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

int main(void) {
    int ls = socket(AF_INET, SOCK_STREAM, 0);
    int on = 1; setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);   // 重启后能立即重新绑定

    struct sockaddr_in a = {0};
    a.sin_family = AF_INET; a.sin_addr.s_addr = htonl(INADDR_ANY); a.sin_port = htons(8080);
    if (bind(ls, (struct sockaddr *)&a, sizeof a) < 0 || listen(ls, 128) < 0) { perror("bind/listen"); return 1; }

    for (;;) {
        int c = accept(ls, NULL, NULL);               // 阻塞等待连接
        if (c < 0) continue;
        char buf[1024]; ssize_t n;
        while ((n = recv(c, buf, sizeof buf, 0)) > 0) send(c, buf, n, 0);   // 收到什么发回什么
        close(c);                                      // n == 0 表示对端关闭
    }
}
```

``` c
// client.c
int s = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in a = {0};
a.sin_family = AF_INET; a.sin_port = htons(8080);
inet_pton(AF_INET, "127.0.0.1", &a.sin_addr);
connect(s, (struct sockaddr *)&a, sizeof a);
send(s, "hello", 5, 0);
char buf[64]; ssize_t n = recv(s, buf, sizeof buf, 0);
```

这个服务器**一次只服务一个连接**（循环里处理完才 accept 下一个）。并发服务需要多进程/多线程，或 I/O
多路复用（`select/poll/epoll`），见《[epoll](https://junxnone.github.io/linux/#/0401_Linux_Kernel_Network_epoll)》。

## 常用 socket 选项（setsockopt）

| 选项                            | 层级            | 作用                            |
| ----------------------------- | ------------- | ----------------------------- |
| `SO_REUSEADDR`                | `SOL_SOCKET`  | 允许绑定处于 `TIME_WAIT` 的地址，服务重启必备 |
| `SO_REUSEPORT`                | `SOL_SOCKET`  | 多个进程 / 线程绑定同一端口，内核负载均衡        |
| `SO_KEEPALIVE`                | `SOL_SOCKET`  | 开启 TCP 保活探测，检测"死连接"           |
| `SO_RCVBUF` / `SO_SNDBUF`     | `SOL_SOCKET`  | 接收 / 发送缓冲区大小                  |
| `SO_RCVTIMEO` / `SO_SNDTIMEO` | `SOL_SOCKET`  | 阻塞调用的超时                       |
| `TCP_NODELAY`                 | `IPPROTO_TCP` | 关闭 Nagle 算法，降低小包延迟            |
| `SO_LINGER`                   | `SOL_SOCKET`  | `close` 时是否等待数据发完             |

表中三列：「选项」，「层级」，「作用」。

## 常见问题

  - **`send/recv` 返回值**：`send` 可能只发送了一部分，要循环直到发完；`recv` 返回 `0`
    表示对端正常关闭，`-1` 且 `errno == EINTR` 要重试；
  - **TCP 粘包/拆包**：TCP 是字节流，一次 `recv` 不一定对应一次
    `send`；需要用长度前缀、分隔符或固定长度来切分消息；
  - **阻塞 vs 非阻塞**：默认阻塞；高并发用非阻塞 + `epoll`；
  - **`SIGPIPE`**：向已关闭的连接写会收到 `SIGPIPE` 终止进程，用 `send(..., MSG_NOSIGNAL)`
    或忽略该信号；
  - **字节序**：端口、地址要转成网络字节序，见《[Socket
    辅助函数](/0110_Programing_Socket_Function)》；
  - **查看连接状态**：`ss
    -tanp`，见《[ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)》。

## Reference

  - [socket 简介](http://c.biancheng.net/view/2123.html)
  - [socket samples](https://github.com/shineyr/Socket)
  - [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
