-----

| Title     | Network Go Net                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:27Z`                               |
| Updated @ | `2026-12-01T14:55:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/690) |

-----

# Go net 包

Go 把网络编程做成了**同步阻塞式的写法 + 内置的高并发运行时**：`net` 包的 `Accept`、`Read`、`Write`
看起来都是阻塞的，但底层由运行时的**网络轮询器（netpoller，基于 epoll / kqueue /
IOCP）**调度，`goroutine` 在 I/O 未就绪时被挂起而**不占用系统线程**。所以"每个连接一个
goroutine"既简单又高效，是写网络服务的首选之一。

## 基础：TCP 服务端与客户端

``` go
// server.go
package main

import (
    "bufio"
    "log"
    "net"
    "time"
)

func handle(c net.Conn) {
    defer c.Close()
    r := bufio.NewReader(c)
    for {
        c.SetReadDeadline(time.Now().Add(60 * time.Second))      // 空闲超时：每次读之前重设
        line, err := r.ReadString('\n')
        if err != nil { return }                                  // io.EOF（对端关闭）或超时
        c.SetWriteDeadline(time.Now().Add(10 * time.Second))
        if _, err := c.Write([]byte("echo: " + line)); err != nil { return }
    }
}

func main() {
    ln, err := net.Listen("tcp", ":9000")
    if err != nil { log.Fatal(err) }
    defer ln.Close()
    for {
        conn, err := ln.Accept()
        if err != nil {
            if ne, ok := err.(net.Error); ok && ne.Timeout() { continue }
            log.Print("accept:", err); continue
        }
        go handle(conn)                                           // 每个连接一个 goroutine
    }
}
```

``` go
// client.go
conn, err := net.DialTimeout("tcp", "127.0.0.1:9000", 3*time.Second)
if err != nil { log.Fatal(err) }
defer conn.Close()
conn.SetDeadline(time.Now().Add(5 * time.Second))            // 读写总截止时间
fmt.Fprintf(conn, "hello\n")
reply, _ := bufio.NewReader(conn).ReadString('\n')
fmt.Print(reply)
```

要点：

  - `Read` 返回的 `n` 可能小于缓冲，**`n > 0` 时先处理数据再看 `err`**；`io.EOF` 表示对端关闭；
  - `Write` 在阻塞模式下会**写完全部或返回错误**（内部循环），不必像 C 那样处理部分写；
  - 读写超时用 **Deadline**（绝对时间点，不是时长），**每次操作前要重设**；
  - `io.ReadFull(conn, buf)`、`io.Copy(dst, src)`、`bufio.Reader/Scanner`
    用来处理分帧，见
    [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)。

## 并发模型：为什么 goroutine 够用

``` mermaid
flowchart LR
    G1["goroutine A：conn.Read 阻塞"] --> NP["netpoller（epoll）"]
    G2["goroutine B：conn.Read 阻塞"] --> NP
    G3["goroutine C：处理业务"] --> M["OS 线程 M（运行 P 上的 goroutine）"]
    NP -- 就绪 --> RQ["可运行队列"]
    RQ --> M
```

图中：goroutine 调用 `Read` 发现数据未就绪时，运行时把它**登记到 netpoller 并挂起**，线程转去运行其他
goroutine；epoll 报告 fd 可读后，该 goroutine 被放回可运行队列。**数以十万计的连接只需要少量系统线程**，每个
goroutine 初始栈仅约 2 KB（按需增长）。这相当于运行时替你实现了
[Reactor](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)，对开发者暴露为同步接口。

## 常用类型与函数

| 类型 / 函数                                                                        | 作用                                                                                         |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `net.Listen(network, addr)`                                                    | 监听，`network`：`tcp`、`tcp4`、`tcp6`、`unix`、`unixpacket`                                       |
| `net.Dial` / `DialTimeout` / `Dialer{Timeout, KeepAlive, LocalAddr, Resolver}` | 拨号；`Dialer.DialContext(ctx, ...)` 支持取消                                                     |
| `net.Conn`                                                                     | 面向流连接：`Read`、`Write`、`Close`、`SetDeadline`、`LocalAddr`、`RemoteAddr`                        |
| `net.PacketConn`                                                               | 面向数据报：`ReadFrom`、`WriteTo`，UDP 用 `net.ListenPacket("udp", ...)`                            |
| `net.TCPConn`                                                                  | 额外：`SetKeepAlive`、`SetKeepAlivePeriod`、`SetNoDelay`、`CloseRead`、`CloseWrite`、`SyscallConn` |
| `net.Resolver`                                                                 | DNS 解析：`LookupHost`、`LookupIP`、`LookupSRV`，可自定义 `Dial` 使用指定 DNS                            |
| `net.ParseIP` / `netip.Addr`（新） / `net.ParseCIDR`                              | 地址处理，`net/netip` 是更高效、可比较的类型                                                               |
| `net.JoinHostPort` / `SplitHostPort`                                           | 正确处理 IPv6 `[::1]:80`                                                                       |

表中两列：类型 / 函数、作用。

### 配置 TCP 选项

