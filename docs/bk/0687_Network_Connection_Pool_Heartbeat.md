-----

| Title     | Network Connection Pool Heartbeat                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:55:18Z`                               |
| Updated @ | `2026-12-01T14:55:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/687) |

-----

# 连接池与心跳

网络程序里有两个反复出现的工程问题：**连接的建立很昂贵**（握手、TLS、认证），所以要**复用**——这就是**连接池**；**长连接会悄悄失效**（对端宕机、NAT
超时、网络中断而无通知），所以要**探测**——这就是**心跳**。两者配合才能写出稳定的客户端和服务端。底层保活机制见 [TCP
Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)。

## 为什么要连接池

新建一个连接的成本：

$$ T\_{\\text{建连}} \\approx T\_{\\text{DNS}} + T\_{\\text{TCP}}
(1\\text{ RTT}) + T\_{\\text{TLS}} (1\\text{–}2\\text{ RTT}) +
T\_{\\text{认证 / 初始化}} $$

其中：每一项都以往返时延 RTT 为单位累加；对数据库还有登录、字符集设置、权限检查；对 HTTPS 要做证书验证与密钥协商。**跨地域（RTT
100 ms）时，每次新建 HTTPS 连接就是 300 ms 以上**。此外频繁建连会产生大量 TIME\_WAIT、耗尽临时端口，见
[TCP 状态机与
TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)。

连接池把已建立的连接**保存起来重复使用**：

``` mermaid
flowchart LR
    A[业务线程 / 协程] -- 借出 acquire --> P["连接池<br/>空闲队列 + 使用中计数"]
    P -- 有空闲 --> C1[复用连接]
    P -- 无空闲且未达上限 --> C2[新建连接]
    P -- 达到上限 --> W[等待 / 超时失败]
    A -- 归还 release --> P
    P --> D[(数据库 / 服务端)]
```

图中：业务代码从池里**借出**连接，用完**归还**；池里有空闲连接就直接复用，没有且未到上限就新建，到上限则排队等待（带超时）。

## 连接池的关键参数

| 参数                       | 含义                | 设置建议                                                |
| ------------------------ | ----------------- | --------------------------------------------------- |
| **最大连接数**（max）           | 池中最多同时存在的连接       | 不超过**下游能承受的并发**：数据库 `max_connections` 要为所有实例的池总和留余量 |
| **最小空闲**（min idle）       | 保持预热的连接数          | 避免低峰后高峰来临时的冷启动                                      |
| **获取超时**                 | 等待空闲连接的最长时间       | 几秒内，超时快速失败而不是无限排队                                   |
| **空闲超时**                 | 空闲多久后关闭连接         | 小于中间设备（NAT / 防火墙 / LB）的空闲超时                         |
| **最大生命周期**（max lifetime） | 连接使用多久后强制回收重建     | 平滑负载均衡、避免陈旧状态，加随机抖动防止同时过期                           |
| **校验方式**                 | 借出前 / 空闲时检测连接是否有效 | 见下文                                                 |
| **排队策略**                 | FIFO / LIFO       | LIFO 让少数连接保持热，其余可空闲回收                               |

表中三列：参数、含义、设置建议。

### 池大小怎么定

  - 过小：请求排队，延迟升高；
  - 过大：压垮数据库（连接占内存、上下文切换、锁争用）。数据库连接池常用经验公式（HikariCP 文档）：

$$ N\_{\\text{pool}} \\approx N\_{\\text{cores}} \\times 2 +
N\_{\\text{disks}} $$

其中：$N\_{\\text{cores}}$ 是数据库服务器 CPU 核数，$N\_{\\text{disks}}$
是有效磁盘数；这个数字通常是**几十**而不是几百。更严谨的做法：用 Little 定律
$L = \\lambda W$：并发数 = 到达速率 × 平均占用时间。

$$ N\_{\\text{needed}} \\approx \\lambda \\times W $$

