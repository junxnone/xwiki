-----

| Title     | Network Python Socket Asyncio                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:24Z`                               |
| Updated @ | `2026-12-01T14:55:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/689) |

-----

# Python socket 与 asyncio

Python 有三层网络编程接口：**`socket`**（底层 BSD socket 封装）、**`selectors` /
`select`**（多路复用）、**`asyncio`**（高层异步框架，协程 + 事件循环）。本文从 `socket` 的细节讲到
`asyncio` 的服务端 / 客户端、并发控制与常见陷阱。基础流程见 [TCP
客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)，原理见
[异步 IO
框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)。

## socket 模块要点

``` python
import socket

# 创建：地址族 + 类型
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)         # IPv4 TCP；AF_INET6 → IPv6；SOCK_DGRAM → UDP；AF_UNIX → Unix 套接字

# 常用选项
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)        # 快速重启
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEPORT, 1)        # 多进程共享端口（Linux）
s.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)        # 关闭 Nagle，见 [Nagle 与延迟确认]
s.setsockopt(socket.SOL_SOCKET, socket.SO_KEEPALIVE, 1)        # TCP 保活
s.setsockopt(socket.IPPROTO_TCP, socket.TCP_KEEPIDLE, 60)      # Linux：空闲 60 秒开始探测
s.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 1 << 20)     # 接收缓冲（关闭自动调节，慎用）

# 超时与阻塞模式
s.settimeout(5)            # 超时模式：阻塞调用最多等 5 秒，超时抛 socket.timeout (TimeoutError)
s.setblocking(False)       # 非阻塞：立即返回，无数据抛 BlockingIOError
s.settimeout(None)         # 永远阻塞（默认）

# 地址解析：同时支持 IPv4 / IPv6
for family, type_, proto, canon, sockaddr in socket.getaddrinfo("example.com", 443, type=socket.SOCK_STREAM):
    print(family, sockaddr)
conn = socket.create_connection(("example.com", 80), timeout=5)       # 自动遍历所有地址，推荐
srv  = socket.create_server(("::", 9000), family=socket.AF_INET6, dualstack_ipv6=True, backlog=1024)    # 双栈服务端
```

### 收发的正确姿势

``` python
data = s.recv(4096)            # 可能少于请求；返回 b"" = 对端关闭（EOF）
s.sendall(b"...")              # 循环发完；send() 可能只发一部分，返回已发字节数
data, addr = u.recvfrom(2048)  # UDP
f = s.makefile("rwb")          # 文件接口：readline()、read(n)，带缓冲（适合文本协议）

def recv_exact(sock, n):       # 读满 n 字节，见 [粘包与拆包]
    buf = bytearray()
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk: raise ConnectionError("对端关闭")
        buf += chunk
    return bytes(buf)
```

### TLS

``` python
import ssl
ctx = ssl.create_default_context()                           # 默认校验证书与主机名
with socket.create_connection(("example.com", 443)) as raw:
    with ctx.wrap_socket(raw, server_hostname="example.com") as tls:      # SNI + 主机名校验
        tls.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
        print(tls.version(), tls.cipher())
# 服务端：ctx = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER); ctx.load_cert_chain("fullchain.pem", "privkey.pem")
# 解密抓包：设置 ctx.keylog_filename 或环境变量 SSLKEYLOGFILE，见 [TLS 抓包与解密]
```

## selectors：自己写事件循环