``` go
if tc, ok := conn.(*net.TCPConn); ok {
    tc.SetNoDelay(true)                            // 默认已开启 TCP_NODELAY
    tc.SetKeepAlive(true)
    tc.SetKeepAlivePeriod(30 * time.Second)
}
lc := net.ListenConfig{
    Control: func(network, address string, c syscall.RawConn) error {
        return c.Control(func(fd uintptr) {
            syscall.SetsockoptInt(int(fd), syscall.SOL_SOCKET, unix.SO_REUSEPORT, 1)   // golang.org/x/sys/unix
        })
    },
    KeepAlive: 30 * time.Second,
}
ln, _ := lc.Listen(ctx, "tcp", ":9000")
```

Go **默认开启 `TCP_NODELAY`** 与 keepalive（15 秒），与 C 默认不同，见 [Nagle
与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)。

### UDP

``` go
pc, _ := net.ListenPacket("udp", ":9001")
buf := make([]byte, 2048)
for {
    n, addr, err := pc.ReadFrom(buf)
    if err != nil { continue }
    pc.WriteTo(buf[:n], addr)
}
```

## context：取消与超时

``` go
ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()
var d net.Dialer
conn, err := d.DialContext(ctx, "tcp", "example.com:443")          // 超时或取消时中止拨号
// 取消正在阻塞的 Read：关闭连接，或 SetReadDeadline(time.Now())
go func() { <-ctx.Done(); conn.SetDeadline(time.Now()) }()
```

标准库的 HTTP 客户端 / 服务端都以 `context` 贯穿取消传播。

## 服务端实践

``` go
// 限制并发连接数
sem := make(chan struct{}, 10000)
for {
    conn, _ := ln.Accept()
    sem <- struct{}{}
    go func() { defer func(){ <-sem }(); handle(conn) }()
}

// 优雅停机：停止 accept，等待在途连接
srv := &http.Server{Addr: ":8080", Handler: mux}
go srv.ListenAndServe()
<-sigCh
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second); defer cancel()
srv.Shutdown(ctx)
```

  - 每个连接的读写**都要设置 Deadline**，否则慢客户端会永久占用 goroutine（Slowloris）；
  - 并发需要的共享状态要加锁（`sync.Mutex`、`sync.Map`）或通过 channel 通信；
  - **goroutine 泄漏**：连接结束时要确保关联的 goroutine 都退出（通过 `context`、关闭
    channel、关闭连接让阻塞的 `Read` 返回）；
  - 使用 `sync.Pool` 复用缓冲，减少 GC 压力；
  - 事件 / 帧协议用 `bufio` + 长度前缀，见
    [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)；`encoding/binary`
    处理字节序。

## TLS

``` go
cert, _ := tls.LoadX509KeyPair("fullchain.pem", "privkey.pem")
ln, _ := tls.Listen("tcp", ":8443", &tls.Config{Certificates: []tls.Certificate{cert}, MinVersion: tls.VersionTLS12})
conn, _ := tls.Dial("tcp", "example.com:443", &tls.Config{ServerName: "example.com"})     // 默认校验证书
// mTLS：ClientAuth: tls.RequireAndVerifyClientCert, ClientCAs: pool，见 [mTLS 双向认证]
// 密钥日志：&tls.Config{KeyLogWriter: f}，见 [TLS 抓包与解密]
```

## 生态与性能

  - 标准库：`net/http`（HTTP/1.1、HTTP/2
    自动）、`net/rpc`、`net/textproto`、`crypto/tls`；
  - 框架：gRPC-Go、Gin / Echo / Fiber、`quic-go`（QUIC / HTTP/3）、`gnet` /
    `evio` / `netpoll`（直接使用 epoll 的高性能事件循环，减少 goroutine 开销）；
  - 观察：

<!-- end list -->

``` bash
go tool pprof http://localhost:6060/debug/pprof/goroutine          # goroutine 数量与栈（net/http/pprof）
GODEBUG=netdns=go+2 ./server                                       # 观察 DNS 解析（纯 Go 或 cgo）
ss -tnp | grep server; ls /proc/<PID>/fd | wc -l
```

## 常见问题

1.  **`too many open files`**：`ulimit -n`（Go 1.19 起自动提高软限制到硬限制）、关闭连接遗漏；
2.  **goroutine 泄漏**：缺少超时 / 取消；用 `pprof` 的 goroutine profile 排查；
3.  **读取阻塞不退出**：用 `SetReadDeadline` 或关闭连接；
4.  **DNS 解析慢**：Go 默认纯 Go 解析器，行为随 `GODEBUG=netdns`、`/etc/nsswitch.conf`
    变化；容器里 `ndots` 导致多次查询；
5.  **半关闭**：`TCPConn.CloseWrite()` 通知"我发完了"但仍可读；
6.  **忽略 `n > 0` 与 `err` 同时出现**：`Read` 可能返回数据同时返回 `io.EOF`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [TCP
    客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)
  - [异步 IO
    框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)
  - [HTTP
    客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)

## Reference

  - [Go net package](https://pkg.go.dev/net)
  - [Go netpoll -
    runtime/netpoll.go](https://github.com/golang/go/blob/master/src/runtime/netpoll.go)
  - [Go Concurrency Patterns](https://go.dev/blog/pipelines)
  - [net/http/pprof](https://pkg.go.dev/net/http/pprof)
