-----

| Title     | Network TCP Nagle                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T12:25:13Z`                               |
| Updated @ | `2026-12-01T12:25:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/577) |

-----

# TCP Nagle 与延迟确认

TCP 头部至少 40 字节（IP + TCP），如果应用每次只发 1 字节，传输效率只有 $1/41$。Nagle
算法和延迟确认就是为减少这类**小包**而设计的，但它们组合起来会产生经典的"**40
ms 延迟**"问题。

## Nagle 算法：合并小包

规则（发送方）：

> 如果存在**已发送但未确认**的数据，则新的**小数据**（不足一个 MSS）先缓存，直到：① 之前的数据都被确认，或 ②
> 缓存的数据攒够一个 MSS，再发出。

效果：应用连续多次写小数据时，第一次立即发出，后续的在等待 ACK 期间合并成一个较大的段，减少小包数量。对 telnet、ssh
这类逐字符交互曾经非常有效。

$$ \\text{efficiency} = \\frac{\\text{payload}}{\\text{payload} + 40} $$

其中：

  - $\\text{payload}$：一个段携带的数据字节数；
  - 40：IPv4 头 20 字节 + TCP 头 20 字节（不含选项）。1 字节数据效率约 2.4%，1460 字节时约 97.3%。

## 延迟确认：合并 ACK

接收方收到数据后不一定立刻回 ACK，而是等待最多一小段时间（Linux 约 40 ms，最长 200 ms），期望：

  - 有应答数据可以**捎带**（ACK 搭便车）；
  - 或再收到一个段，**每两个全长段确认一次**。

这减少了纯 ACK 的数量。但收到**乱序段**或需要通知窗口更新时会立即确认。

## 两者叠加：40 ms 延迟

典型场景是**写-写-读**（应用把一条消息分两次 `send()`，然后等对方回复）：

``` mermaid
sequenceDiagram
    participant A as 发送方（开启 Nagle）
    participant B as 接收方（延迟确认）
    A->>B: 第一次 send：小段 1（立即发出）
    Note over A: 第二次 send 的小数据先缓存，等 ACK
    Note over B: 延迟确认，等待 40ms
    B-->>A: 40ms 后才回 ACK
    A->>B: 第二个小段（此时才发出）
    B-->>A: 应答数据
```

图中：发送方因 Nagle 等待第一个小段的 ACK，接收方因延迟确认等待 40 ms 才回 ACK，两者互相等待，导致第二个小段至少晚发 40
ms。请求-响应协议里每次请求多出约 40 ms 的延迟，吞吐被限制到每秒约 25 次，却完全不是网络问题。

## 解决方案

### 1\. 关闭 Nagle：`TCP_NODELAY`

``` c
int one = 1;
setsockopt(fd, IPPROTO_TCP, TCP_NODELAY, &one, sizeof(one));
```

``` python
sock.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
```

延迟敏感的应用（RPC、游戏、数据库客户端、HTTP/2、gRPC）几乎都应该打开。代价是应用如果频繁写小数据，会产生大量小包，因此应用要**自己合并写入**（先拼好完整消息再一次
`send`，或用 `writev`/`sendmsg` 一次提交多块）。

### 2\. 合并写：`TCP_CORK`（Linux）

`TCP_CORK` 像"塞住瓶口"：一直攒数据，直到攒满一个 MSS 或拔掉塞子（再设为 0）或超时 200 ms
才发送。适用于先写响应头、再 `sendfile` 发文件体，最后一并发出：

``` c
int on = 1, off = 0;
setsockopt(fd, IPPROTO_TCP, TCP_CORK, &on, sizeof(on));
write(fd, header, hlen);
sendfile(fd, file_fd, NULL, size);
setsockopt(fd, IPPROTO_TCP, TCP_CORK, &off, sizeof(off));   // 一次性发出
```

较新的 Linux 还可用 `MSG_MORE` 标志达到类似效果。

### 3\. 调整延迟确认：`TCP_QUICKACK`

`TCP_QUICKACK` 让接收方立即发 ACK；但它**不是永久设置**，内核会在之后恢复延迟确认，需要在每次 `recv`
后重新设置。接收端也可用 `ip route ... quickack 1` 为特定路由关闭延迟确认：

``` bash
sudo ip route change default via 10.0.0.1 dev eth0 quickack 1
```

## 如何判断是不是这个问题

1.  请求—响应的往返延迟稳定地比 RTT 多出**约 40 ms**（有的系统 200 ms）；
2.  抓包看到：小段 → 等待约 40 ms → 纯 ACK → 第二个小段；

<!-- end list -->

``` bash
sudo tcpdump -ni eth0 -ttt 'tcp port 8080' | head -20     # -ttt 显示相邻包间隔，找出固定的 ~40ms 间隔
strace -e trace=sendto,write,setsockopt -p <PID>           # 看应用是否分多次写，是否设置了 TCP_NODELAY
```

3.  对照实验：在客户端启用 `TCP_NODELAY`，若延迟消失，即可确认。

## 对吞吐的影响

  - **批量传输（大块数据）**：写入量大，Nagle 几乎不起作用，影响很小；
  - **小包高频场景**：关闭 Nagle 会增加包数和 CPU 开销，需要应用批处理；
  - 小包多时还可使用网卡的 **GSO/TSO**（大包分段卸载）减轻 CPU 负担。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「4
传输层」章节。

## 相关文章

  - 上一篇：[TCP 重传 快速重传
    SACK](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)
  - 下一篇：[TCP
    Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 896 - Congestion Control in IP/TCP Internetworks
    (Nagle)](https://www.rfc-editor.org/rfc/rfc896)
  - [RFC 1122 - Requirements for Internet Hosts (delayed
    ACK)](https://www.rfc-editor.org/rfc/rfc1122)
  - [tcp(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/tcp.7.html)