见 [Reactor
模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
与 [select poll
epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)。`selectors.DefaultSelector()`
在 Linux 上选 epoll。适合学习与小工具，复杂程序应使用 `asyncio`。

## asyncio：协程与事件循环

`asyncio`（标准库，3.4+，3.7 起 API 稳定）：用 `async def` 定义协程，`await` 挂起等待
I/O，事件循环在后台用 epoll / kqueue / IOCP 调度。

### 流式 API（Streams）：服务端与客户端

``` python
import asyncio

async def handle(reader: asyncio.StreamReader, writer: asyncio.StreamWriter):
    peer = writer.get_extra_info("peername")
    try:
        while True:
            line = await asyncio.wait_for(reader.readline(), timeout=60)   # 空闲 60 秒断开
            if not line: break                                              # 对端关闭
            writer.write(line.upper())
            await writer.drain()                                            # 背压：缓冲过大时在此等待
    except (asyncio.TimeoutError, ConnectionResetError):
        pass
    finally:
        writer.close()
        await writer.wait_closed()

async def main():
    server = await asyncio.start_server(handle, "0.0.0.0", 9000, backlog=1024, reuse_port=True)
    async with server:
        await server.serve_forever()

asyncio.run(main())
```

``` python
async def client():
    reader, writer = await asyncio.open_connection("127.0.0.1", 9000)
    writer.write(b"hello\n"); await writer.drain()
    print(await reader.readline())
    writer.close(); await writer.wait_closed()
asyncio.run(client())
```

`StreamReader` 提供 `read(n)`、`readexactly(n)`（读满 n
字节，帧协议很有用）、`readline()`、`readuntil(sep)`；`StreamWriter.drain()`
是**背压**的关键：忘记调用会让写缓冲无限增长。

### 并发：create\_task 与 gather / TaskGroup

``` python
async def fetch(host):
    r, w = await asyncio.open_connection(host, 80)
    w.write(f"HEAD / HTTP/1.0\r\nHost: {host}\r\n\r\n".encode()); await w.drain()
    status = (await r.readline()).decode().strip()
    w.close(); await w.wait_closed()
    return host, status

async def main():
    hosts = ["example.com", "python.org", "github.com"]
    results = await asyncio.gather(*(fetch(h) for h in hosts), return_exceptions=True)      # 并发执行
    for r in results: print(r)
    # Python 3.11+：结构化并发
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fetch(h)) for h in hosts]                                    # 任一失败则取消其余
asyncio.run(main())
```

### 限制并发、超时与取消

``` python
sem = asyncio.Semaphore(50)                        # 同时最多 50 个
async def limited(host):
    async with sem:
        async with asyncio.timeout(5):             # 3.11+；旧版用 asyncio.wait_for
            return await fetch(host)

task = asyncio.create_task(long_job())
task.cancel()                                      # 在 await 点抛 CancelledError，需要做好清理（try/finally）
```

### 协议 / Transport API（低层、高性能）

``` python
class EchoProtocol(asyncio.Protocol):
    def connection_made(self, transport): self.transport = transport
    def data_received(self, data): self.transport.write(data)              # 回调式，开销比 Streams 低
    def connection_lost(self, exc): pass
loop = asyncio.get_running_loop()
server = await loop.create_server(EchoProtocol, "0.0.0.0", 9000)
```

UDP：`loop.create_datagram_endpoint(DatagramProtocol,
local_addr=...)`；Unix socket：`start_unix_server`；TLS：传入 `ssl=ctx`。

### 与阻塞代码协作

``` python
data = await asyncio.to_thread(blocking_function, arg)                       # 3.9+，丢到线程池
loop = asyncio.get_running_loop()
result = await loop.run_in_executor(None, cpu_bound, arg)                    # 或进程池（CPU 密集）
```

事件循环里**不能直接调用阻塞函数**（`time.sleep`、`requests.get`、同步 DB
驱动、`socket.getaddrinfo` 同步版），否则整个服务停摆。用 `asyncio.sleep`、`aiohttp`
/ `httpx.AsyncClient`、`asyncpg` / `aiomysql` /
`redis.asyncio`、`loop.getaddrinfo`。

## 性能与部署

  - **uvloop**：用 libuv 替换默认事件循环，通常快 2–4 倍：`import uvloop;
    asyncio.run(main(), loop_factory=uvloop.new_event_loop)`（旧版本
    `uvloop.install()`）；
  - **多核**：单个事件循环只用一个核——多进程（`uvicorn --workers N`、gunicorn +
    `UvicornWorker`）+ `SO_REUSEPORT`；
  - Web 框架：FastAPI / Starlette / aiohttp / Sanic / Quart；
  - 调试：`asyncio.run(main(), debug=True)` 或
    `PYTHONASYNCIODEBUG=1`，会提示耗时超过 100 ms 的回调（阻塞了循环）、未
    await 的协程。

<!-- end list -->

``` bash
python -X dev server.py                          # 开发模式，带更多警告
python -m asyncio                                # 支持顶层 await 的交互式 REPL
py-spy dump --pid <PID>                          # 观察卡在哪里
ss -tnp | grep python                            # 连接
```

## 常见陷阱

1.  **忘记 `await`**：协程对象创建了但没运行（`RuntimeWarning: coroutine ... was never
    awaited`）；
2.  **在协程中阻塞**：`time.sleep`、同步 HTTP / DB、CPU 密集计算；
3.  **`create_task` 的任务被垃圾回收**：要保持对任务的引用；
4.  **异常被吞掉**：未 await 的任务异常只在 GC 时记录；用 `TaskGroup` / `gather` 收集；
5.  **取消处理**：`CancelledError` 不要吞掉；在 `finally` 里清理；
6.  **没有背压**：只 `write` 不 `drain`；
7.  **不设超时**：对端不响应时协程永久挂起；
8.  **同一个 socket 多协程并发读**：会出错，读写要有单一所有者；
9.  **混用线程与事件循环**：从别的线程用 `loop.call_soon_threadsafe` /
    `asyncio.run_coroutine_threadsafe`；
10. **Windows**：默认 `ProactorEventLoop`（IOCP），某些 API 与 Linux 不同。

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

  - [Python socket - Low-level networking
    interface](https://docs.python.org/3/library/socket.html)
  - [asyncio - Asynchronous
    I/O](https://docs.python.org/3/library/asyncio.html)
  - [asyncio
    Streams](https://docs.python.org/3/library/asyncio-stream.html)
  - [uvloop](https://github.com/MagicStack/uvloop)
