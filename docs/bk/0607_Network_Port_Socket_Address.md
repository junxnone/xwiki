-----

| Title     | Network Port Socket Address                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:51Z`                               |
| Updated @ | `2026-12-01T14:04:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/607) |

-----

# 端口与套接字地址

IP 地址把数据送到**主机**，**端口号**再把数据送到主机上的**具体应用**。"IP +
端口"合起来叫**套接字地址**，两端的套接字地址加上协议，就唯一确定一条连接。

## 端口号

  - 16 位无符号整数，范围 0–65535；
  - 属于传输层（TCP 和 UDP 各有一套独立的端口空间，TCP 80 与 UDP 80 互不冲突）。

| 范围          | 名称               | 说明                                                  |
| ----------- | ---------------- | --------------------------------------------------- |
| 0–1023      | 知名端口（Well-known） | 由 IANA 分配，Linux 下绑定需要 root 或 `CAP_NET_BIND_SERVICE` |
| 1024–49151  | 注册端口             | 应用向 IANA 注册，如 MySQL 3306、PostgreSQL 5432            |
| 49152–65535 | 动态 / 私有端口        | 客户端临时端口（Linux 默认约 32768–60999）                      |

表中三列：范围、名称、说明。

常见知名端口：

| 端口                 | 协议      | 服务                         |
| ------------------ | ------- | -------------------------- |
| 22                 | TCP     | SSH                        |
| 53                 | UDP/TCP | DNS                        |
| 67/68              | UDP     | DHCP                       |
| 80 / 443           | TCP     | HTTP / HTTPS               |
| 123                | UDP     | NTP                        |
| 25 / 587 / 993     | TCP     | SMTP / 提交 / IMAPS          |
| 3306 / 5432 / 6379 | TCP     | MySQL / PostgreSQL / Redis |
| 3389               | TCP     | 远程桌面 RDP                   |

表中三列：端口、协议、服务。`/etc/services` 保存了名字与端口的映射。

## 套接字与四元组

  - **套接字地址**：`IP:端口`，如 `10.0.0.5:443`；
  - **套接字（Socket）**：操作系统提供给应用的通信端点，是一个文件描述符；
  - 一条 TCP 连接由 **四元组** 唯一标识（加上协议为五元组）：

$$ (\\text{源 IP},\\ \\text{源端口},\\ \\text{目的 IP},\\ \\text{目的端口}) $$

其中：四个值共同确定一条连接；任一个不同就是另一条连接。因此服务器的 443 端口可以同时服务成千上万个客户端——它们的源 IP
或源端口不同，每个连接是一个独立的四元组。

``` mermaid
flowchart LR
    C1["客户端 A<br/>1.1.1.1:50001"] --> S["服务器<br/>10.0.0.5:443"]
    C2["客户端 A<br/>1.1.1.1:50002"] --> S
    C3["客户端 B<br/>2.2.2.2:50001"] --> S
```

图中：三条到服务器 443 端口的连接，源地址或源端口各不相同，所以是三个不同的连接；服务器端口始终是 443。

## 服务端与客户端怎么用端口

  - **服务端**：`bind()` 到固定端口，`listen()` 等待连接；
  - **客户端**：不指定端口，由内核从临时端口范围里挑一个（`connect()` 时自动 bind）；
  - 同一源 IP 对同一目标 `IP:端口` 能建立的最大连接数受临时端口数量限制，见
    [TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)。

<!-- end list -->

``` bash
ss -ltnp                              # 本机监听的 TCP 端口及进程
ss -lunp                              # UDP
ss -tn state established '( dport = :443 )'
sysctl net.ipv4.ip_local_port_range   # 临时端口范围
sysctl net.ipv4.ip_unprivileged_port_start   # 非特权可绑定的最小端口（默认 1024）
lsof -i :8080                         # 谁占用了 8080
```

## 绑定地址：0.0.0.0、127.0.0.1 与具体 IP

服务监听的**地址**决定谁能连上：

| 绑定地址                | 含义                      | 谁能访问                |
| ------------------- | ----------------------- | ------------------- |
| `127.0.0.1:8080`    | 仅回环                     | 只有本机                |
| `0.0.0.0:8080`      | 所有 IPv4 接口              | 本机及网络上的其他主机（受防火墙约束） |
| `192.168.1.10:8080` | 指定接口                    | 通过该地址可达的客户端         |
| `[::]:8080`         | 所有 IPv6 接口（通常同时接受 IPv4） | 所有                  |

表中三列：绑定地址、含义、谁能访问。"本机能访问但别人连不上"的首要原因就是服务只绑定了 `127.0.0.1`。

``` python
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)   # 允许重启后立即重新绑定（避开 TIME_WAIT 残留）
s.bind(("0.0.0.0", 8080))
s.listen(128)
print(s.getsockname())                                    # ('0.0.0.0', 8080)
```

## 端口复用

  - `SO_REUSEADDR`：允许绑定处于 TIME\_WAIT 的地址，服务重启必备；
  - `SO_REUSEPORT`：允许多个进程 /
    线程绑定**同一个端口**，内核按四元组哈希分发连接，用于多进程服务器扩展多核（Nginx
    `reuseport`）。

## 常见问题

1.  **`Address already in use`**：端口被占用或处于 TIME\_WAIT；`ss -ltnp | grep
    :端口`，设置 `SO_REUSEADDR`；
2.  **`Permission denied` 绑定 80**：非 root 不能绑定 1024 以下端口；使用 `setcap
    cap_net_bind_service=+ep` 或反向代理；
3.  **端口通但服务不通**：端口开放仅表示有进程监听，应用层可能仍有问题；
4.  **端口扫描**：`nc -zv host 1-1024`、`nmap`（仅用于授权的目标），见
    [nmap](https://junxnone.github.io/xwiki/#/0658_Network_Nmap)；
5.  **NAT 后的端口**：外网看到的端口可能被 NAT 改写，与内网端口不同。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [TCP 状态机与
    TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)
  - [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)

## Reference

  - [IANA Service Name and Transport Protocol Port Number
    Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
  - [RFC 6335 - IANA Procedures for Service Names and Port
    Numbers](https://www.rfc-editor.org/rfc/rfc6335)
  - [socket(7) - Linux manual
    page](https://man7.org/linux/man-pages/man7/socket.7.html)
