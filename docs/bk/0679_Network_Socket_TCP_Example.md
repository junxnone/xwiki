-----

| Title     | Network Socket TCP Example                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:54:52Z`                               |
| Updated @ | `2026-12-01T14:54:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/679) |

-----

# TCP 客户端与服务端示例

**Socket**（套接字）是应用访问网络的接口。TCP 编程遵循固定的流程：服务端 `socket → bind → listen →
accept → recv/send → close`，客户端 `socket → connect → send/recv →
close`。本文用 C、Python、Go 三种语言写出完整的示例，并说明每一步对应的协议行为。基础概念见
[端口与套接字地址](https://junxnone.github.io/xwiki/#/0607_Network_Port_Socket_Address)，UDP
见 [UDP
收发示例](https://junxnone.github.io/xwiki/#/0680_Network_Socket_UDP_Example)。

## 流程与协议动作

``` mermaid
sequenceDiagram
    participant S as 服务端
    participant C as 客户端
    S->>S: socket() 创建
    S->>S: bind(0.0.0.0:9000) 绑定
    S->>S: listen(backlog) 进入 LISTEN
    C->>C: socket()
    C->>S: connect() → 三次握手
    S->>S: accept() 取出已建立连接，得到新 fd
    C->>S: send("hello")
    S->>C: recv 到数据 → send 回复
    C->>S: close() → FIN
    S->>S: recv 返回 0（对端关闭）→ close()
```

图中：服务端有一个**监听 socket**（只负责接受连接）；每次 `accept` 返回一个**新的已连接
socket**，用于与该客户端收发；`connect` 触发三次握手（见 [TCP
三次握手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)）；`recv`
返回 0 表示对端已关闭写方向（收到 FIN）。

## Python：最简回显服务

``` python
# server.py：单连接顺序处理的回显服务
import socket

HOST, PORT = "0.0.0.0", 9000
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as srv:
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)    # 允许快速重启（避开 TIME_WAIT 占用）
    srv.bind((HOST, PORT))
    srv.listen(128)
    print(f"listening on {HOST}:{PORT}")
    while True:
        conn, addr = srv.accept()                                 # 阻塞直到有连接
        with conn:
            print("connected by", addr)
            while True:
                data = conn.recv(4096)                            # 返回 b"" 表示对端关闭
                if not data:
                    break
                conn.sendall(data)                                # sendall 保证全部发完
```

``` python
# client.py
import socket

with socket.create_connection(("127.0.0.1", 9000), timeout=5) as s:      # create_connection 会遍历 getaddrinfo 的所有地址（IPv4/IPv6）
    s.sendall(b"hello")
    print(s.recv(4096))                                                  # b'hello'
```

要点：

  - **`sendall` 与 `send`**：`send` 可能只发出一部分（返回实际字节数），`sendall` 循环直到全部写入；
  - **`recv(n)`** 最多返回 n 字节，**可能少于对端一次 send 的数据**（TCP 是字节流，没有消息边界），见
    [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)；
  - 设置**超时**：`s.settimeout(5)`，避免永久阻塞。

## 多客户端：每连接一个线程

上面的服务一次只能服务一个客户端。最简单的并发方式：

``` python
import socket, threading

def handle(conn, addr):
    with conn:
        while (data := conn.recv(4096)):
            conn.sendall(data)

with socket.socket() as srv:
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind(("0.0.0.0", 9000)); srv.listen(128)
    while True:
        conn, addr = srv.accept()
        threading.Thread(target=handle, args=(conn, addr), daemon=True).start()
```

连接数大时线程开销过高，改用 `asyncio` / epoll，见 [Python socket 与
asyncio](https://junxnone.github.io/xwiki/#/0689_Network_Python_Socket_Asyncio)、[多进程
多线程服务器](https://junxnone.github.io/xwiki/#/0683_Network_Process_Thread_Server)。

## C：POSIX socket API

``` c
// server.c  编译：gcc -Wall -o server server.c
#include <arpa/inet.h>
#include <netinet/in.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

int main(void) {
    int srv = socket(AF_INET, SOCK_STREAM, 0);
    int one = 1;
    setsockopt(srv, SOL_SOCKET, SO_REUSEADDR, &one, sizeof one);

    struct sockaddr_in addr = {0};
    addr.sin_family = AF_INET;
    addr.sin_addr.s_addr = htonl(INADDR_ANY);             // 0.0.0.0
    addr.sin_port = htons(9000);                          // 网络字节序，见 [字节序与协议封包]
    if (bind(srv, (struct sockaddr *)&addr, sizeof addr) < 0) { perror("bind"); return 1; }
    if (listen(srv, 128) < 0) { perror("listen"); return 1; }

    for (;;) {
        struct sockaddr_in cli; socklen_t len = sizeof cli;
        int fd = accept(srv, (struct sockaddr *)&cli, &len);
        if (fd < 0) { perror("accept"); continue; }
        char ip[INET_ADDRSTRLEN]; inet_ntop(AF_INET, &cli.sin_addr, ip, sizeof ip);
        printf("client %s:%d\n", ip, ntohs(cli.sin_port));

        char buf[4096]; ssize_t n;
        while ((n = recv(fd, buf, sizeof buf, 0)) > 0) {
            ssize_t off = 0;
            while (off < n) {                               // 处理"部分发送"
                ssize_t w = send(fd, buf + off, n - off, 0);
                if (w < 0) { perror("send"); break; }
                off += w;
            }
        }
        close(fd);
    }
}
```

``` c
// client.c
int fd = socket(AF_INET, SOCK_STREAM, 0);
struct sockaddr_in a = {.sin_family = AF_INET, .sin_port = htons(9000)};
inet_pton(AF_INET, "127.0.0.1", &a.sin_addr);
if (connect(fd, (struct sockaddr *)&a, sizeof a) < 0) { perror("connect"); return 1; }
send(fd, "hello", 5, 0);
char buf[64]; ssize_t n = recv(fd, buf, sizeof buf, 0);
write(1, buf, n);
close(fd);
```

C 的关键点：**检查每个系统调用的返回值**；`EINTR`（被信号中断）要重试；`SIGPIPE`（向已关闭的连接写）默认终止进程，用
`signal(SIGPIPE, SIG_IGN)` 或 `send(..., MSG_NOSIGNAL)`；推荐用
`getaddrinfo()` 同时支持 IPv4 / IPv6。

## Go：goroutine 模型

``` go
// server.go
package main

import (
    "io"
    "log"
    "net"
)

func main() {
    ln, err := net.Listen("tcp", ":9000")
    if err != nil { log.Fatal(err) }
    for {
        conn, err := ln.Accept()
        if err != nil { log.Print(err); continue }
        go func(c net.Conn) {                // 每连接一个 goroutine，运行时用 epoll 调度，代价很小
            defer c.Close()
            io.Copy(c, c)                    // 回显：读到什么写回什么
        }(conn)
    }
}
```

``` go
// client.go
conn, err := net.DialTimeout("tcp", "127.0.0.1:9000", 3*time.Second)
if err != nil { log.Fatal(err) }
defer conn.Close()
conn.Write([]byte("hello"))
buf := make([]byte, 1024)
n, _ := conn.Read(buf)
fmt.Println(string(buf[:n]))
```

Go 的阻塞式写法在内部由网络轮询器实现非阻塞，见 [Go net
包](https://junxnone.github.io/xwiki/#/0690_Network_Go_Net)。

## 观察运行中的连接

``` bash
python3 server.py &
ss -ltnp | grep 9000                              # 监听状态与进程
echo hello | nc 127.0.0.1 9000                    # 用 nc 当客户端
ss -tnp 'sport = :9000 or dport = :9000'          # ESTAB 连接
sudo tcpdump -ni lo 'tcp port 9000' -c 12         # 抓包看到：SYN, SYN+ACK, ACK, PSH, ACK, FIN ...
strace -e trace=network -f python3 server.py      # 观察 socket/bind/listen/accept/recv/send 系统调用
```

## 常见错误

| 错误                         | 原因与处理                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------- |
| `Address already in use`   | 端口被占用或 TIME\_WAIT 残留 → `SO_REUSEADDR`、换端口、`ss -ltnp`                                            |
| `Connection refused`       | 服务未监听 / 端口错 / 防火墙拒绝                                                                             |
| `Connection timed out`     | 网络不通 / 被防火墙丢弃，设置合理的 connect 超时                                                                  |
| `Connection reset by peer` | 对端异常关闭或发送了 RST                                                                                  |
| `Broken pipe`（EPIPE）       | 向已关闭的连接写，处理 `SIGPIPE`                                                                           |
| `Too many open files`      | fd 耗尽 → `ulimit -n`，别忘记 `close`                                                                 |
| 只收到部分数据                    | TCP 字节流，需要循环 `recv` 并自行分帧                                                                       |
| 连接"卡死"                     | 缺少超时 / 心跳，见 [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat) |
| 服务器重启后立即启动失败               | 没设 `SO_REUSEADDR`                                                                               |

表中两列：错误、原因与处理。

## 良好实践

1.  每个 socket 设置**超时**（连接、读、写），避免永久阻塞；
2.  **总是关闭** socket（`with` / `defer` / RAII）；
3.  优雅关闭：`shutdown(SHUT_WR)` 告知"我发完了"，再读完剩余数据；
4.  服务端设置合适的 `listen` backlog，见 [连接队列
    backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog)；
5.  使用 `getaddrinfo` 支持 IPv4 / IPv6，绑定 `::` 双栈；
6.  生产环境用成熟的框架 / 事件循环，不手写阻塞式服务；
7.  敏感数据加 TLS（Python `ssl`、Go `crypto/tls`、OpenSSL）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [UDP
    收发示例](https://junxnone.github.io/xwiki/#/0680_Network_Socket_UDP_Example)
  - [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)
  - [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)

## Reference

  - [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
  - [socket(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/socket.7.html)
  - [Python socket -
    HOWTO](https://docs.python.org/3/howto/sockets.html)
  - [Go net package](https://pkg.go.dev/net)
