-----

| Title     | Network SSH Tunnel                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:46:54Z`                               |
| Updated @ | `2026-12-01T14:46:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/675) |

-----

# SSH 隧道与端口转发

SSH 不仅能远程登录，还能在**加密的 SSH 连接里转发任意 TCP 流量**：访问内网服务、绕过防火墙限制、把本地服务暴露出去、做简易
SOCKS 代理。无需安装额外软件，只要能 SSH 登录，就能建隧道。SSH 基本使用见
[SSH](https://junxnone.github.io/linux/#/0011_Tools_Remote_ssh)。

## 三种端口转发

| 类型       | 选项   | 方向                              | 典型用途                       |
| -------- | ---- | ------------------------------- | -------------------------- |
| **本地转发** | `-L` | 本机监听端口 → 经 SSH 服务器 → 目标         | 访问只有跳板机能到的内网服务（数据库、Web 面板） |
| **远程转发** | `-R` | **服务器**监听端口 → 经 SSH → 本机 / 内网目标 | 把本机服务暴露到公网服务器（内网穿透）        |
| **动态转发** | `-D` | 本机开一个 **SOCKS5 代理**，目标由客户端指定    | 通过跳板机访问任意地址，类似简易 VPN       |

表中四列：类型、选项、方向、典型用途。

## 本地转发 `-L`

`ssh -L [本地绑定地址:]本地端口:目标主机:目标端口 用户@SSH服务器`：访问本机的某端口，流量就经 SSH 服务器转发到目标。

``` mermaid
flowchart LR
    C["本机 浏览器 / 客户端<br/>连 127.0.0.1:5433"] -- 本地端口 5433 --> SC[ssh 客户端]
    SC == SSH 加密隧道 ==> SS["SSH 跳板机 bastion"]
    SS -- 普通连接 --> DB["内网数据库 10.0.1.5:5432"]
```

图中：本机连接 `127.0.0.1:5433` 的数据被 ssh 客户端加密后送到跳板机，再由跳板机以明文（内网）连接真正的目标
`10.0.1.5:5432`。**加密只存在于本机到跳板机之间**；"目标主机"是**从 SSH 服务器的视角**解析的。

``` bash
ssh -L 5433:10.0.1.5:5432 user@bastion.example.com             # 访问本机 5433 即访问内网 10.0.1.5:5432
psql -h 127.0.0.1 -p 5433 -U app db                             # 使用
ssh -N -L 8080:localhost:80 user@server                         # -N 不执行远程命令，只转发；"localhost"是指 server 自己
ssh -f -N -L 8080:intranet-web:80 user@bastion                  # -f 转入后台
ssh -L 0.0.0.0:8080:intranet-web:80 user@bastion                # 绑定所有接口，局域网其他机器也能用（注意安全，需要 GatewayPorts 或显式绑定）
ssh -L 9000:10.0.1.5:5432 -L 9001:10.0.1.6:6379 user@bastion   # 多个转发
```

## 远程转发 `-R`

`ssh -R [远端绑定地址:]远端端口:目标主机:目标端口 用户@SSH服务器`：在**SSH
服务器上**监听端口，流量经隧道回到**本机**（或本机可达的目标）。

``` bash
# 把本机的 Web 服务（localhost:3000）暴露到公网服务器 vps 的 8080 端口
ssh -N -R 8080:localhost:3000 user@vps.example.com
# 外部访问 http://vps.example.com:8080 即到达本机 3000
# 让所有人（而不仅是服务器本机）访问需要服务端配置 GatewayPorts yes（/etc/ssh/sshd_config）或使用 -R 0.0.0.0:8080:...
ssh -N -R 2222:localhost:22 user@vps                            # 反向 SSH：从 vps 上 ssh -p 2222 localhost 就能登录到 NAT 后面的这台机器
```

**反向 SSH 隧道**是穿透 NAT 管理远程设备（家里、现场设备）的经典方法，见
[内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)。

## 动态转发 `-D`（SOCKS 代理）

``` bash
ssh -N -D 1080 user@bastion                                     # 本机 1080 端口成为 SOCKS5 代理
curl --socks5-hostname 127.0.0.1:1080 https://internal.example.com      # socks5h：由跳板机解析域名
# 浏览器：代理设置 SOCKS5 127.0.0.1:1080，并勾选"通过代理解析 DNS"
export ALL_PROXY=socks5h://127.0.0.1:1080
```

所有走这个代理的应用，都像是从跳板机发出的请求；客户端与跳板机之间的流量被加密。代理协议细节见 [代理
Proxy](https://junxnone.github.io/linux/#/0080_Tools_Networks_Proxy)。

## 跳板机（ProxyJump）

``` bash
ssh -J user@bastion user@10.0.1.5                    # 经跳板机连内网主机（-J = ProxyJump）
ssh -J b1,b2 user@target                              # 多级跳板
scp -o ProxyJump=bastion file user@10.0.1.5:/tmp/
```

``` text
# ~/.ssh/config：长期使用
Host bastion
    HostName bastion.example.com
    User alice
    IdentityFile ~/.ssh/id_ed25519
Host intranet-*
    ProxyJump bastion
    User alice
Host db
    HostName 10.0.1.5
    ProxyJump bastion
    LocalForward 5433 localhost:5432
```

`ProxyJump` 不会在跳板机上落地私钥；比旧的 `ProxyCommand ssh -W %h:%p bastion`
更简洁；**避免使用 `ForwardAgent`**（被攻陷的跳板机可借用你的 agent），改用
ProxyJump。

## 保持隧道稳定

``` bash
ssh -N -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes -L 8080:localhost:80 user@server
autossh -M 0 -f -N -o "ServerAliveInterval 30" -o "ServerAliveCountMax 3" -R 2222:localhost:22 user@vps     # 断线自动重连
```

  - `ServerAliveInterval`：定期心跳，防止 NAT / 防火墙空闲断开（见 [TCP
    Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)）；
  - `ExitOnForwardFailure=yes`：端口被占用等转发失败时让 ssh 退出，便于守护进程重启；
  - 长期运行用 **systemd 服务**：

<!-- end list -->

``` ini
# /etc/systemd/system/ssh-tunnel.service
[Unit]
Description=SSH reverse tunnel
After=network-online.target
Wants=network-online.target
[Service]
User=tunnel
ExecStart=/usr/bin/ssh -N -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes -R 2222:localhost:22 tunnel@vps.example.com
Restart=always
RestartSec=10
[Install]
WantedBy=multi-user.target
```

## 其他转发功能

``` bash
ssh -X user@server                       # X11 转发（图形程序）
ssh -W target:22 bastion                 # stdio 转发（ProxyCommand 的基础）
ssh -w 0:0 user@server                   # TUN 设备隧道（VPN 式，需要服务端 PermitTunnel yes）
ssh -O check/stop/exit bastion           # 控制连接复用（ControlMaster）
# 多路复用：同一目标的多次 ssh 共享一条 TCP 连接，更快
# ~/.ssh/config:  ControlMaster auto  ControlPath ~/.ssh/cm-%r@%h:%p  ControlPersist 10m
```

## 安全注意

  - 服务端
    `AllowTcpForwarding`（`yes/no/local/remote`）、`GatewayPorts`、`PermitOpen`
    控制是否允许转发：**面向互联网的 SSH 服务应限制转发权限**，仅对需要的用户 / 目标开放（`Match User` +
    `PermitOpen host:port`）；
  - 隧道可能被用来**绕过防火墙与审计**：企业应监控 `sshd` 日志（`direct-tcpip`）、限制出站 22
    端口、使用堡垒机审计；
  - `-L 0.0.0.0:...`、`-R 0.0.0.0:...` 会把内部服务暴露给整个网段 / 公网，务必配合防火墙；
  - 私钥使用 passphrase / 硬件密钥，限制 `authorized_keys`
    选项：`command="..."`、`no-pty`、`permitopen="host:port"`、`restrict`；
  - 遵守所在单位的网络安全政策，**不要用隧道绕过管控**。

<!-- end list -->

``` text
# authorized_keys 限制只能做特定转发
restrict,port-forwarding,permitopen="10.0.1.5:5432" ssh-ed25519 AAAA... tunnel-key
```

## 排错

``` bash
ssh -vvv -N -L 8080:localhost:80 user@server       # 看协商与转发建立的详细过程
ss -ltnp | grep -E ":(8080|5433)"                  # 本地端口是否在监听
# 常见错误
#   "bind: Address already in use"                  → 本地端口被占用
#   "channel N: open failed: connect failed: Connection refused"   → 跳板机到目标不通 / 目标没监听
#   "administratively prohibited"                   → 服务端禁止转发（AllowTcpForwarding / PermitOpen）
#   远程转发外部访问不了                              → 服务端 GatewayPorts、防火墙、绑定在 127.0.0.1
#   连接一段时间后失效                                → 加 ServerAlive 心跳
```

## 对比

| 方案                              | 特点                                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------- |
| **SSH 隧道**                      | 零安装、单端口 / SOCKS、适合临时与个人，性能受 TCP-over-TCP 影响                                                       |
| VPN（WireGuard / IPsec）          | 整个网段、操作系统层面，适合长期，见 [VPN 基础](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)  |
| 反向代理（Nginx）                     | HTTP 层，适合公开服务，见 [反向代理 Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy) |
| frp / ngrok / Cloudflare Tunnel | 专为内网穿透设计，带管理与域名，见 [内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)    |

表中两列：方案、特点。**TCP-over-TCP** 问题：隧道里的 TCP 与外层 TCP 各自重传，丢包时可能相互放大延迟（"TCP
meltdown"），所以长期、高丢包场景更适合 UDP 隧道（WireGuard）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「9
代理与隧道」章节。

## 相关文章

  - [SSH](https://junxnone.github.io/linux/#/0011_Tools_Remote_ssh)
  - [内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)
  - [nc 与
    socat](https://junxnone.github.io/xwiki/#/0657_Network_Nc_Socat)

## Reference

  - [ssh(1) - OpenSSH manual](https://man.openbsd.org/ssh)
  - [sshd\_config(5)](https://man.openbsd.org/sshd_config)
  - [OpenSSH Cookbook - Proxies and Jump
    Hosts](https://en.wikibooks.org/wiki/OpenSSH/Cookbook/Proxies_and_Jump_Hosts)
  - [autossh](https://www.harding.motd.ca/autossh/)
