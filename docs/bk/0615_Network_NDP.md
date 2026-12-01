-----

| Title     | Network NDP                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:06Z`                               |
| Updated @ | `2026-12-01T14:11:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/615) |

-----

# NDP 与邻居发现

**NDP**（Neighbor Discovery Protocol，RFC 4861）是 IPv6 的邻居发现协议，基于
**ICMPv6** 实现，取代 IPv4 里的 ARP、ICMP
路由器发现和重定向，并增加了地址自动配置功能。它用**组播**代替广播，减少对无关主机的打扰。

## 五种 ICMPv6 报文

| 类型  | 名称       | 作用                        | 目的地址           |
| --- | -------- | ------------------------- | -------------- |
| 133 | 路由器请求 RS | 主机启动时询问"有路由器吗？"           | ff02::2（所有路由器） |
| 134 | 路由器通告 RA | 路由器周期或应答发送：前缀、网关、MTU、DNS  | ff02::1（所有节点）  |
| 135 | 邻居请求 NS  | 解析邻居 MAC / 检测可达性 / 重复地址检测 | 被请求节点组播地址      |
| 136 | 邻居通告 NA  | 回应 NS 或主动通告               | 单播或 ff02::1    |
| 137 | 重定向      | 通知主机有更好的下一跳               | 源主机            |

表中四列：类型、名称、作用、目的地址。

## 地址解析：NS / NA

IPv6 不再用广播，而是把目标地址的**低 24
位**映射到一个**被请求节点组播地址（Solicited-Node）**：`ff02::1:ffXX:XXXX`。只有低
24 位匹配的少数主机才会收到并处理，大大减轻了广播负担。

``` mermaid
sequenceDiagram
    participant A as 主机 A
    participant G as 组播 ff02::1:ff00:20
    participant B as 主机 B 2001:db8::20
    A->>G: NS：谁是 2001:db8::20？（带 A 的 MAC）
    G->>B: （B 订阅了该组播，收到）
    B->>A: NA：我是，MAC 是 bb:bb:bb:00:00:20
```

图中：A 对目标地址低 24 位计算出组播地址并发送 NS；只有订阅该组的 B 收到并单播 NA 应答；A 记录邻居缓存。

## 地址自动配置与 DAD

### SLAAC

主机用路由器通告的 **/64 前缀 + 自己生成的 64 位接口标识**形成全球地址，无需 DHCP。RA 里的标志决定行为：

  - **A 标志**：该前缀可用于 SLAAC；
  - **M 标志**：地址通过有状态 DHCPv6 获取；
  - **O 标志**：其他配置（如 DNS）通过 DHCPv6 获取。

### 重复地址检测（DAD）

使用新地址前，主机先对自己的**暂定地址**发 NS（源地址为 `::`），若收到 NA 说明地址已被占用，不使用。

``` bash
ip -6 addr                              # tentative / dadfailed 标志可见 DAD 状态
sysctl net.ipv6.conf.eth0.accept_ra     # 是否接受 RA
sysctl net.ipv6.conf.eth0.dad_transmits
```

## 邻居缓存与可达性检测（NUD）

``` bash
ip -6 neigh
```

``` text
fe80::1 dev eth0 lladdr aa:bb:cc:00:00:01 router REACHABLE
2001:db8::20 dev eth0 lladdr bb:bb:bb:00:00:20 STALE
```

状态与 IPv4 的邻居表一致（INCOMPLETE、REACHABLE、STALE、DELAY、PROBE、FAILED）。IPv6 的
**NUD**（邻居不可达检测）会在缓存项变旧后用单播 NS 探测确认，失败后才删除。

## 路由器通告 RA 的内容

RA 是 IPv6 网络"自动化"的核心，包含：

  - 路由器的**生存时间**（作为默认网关的有效时间，0 表示不再是默认路由器）；
  - **前缀信息**（前缀、长度、有效 / 首选生存期、A/L 标志）；
  - 链路 **MTU**；
  - **RDNSS / DNSSL** 选项（DNS 服务器和搜索域）；
  - 更具体的路由选项（路由偏好）。

用 `radvd` 在 Linux 上做 IPv6 路由器：

``` bash
sudo sysctl -w net.ipv6.conf.all.forwarding=1
cat <<'EOF' | sudo tee /etc/radvd.conf
interface eth1 {
    AdvSendAdvert on;
    prefix 2001:db8:1::/64 { AdvOnLink on; AdvAutonomous on; };
    RDNSS 2001:4860:4860::8888 { };
};
EOF
sudo systemctl restart radvd
```

在终端上观察：

``` bash
sudo tcpdump -ni eth0 icmp6 and 'ip6[40] >= 133 and ip6[40] <= 137'
rdisc6 eth0                      # 主动发 RS，打印收到的 RA（apt install ndisc6）
ndisc6 2001:db8::20 eth0         # 主动发 NS
```

## 安全问题与防护

NDP 同样**没有认证**，面临：

  - **邻居欺骗**（类似 ARP 欺骗）：伪造 NA；
  - **伪造 RA**：攻击者冒充路由器，让所有主机把它当默认网关，甚至一个误配的设备（如开了 IPv6
    的笔记本共享网络）也会造成全网异常；
  - **NDP 耗尽攻击**：向 /64 子网随机地址发包，使路由器的邻居缓存被 INCOMPLETE 条目塞满。

防护：交换机 **RA Guard**、**DHCPv6 Guard**、**ND
Inspection**；限制邻居表大小；SEND（安全邻居发现，较少用）。

## 与 ARP 的对比

| 维度      | ARP（IPv4）               | NDP（IPv6）      |
| ------- | ----------------------- | -------------- |
| 承载      | 直接以太网（EtherType 0x0806） | ICMPv6（IP 层之上） |
| 请求方式    | 广播                      | 被请求节点组播        |
| 自动配置    | 无（靠 DHCP）               | 内置 SLAAC       |
| 重复地址检测  | 免费 ARP（可选）              | 强制 DAD         |
| 路由器发现   | 需要 DHCP 或手工             | RS / RA        |
| 邻居不可达检测 | 缓存老化                    | 内置 NUD         |

表中三列：维度、ARP、NDP。

## 常见问题

1.  **IPv6 地址一直是 tentative**：DAD 失败或二层不通；
2.  **没有默认网关**：未收到 RA（`accept_ra` 关闭，或交换机过滤了 ICMPv6 组播，或路由器未通告）；
3.  **防火墙全部拦截 ICMPv6** 会让 NDP 失效，必须放行类型 133–137；
4.  **多个路由器通告不同前缀**：主机会有多个地址，应用的源地址选择规则（RFC 6724）可能让人意外。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [ARP 协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP)
  - [IPv6
    报头与扩展头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)
  - [IPv4 与
    IPv6](https://junxnone.github.io/xwiki/#/0605_Network_IPv4_IPv6)

## Reference

  - [RFC 4861 - Neighbor Discovery for IP version 6
    (IPv6)](https://www.rfc-editor.org/rfc/rfc4861)
  - [RFC 4862 - IPv6 Stateless Address
    Autoconfiguration](https://www.rfc-editor.org/rfc/rfc4862)
  - [RFC 6106 - IPv6 RA Options for DNS
    Configuration](https://www.rfc-editor.org/rfc/rfc6106)
  - [RFC 6105 - IPv6 Router Advertisement
    Guard](https://www.rfc-editor.org/rfc/rfc6105)
