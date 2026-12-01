-----

| Title     | Network VPN IPsec WireGuard                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:28:22Z`                               |
| Updated @ | `2026-12-01T14:28:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/649) |

-----

# VPN 基础 IPsec WireGuard

**VPN**（Virtual Private
Network，虚拟专用网）在不可信的网络（互联网）上建立**加密的隧道**，让两个站点或远程用户像在同一个私有网络里通信。它解决三类需求：**远程接入**（员工访问公司内网）、**站点互联**（分支机构与总部）、**隐私与翻越网络限制**（个人使用，注意合规）。选型对比见
[VPN 选型](https://junxnone.github.io/xwiki/#/0678_Network_VPN_Selection)。

## VPN 的基本组成

  - **隧道（封装）**：把原始 IP 包整个作为载荷，装进新的 IP 包里（见
    [数据封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)）；
  - **加密与认证**：保证机密性、完整性、对端身份；
  - **密钥交换**：协商会话密钥（IKE、Noise 握手、TLS）；
  - **路由 / 地址分配**：流量如何进入隧道（路由表、分流），给客户端分配内网地址、DNS。

<!-- end list -->

``` mermaid
flowchart LR
    A["客户端 10.8.0.2<br/>(隧道内地址)"] -- "加密隧道（UDP / ESP 封装）" --> B["VPN 网关<br/>公网 203.0.113.5"]
    B --> C["公司内网 192.168.10.0/24"]
    A -. "公网真实地址 198.51.100.7" .-> B
```

图中：客户端有两个地址——公网真实地址用于把加密包送到网关，隧道内地址用于访问内网；网关解密后把内层包转发到内网。因此隧道会占用一部分
MTU，需要调小（见 [MTU 与 Jumbo
Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)）。

## 常见 VPN 协议

| 协议                                          | 层        | 端口 / 协议号                | 特点                                                                           |
| ------------------------------------------- | -------- | ----------------------- | ---------------------------------------------------------------------------- |
| **IPsec**（IKEv2 + ESP）                      | 网络层      | UDP 500/4500，ESP（协议 50） | 标准、站点互联与移动终端广泛使用，配置复杂                                                        |
| **WireGuard**                               | 网络层（内核）  | UDP（默认 51820）           | 极简（约 4000 行代码）、快、现代加密，配置简单                                                   |
| **OpenVPN**                                 | 传输层（TLS） | UDP 1194 / TCP 443      | 灵活、可穿防火墙（TCP 443）、性能较低                                                       |
| **SSL VPN**（AnyConnect、GlobalProtect、Pulse） | 应用层（TLS） | TCP/UDP 443             | 基于 TLS，易穿透，企业常用                                                              |
| L2TP/IPsec、PPTP                             | 二层       | —                       | **PPTP 已不安全**，L2TP 多与 IPsec 配合，逐步淘汰                                          |
| **SSH 隧道**                                  | 应用层      | TCP 22                  | 单端口转发，见 [SSH 隧道](https://junxnone.github.io/xwiki/#/0675_Network_SSH_Tunnel) |
| Tailscale / ZeroTier / Nebula               | 叠加网络     | UDP                     | 基于 WireGuard 或自有协议的 Mesh VPN，自动 NAT 穿透                                       |

表中四列：协议、层、端口 / 协议号、特点。

## IPsec

IPsec 是一组协议，在 IP 层提供加密和认证：

  - **IKE**（Internet Key Exchange，UDP 500 /
    4500）：相互认证（预共享密钥或证书）并协商**安全关联（SA）**；IKEv2
    是现行版本；
  - **ESP**（封装安全载荷）：加密并认证数据（AES-GCM）；**AH** 只认证不加密，已少用；
  - 两种模式：**传输模式**（只保护载荷，主机到主机）、**隧道模式**（保护整个原始 IP 包，网关到网关，最常用）；
  - **NAT-T**：ESP 没有端口，穿 NAT 时封装进 UDP 4500。

<!-- end list -->

``` bash
# strongSwan 示例（站点到站点，/etc/ipsec.conf 片段）
#   conn site-a-b
#       left=203.0.113.1     leftsubnet=192.168.1.0/24
#       right=198.51.100.9   rightsubnet=192.168.2.0/24
#       ike=aes256-sha256-modp2048!   esp=aes256gcm16!
#       authby=secret        auto=start
sudo ipsec statusall                          # SA 状态
sudo ip xfrm state; sudo ip xfrm policy       # 内核的 IPsec SA 与策略
sudo tcpdump -ni eth0 'udp port 500 or udp port 4500 or esp'
```

## WireGuard

WireGuard 把"VPN 对端"抽象为**公钥**：每个节点有一对 Curve25519 密钥，配置里只写**对端公钥、允许的
IP（AllowedIPs）、端点**。使用 Noise 协议握手、ChaCha20-Poly1305 加密、BLAKE2s
哈希，**默认静默**（不回应未认证的包），握手后 1 秒内即可通信。

``` bash
sudo apt install wireguard
wg genkey | tee priv.key | wg pubkey > pub.pub
```

``` ini
# 服务端 /etc/wireguard/wg0.conf
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <server_priv>
PostUp   = sysctl -w net.ipv4.ip_forward=1; iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

[Peer]                         # 客户端
PublicKey = <client_pub>
AllowedIPs = 10.8.0.2/32       # 允许该对端使用的隧道内地址（同时作为路由与过滤）

# 客户端 /etc/wireguard/wg0.conf
[Interface]
Address = 10.8.0.2/24
PrivateKey = <client_priv>
DNS = 10.8.0.1
[Peer]
PublicKey = <server_pub>
Endpoint = vpn.example.com:51820
AllowedIPs = 192.168.10.0/24, 10.8.0.0/24      # 分流：只有这些网段走隧道；改为 0.0.0.0/0 则全部流量走 VPN
PersistentKeepalive = 25                         # 在 NAT 后保持映射
```

``` bash
sudo wg-quick up wg0 && sudo wg show             # 握手时间、收发字节
ip route get 192.168.10.5                        # 确认走了 wg0
sudo systemctl enable wg-quick@wg0
ping -c3 10.8.0.1
```

`AllowedIPs` 的双重含义：**出站路由**（发往这些地址的包进入该对端的隧道）和**入站过滤**（该对端只能使用这些源地址）。

## 全隧道与分隧道

  - **全隧道**（Full tunnel）：所有流量走 VPN，集中管控审计，但带宽和延迟压力大；
  - **分隧道**（Split tunnel）：仅内网流量走
    VPN，其余直连，更快，但终端直连互联网存在风险（如同时连接两个网络成为跳板）；
  - DNS 也要处理：避免 **DNS 泄漏**，使用 VPN 推送的内部 DNS 或分域解析，见
    [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)。

## 关键运维问题

1.  **MTU**：封装头使有效 MTU 减小（WireGuard 约 1420）；不调整会出现"能连但大包卡住"，用 MSS 钳制；
2.  **穿透 NAT / 防火墙**：UDP 被封时改用 TCP 443 的 OpenVPN / SSL VPN；WireGuard 要用
    `PersistentKeepalive`；
3.  **性能**：WireGuard 在内核态，单核可达数 Gbit/s；IPsec 受益于 AES-NI 与硬件卸载；OpenVPN
    用户态，单线程吞吐较低；
4.  **身份与访问控制**：不要只靠预共享密钥；使用证书 / SSO + MFA，按用户 / 组限制可访问的网段；
5.  **日志与撤销**：能快速吊销离职员工 / 丢失设备的接入凭证；
6.  **高可用**：多网关、健康检查、DNS 轮询或任播。

## 安全注意

  - 使用强加密套件（AES-256-GCM / ChaCha20-Poly1305、DH 组 14+ / X25519），禁用
    PPTP、MD5、3DES；
  - VPN 把外部设备变成内网的一部分——终端本身的安全状态很重要（设备合规检查、EDR）；
  - 个人使用的商业 VPN 把信任转移给了 VPN 服务商，不等于匿名；
  - 遵守所在地区的法律与单位政策。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「6
网络安全与加密」章节。

## 相关文章

  - [VPN
    选型](https://junxnone.github.io/xwiki/#/0678_Network_VPN_Selection)
  - [Zero
    Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)
  - [代理的 WireGuard
    协议](https://junxnone.github.io/linux/#/0152_Tools_Networks_Proxy_Protocol_WireGuard)

## Reference

  - [WireGuard](https://www.wireguard.com/)
  - [RFC 7296 - IKEv2](https://www.rfc-editor.org/rfc/rfc7296)
  - [RFC 4303 - IP Encapsulating Security Payload
    (ESP)](https://www.rfc-editor.org/rfc/rfc4303)
  - [strongSwan Documentation](https://docs.strongswan.org/)
  - [OpenVPN Community
    Resources](https://openvpn.net/community-resources/)
