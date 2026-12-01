-----

| Title     | Network Intranet Penetration                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:47:01Z`                               |
| Updated @ | `2026-12-01T14:47:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/677) |

-----

# 内网穿透

大多数家庭和办公网络的主机位于 **NAT 之后**（甚至是运营商级 CGNAT），没有公网
IP，外部无法主动连入。**内网穿透**（也叫反向隧道 /
内网映射）让这些主机上的服务（SSH、Web、NAS、远程桌面、开发服务）可以被外部访问。NAT 的基本原理见
[私有地址与公网地址](https://junxnone.github.io/xwiki/#/0606_Network_Private_Public_Address)，P2P
打洞见 [NAT 穿透 STUN TURN
ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)。

> 请在合规范围内使用：不要用来绕过公司安全策略或暴露不应公开的服务；暴露到公网的服务必须加认证并保持更新。

## 核心思路：由内向外建立连接

NAT 允许**内部主动发起**的连接，所以让内网机器**主动连接到一台有公网 IP
的服务器**，并保持这条连接；外部访问公网服务器时，流量沿这条已建立的连接**反向**回到内网。

``` mermaid
sequenceDiagram
    participant I as 内网服务 127.0.0.1:3000
    participant C as 穿透客户端（内网）
    participant S as 穿透服务端（公网 VPS）
    participant U as 外部用户
    C->>S: 主动连接并注册（保持长连接 / 隧道）
    U->>S: 访问 vps:8080（或 app.example.com）
    S->>C: 通过隧道转发请求
    C->>I: 访问本地服务
    I-->>C: 响应
    C-->>S: 经隧道返回
    S-->>U: 返回响应
```

图中：内网客户端先向公网服务端建立并维持隧道；外部用户访问公网服务端的端口 /
域名，服务端把请求通过隧道转给客户端，客户端再访问本地服务并把响应原路返回。

## 常见方案

| 方案                                          | 原理                                                                                                 | 特点                                                                                         |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **SSH 反向隧道**                                | `ssh -R` 把 VPS 端口映射回本机，见 [SSH 隧道与端口转发](https://junxnone.github.io/xwiki/#/0675_Network_SSH_Tunnel) | 零安装，适合个人、临时                                                                                |
| **frp**                                     | 自建服务端 `frps` + 客户端 `frpc`，支持 TCP / UDP / HTTP(S) / STCP，带域名与认证                                     | 开源、功能全，最常用的自建方案                                                                            |
| **Cloudflare Tunnel（cloudflared）**          | 客户端**出站**连接到 Cloudflare 边缘，Cloudflare 负责域名、TLS、访问策略（Access）                                        | 无需公网 VPS，免费，HTTP/TCP 友好                                                                    |
| **ngrok**                                   | 商业 SaaS，一条命令暴露本地端口并给出公网 URL                                                                        | 开发测试 / Webhook 调试                                                                          |
| **Tailscale / ZeroTier / Netbird / Nebula** | 基于 WireGuard 的 Mesh VPN，设备之间自动打洞，失败时走中继                                                            | 设备互访而非对公网开放，安全性好                                                                           |
| **WireGuard 到 VPS**                         | 内网机器与 VPS 建 WireGuard，VPS 上 DNAT 到内网地址                                                             | 全端口、UDP 友好，见 [VPN 基础](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard) |
| **IPv6 直连 / DDNS**                          | 若运营商提供公网 IPv6，开放防火墙并用 DDNS 解析                                                                      | 无需中转、延迟最低                                                                                  |
| **端口映射 UPnP / 路由器 DMZ**                     | 路由器上做端口转发（要有公网 IPv4）                                                                               | 简单，但**要有公网 IP**；CGNAT 下不可用                                                                 |
| **花生壳 / 国内商业穿透**                            | 商业服务                                                                                               | 方便，注意备案与安全                                                                                 |

表中三列：方案、原理、特点。

## frp 示例

``` ini
# 公网服务器 frps.toml
bindPort = 7000
auth.method = "token"
auth.token = "change-me-long-random"
vhostHTTPPort = 80
vhostHTTPSPort = 443
```

``` ini
# 内网机器 frpc.toml
serverAddr = "vps.example.com"
serverPort = 7000
auth.method = "token"
auth.token = "change-me-long-random"

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000                     # 外部通过 vps:6000 访问内网 SSH

[[proxies]]
name = "web"
type = "http"
localPort = 3000
customDomains = ["app.example.com"]    # 域名解析到 vps，frps 按 Host 分发
```

``` bash
./frps -c frps.toml                    # 服务端
./frpc -c frpc.toml                    # 客户端
ssh -p 6000 user@vps.example.com       # 验证
```

## Cloudflare Tunnel 示例

``` bash
cloudflared tunnel login
cloudflared tunnel create home
cloudflared tunnel route dns home app.example.com
cat > ~/.cloudflared/config.yml <<'EOF'
tunnel: home
credentials-file: /home/user/.cloudflared/<id>.json
ingress:
  - hostname: app.example.com
    service: http://localhost:3000
  - hostname: ssh.example.com
    service: ssh://localhost:22
  - service: http_status:404
EOF
cloudflared tunnel run home
```

特点：**源站不开放任何入站端口**（只有出站连接），配合 Cloudflare Access 做身份认证，符合 [Zero
Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust) 思路。

## 方案选择

| 需求                         | 推荐                                                  |
| -------------------------- | --------------------------------------------------- |
| 临时给人看一个本地 Web / 调试 Webhook | ngrok、cloudflared quick tunnel                      |
| 长期自用访问家里的 NAS / SSH        | **Tailscale** 等 Mesh VPN（不暴露公网），或 Cloudflare Tunnel |
| 对公网提供 Web 服务但没有公网 IP       | Cloudflare Tunnel / frp + 域名 + HTTPS                |
| 需要 UDP、游戏、远程桌面             | WireGuard / frp（UDP）/ Tailscale                     |
| 有公网 IPv6                   | 直接 IPv6 + DDNS + 防火墙                                |
| 生产级对外服务                    | 不要靠穿透，使用正规的云主机 / 专线 + 负载均衡                          |

表中两列：需求、推荐。

## 安全建议

内网穿透等于**主动打开一个入口**，要认真对待：

1.  **认证**：frp 使用强 token / TLS；Web 服务加登录或 Zero Trust 网关（Cloudflare
    Access、Authelia、oauth2-proxy）；SSH 禁用密码、用密钥 + fail2ban；
2.  **加密**：隧道本身启用 TLS（frp `transport.tls.enable = true`）；对外使用 HTTPS；
3.  **最小暴露**：只映射需要的端口，不要把数据库、Redis、Docker API、RDP 直接映射到公网（会被扫描和爆破，见
    [常见网络攻击](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)）；
4.  **限制来源**：公网服务器防火墙只放行必要端口，必要时限制源 IP；
5.  **更新与监控**：及时升级 frp / cloudflared 与被暴露的应用；记录访问日志，设置告警；
6.  **隔离**：穿透进来的服务放在独立网段 / 容器，被攻破时限制影响范围；
7.  **合规**：公网提供服务可能涉及备案、个人信息保护，企业内网穿透需遵守安全政策。

## 常见问题

1.  **连不上 VPS**：安全组 / 防火墙没放行 7000、映射端口；
2.  **断线**：NAT 超时、网络波动，启用心跳（frp `transport.heartbeatInterval`）、systemd
    `Restart=always`；
3.  **速度慢**：流量经 VPS 中转，带宽受 VPS 限制；选近的节点，或用 Tailscale 直连；
4.  **HTTP 服务看到的客户端 IP 都是 127.0.0.1**：配置 `X-Forwarded-For`、PROXY
    protocol；
5.  **Cookie / 重定向错误**：`Host` 与 `X-Forwarded-Proto` 未正确传递，见 [反向代理
    Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)；
6.  **CGNAT 下没有公网 IP**：只能用主动出站的方案（frp、Tunnel、Mesh VPN），端口映射无效；
7.  **DNS**：用域名 + DDNS（动态域名）解决 IP 变化。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「9
代理与隧道」章节。

## 相关文章

  - [SSH
    隧道与端口转发](https://junxnone.github.io/xwiki/#/0675_Network_SSH_Tunnel)
  - [VPN
    选型](https://junxnone.github.io/xwiki/#/0678_Network_VPN_Selection)
  - [NAT 穿透 STUN TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)

## Reference

  - [frp - GitHub](https://github.com/fatedier/frp)
  - [Cloudflare Tunnel
    Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
  - [Tailscale - How NAT traversal
    works](https://tailscale.com/blog/how-nat-traversal-works)
  - [ngrok Documentation](https://ngrok.com/docs)