其中：$\\lambda$ 是每秒需要使用连接的请求数；$W$ 是每次占用连接的平均时间（秒）。例：每秒 500 个请求，每个占用连接 20
ms → 约 10 个连接就够；再留 1.5–2 倍余量。**多实例部署要把总数相加**，别让 100 个 Pod 各开 50 个连接，把
5000 个连接压向数据库。

## 连接失效的几种方式

池里的连接可能已经**被对端或中间设备悄悄关闭**，借出后第一次使用才发现失败：

  - 服务端重启、主备切换、负载均衡摘除；
  - NAT / 防火墙 / 云 LB 的**空闲超时**丢弃映射（常 60 秒–350 秒）：对端不会发
    FIN，本端仍认为连接正常，写入后得到 RST 或超时；
  - 服务端的 `wait_timeout`、`idle_timeout` 主动关闭；
  - 网络中断、网线拔掉。

应对：

1.  **借出前校验**（validation query / `SELECT 1` / `PING`），增加一次往返，但最可靠；
2.  **后台定期探测**空闲连接，剔除坏连接（`testWhileIdle`、`keepalive`）；
3.  设置**空闲超时 \< 中间设备超时**，主动回收；
4.  开启 **TCP keepalive** 与**应用层心跳**；
5.  使用时**失败重试**（仅对幂等操作）：捕获连接错误，丢弃该连接，换一条重试一次；
6.  设置**最大生命周期**，周期性换新。

## 心跳（Heartbeat）

**心跳**是连接两端定期发送的小消息，用于：

  - **检测对端是否存活**（半开连接：一端已崩溃，另一端不知情）；
  - **保持中间设备的映射不过期**（NAT / 防火墙 / LB）；
  - 测量 RTT、检测网络质量；
  - 作为服务注册的"租约续期"。

### TCP 层与应用层的区别

| 特性        | TCP Keepalive   | 应用层心跳                                                                    |
| --------- | --------------- | ------------------------------------------------------------------------ |
| 检测对象      | 对端**TCP 栈**是否存活 | 对端**应用进程**是否正常处理                                                         |
| 默认间隔      | 2 小时（太长，需调整）    | 自定义（常 10–60 秒）                                                           |
| 能发现应用卡死   | 否（内核仍会回 ACK）    | **能**                                                                    |
| 穿透代理 / LB | 可能被忽略           | 带真实数据，更可靠                                                                |
| 实现        | 一个 socket 选项    | 需要协议支持（PING/PONG、WebSocket ping、gRPC keepalive、MQTT PINGREQ、HTTP/2 PING） |

表中三列：特性、TCP Keepalive、应用层心跳。生产环境**两者并用**：TCP keepalive
兜底回收资源，应用层心跳快速发现业务级失效。

### 心跳的设计

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务端
    loop 每 T 秒
        C->>S: PING（带序号 / 时间戳）
        S-->>C: PONG
    end
    Note over C: 连续 N 次未收到 PONG（或超时 Δ）→ 判定连接失效
    C->>C: 关闭连接，指数退避重连
```

图中：客户端定期发 PING，服务端回 PONG；连续丢失若干次或超过超时就判定连接失效，关闭并重连。

参数选择：

  - 心跳间隔 $T$：**小于中间设备的空闲超时**的 1/2–1/3（如 LB 超时 60 秒 → 间隔 20–30 秒）；
  - 失效判定：$\\text{超时} = k \\times T$（$k$ 常取 2–3），平衡**检测速度**与**误判**（网络抖动 /
    GC 暂停）；
  - 加入**随机抖动**，避免成千上万客户端同时发心跳（惊群）；
  - 服务端也要有**空闲超时**，关闭长期无心跳的僵尸连接，回收资源；
  - 心跳消息要**足够小**，且不应阻塞在业务数据后面（优先队列 / 独立通道）；
  - 心跳可以**搭车**：有业务数据时就不必单独发心跳。

<!-- end list -->

``` python
# asyncio 客户端心跳示例
async def heartbeat(writer, reader, interval=20, timeout=10):
    while True:
        await asyncio.sleep(interval + random.uniform(0, 3))          # 抖动
        writer.write(b"PING\n"); await writer.drain()
        try:
            line = await asyncio.wait_for(reader.readline(), timeout)
            if line != b"PONG\n": raise ConnectionError("bad pong")
        except (asyncio.TimeoutError, ConnectionError):
            writer.close(); raise                                        # 触发重连
