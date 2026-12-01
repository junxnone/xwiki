-----

| Title     | Network Private Public Address                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:48Z`                               |
| Updated @ | `2026-12-01T14:04:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/606) |

-----

# 私有地址与公网地址

IPv4 地址不够用，于是划出一部分作为**私有地址**，可以在任何内部网络里重复使用，不会在互联网上被路由；要访问互联网时，再通过 NAT
转换成**公网地址**。

## 保留的地址段（IPv4）

| 地址段                                         | 用途            | 说明                                                                           |
| ------------------------------------------- | ------------- | ---------------------------------------------------------------------------- |
| 10.0.0.0/8                                  | 私有            | 约 1677 万个地址，大型企业、云 VPC                                                       |
| 172.16.0.0/12                               | 私有            | 172.16.0.0–172.31.255.255，约 104 万个                                           |
| 192.168.0.0/16                              | 私有            | 约 6.5 万个，家庭和小型办公                                                             |
| 100.64.0.0/10                               | 共享地址空间（CGNAT） | 运营商级 NAT 使用                                                                  |
| 127.0.0.0/8                                 | 回环            | 本机内部通信                                                                       |
| 169.254.0.0/16                              | 链路本地          | 无 DHCP 时自动分配（APIPA）                                                          |
| 0.0.0.0/8                                   | "本网络"         | DHCP 请求的源地址 0.0.0.0                                                          |
| 224.0.0.0/4                                 | 组播            | 见 [组播与 IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP) |
| 192.0.2.0/24、198.51.100.0/24、203.0.113.0/24 | 文档示例          | 示例代码、教程用                                                                     |
| 240.0.0.0/4                                 | 保留            | 未来使用                                                                         |
| 255.255.255.255                             | 受限广播          |                                                                              |

表中三列：地址段、用途、说明。前三项出自 RFC 1918，是**真正意义上的私有地址**。

## 公网地址

  - 由 IANA → 地区注册机构（APNIC、ARIN、RIPE 等）→ 运营商 / 企业逐级分配，全球唯一；
  - 可在互联网上直接路由；
  - IPv4 公网地址已基本耗尽，价格不断上涨，因此多数用户只能拥有一个或共享公网地址。

## 内网如何访问互联网：NAT

``` mermaid
flowchart LR
    A["内网主机<br/>192.168.1.10"] --> R["路由器 NAT<br/>内网 192.168.1.1<br/>公网 203.0.113.5"]
    B["内网主机<br/>192.168.1.11"] --> R
    R --> I((互联网))
```

图中：内网主机用私有地址发包，路由器在出口把源地址（和端口）改成自己的公网地址，并记录映射（conntrack）；回包到达后再按映射还原目的地址。多台内网主机共享一个公网地址，靠**端口**区分，称为
PAT / MASQUERADE。详见
[NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)。

## 判断自己的公网地址

``` bash
ip -4 addr show eth0                       # 本机地址，若是 10.x / 172.16-31.x / 192.168.x 则是私有
curl -s https://ifconfig.me; echo           # 出口的公网地址
curl -s https://api.ipify.org; echo
dig +short myip.opendns.com @resolver1.opendns.com
```

本机地址与出口公网地址不同，说明你在 NAT 之后。若路由器的 WAN 口地址是 100.64.x.x 或私有地址，则运营商做了
**CGNAT**：你没有独立公网地址，无法被外部直接访问，需要 [NAT
穿透](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)
或内网穿透。

## 私有地址的规划原则

1.  **避免冲突**：公司网络、家庭网络、VPN、云 VPC 之间若地址段重叠，互联时路由会混乱。家用路由默认的
    192.168.0.0/24 与 192.168.1.0/24 最容易冲突，办公网建议选不常见段（如 10.x.y.0/24
    的随机值）；
2.  **预留空间**：用 /16 或 /20 作整体规划，再划分子网，按业务、环境（开发 / 测试 / 生产）、地点分段；
3.  **便于聚合**：同一地点连续分配，便于路由汇总与防火墙规则；
4.  **云上**：VPC 创建后无法随意改 CIDR，提前规划，与容器网段（Docker 默认 172.17.0.0/16、K8s Pod
    / Service 网段）错开；
5.  **文档与 IPAM**：用 IPAM 工具（NetBox、phpIPAM）记录。

## 私有地址不等于安全

私有地址只是**不被路由**，不是访问控制：内网任一主机被攻破后可以横向访问其他内网主机；外部也可能通过端口映射、VPN、云上的错误路由访问它。仍需要防火墙与最小权限，见
[防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)。

## IPv6 对应概念

私有地址在 IPv6 里对应 **ULA（fc00::/7）**；通常每个主机有全球地址，不再需要 NAT，靠防火墙控制访问，见 [IPv4 与
IPv6](https://junxnone.github.io/xwiki/#/0605_Network_IPv4_IPv6)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [子网掩码与
    CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)
  - [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)

## Reference

  - [RFC 1918 - Address Allocation for Private
    Internets](https://www.rfc-editor.org/rfc/rfc1918)
  - [RFC 6598 - IANA-Reserved IPv4 Prefix for Shared Address
    Space](https://www.rfc-editor.org/rfc/rfc6598)
  - [RFC 6890 - Special-Purpose IP Address
    Registries](https://www.rfc-editor.org/rfc/rfc6890)