```

## 重连策略

  - **指数退避 + 抖动**：$\\text{delay}=\\min(\\text{cap},\\
    \\text{base}\\cdot2^{n})+\\text{jitter}$，避免服务恢复瞬间被重连风暴压垮，见
    [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)；
  - 区分**可重试**（连接断开、超时、503）与**不可重试**（认证失败、协议错误）的错误；
  - 重连后**恢复状态**：重新订阅、续传、幂等重放；
  - 熔断（Circuit Breaker）：连续失败超过阈值暂停尝试，避免雪崩。

## 常见实现与配置

| 场景                 | 配置项                                                                                                                                                                |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| JDBC（HikariCP）     | `maximumPoolSize`、`minimumIdle`、`connectionTimeout`、`idleTimeout`、`maxLifetime`、`keepaliveTime`                                                                    |
| Python（SQLAlchemy） | `pool_size`、`max_overflow`、`pool_timeout`、`pool_recycle`、`pool_pre_ping=True`                                                                                      |
| Go `database/sql`  | `SetMaxOpenConns`、`SetMaxIdleConns`、`SetConnMaxLifetime`、`SetConnMaxIdleTime`                                                                                      |
| Redis 客户端          | 连接池大小、`health_check_interval`、`socket_keepalive`                                                                                                                   |
| HTTP 客户端           | requests `Session`（`HTTPAdapter(pool_connections, pool_maxsize)`）、Go `http.Transport{MaxIdleConnsPerHost, IdleConnTimeout}`、Java OkHttp `ConnectionPool`、curl 连接复用 |
| gRPC               | `keepalive_time`、`keepalive_timeout`、`permit_without_stream`                                                                                                       |
| SSH                | `ServerAliveInterval`、`ControlPersist`                                                                                                                             |
| 数据库代理              | PgBouncer、ProxySQL、RDS Proxy：集中池化，减少后端连接数                                                                                                                          |

表中两列：场景、配置项。

## 常见问题与排查

1.  **`Connection reset` / `Broken pipe`
    偶发**：连接被中间设备静默丢弃后复用，缩短空闲超时、加心跳、借出前校验；
2.  **"too many connections"**：池总和超过数据库上限；检查泄漏——**借出未归还**（异常路径没
    `finally`/`with`）；
3.  **请求偶发等待很久**：池耗尽，排队；增大池 / 缩短持有时间 / 加获取超时；
4.  **慢查询占住连接**：整体吞吐下降；
5.  **连接数随时间缓慢增长**：泄漏，用 `ss -tnp`、`SHOW PROCESSLIST` 对照；
6.  **长事务 / 未提交事务把连接带回池**：归还前回滚；
7.  **监控指标**：池使用率、等待数、等待时间、创建 / 销毁次数、失效剔除次数。

<!-- end list -->

``` bash
ss -tn state established '( dport = :5432 )' | wc -l          # 到数据库的连接数
ss -tnp | awk '{print $NF}' | sort | uniq -c | sort -rn | head
ss -to state established '( dport = :443 )' | head             # 查看 keepalive 计时器
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「10
Socket 编程」章节。

## 相关文章

  - [TCP
    Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)
  - [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)
  - [HTTP
    客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)

## Reference

  - [HikariCP - About Pool
    Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)
  - [Go database/sql - Managing
    connections](https://go.dev/doc/database/manage-connections)
  - [SQLAlchemy - Connection
    Pooling](https://docs.sqlalchemy.org/en/20/core/pooling.html)
  - [gRPC Keepalive](https://grpc.io/docs/guides/keepalive/)
