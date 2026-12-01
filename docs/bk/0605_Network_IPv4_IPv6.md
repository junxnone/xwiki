-----

| Title     | Network IPv4 IPv6                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:04:45Z`                               |
| Updated @ | `2026-12-01T14:04:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/605) |

-----

# IPv4 与 IPv6

IPv4 诞生于 1981 年，地址只有 32 位（约 43 亿个），早已耗尽；IPv6 用 128
位地址解决这一问题，同时改进了报头、自动配置和安全性。两者会长期共存。报头细节分别见
[IPv4 报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header) 与
[IPv6 报头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)。

## 核心差异

| 维度     | IPv4                | IPv6                  |
| ------ | ------------------- | --------------------- |
| 地址长度   | 32 位                | 128 位                 |
| 表示     | 点分十进制 `192.168.1.1` | 冒号十六进制 `2001:db8::1`  |
| 地址总数   | 约 $4.3\\times10^9$  | 约 $3.4\\times10^{38}$ |
| 报头     | 20–60 字节，含校验和       | 固定 40 字节，无校验和         |
| 分片     | 路由器和主机都可分片          | 仅源主机分片，路由器不分片         |
| 广播     | 有                   | 无（用组播、任播）             |
| 地址解析   | ARP                 | NDP（ICMPv6）           |
| 配置     | 手工、DHCP             | SLAAC、DHCPv6、手工       |
| NAT    | 普遍使用                | 通常不需要                 |
| IPsec  | 可选                  | 协议设计时纳入（实际仍可选）        |
| 最小 MTU | 576（实际 1500）        | 1280                  |

表中三列：维度、IPv4、IPv6。

## IPv6 地址

  - **书写**：8 组 16 位十六进制，省略前导 0，一次 `::` 压缩连续全 0
    组：`2001:0db8:0000:0000:0000:0000:0000:0001` → `2001:db8::1`；
  - **前缀**：`/64` 是一个标准子网（SLAAC 要求）；ISP 常给用户 `/56` 或 `/48`；
  - **接口标识**：后 64 位，可由 MAC（EUI-64）、随机数或手工设置。

地址类型：

| 类型       | 前缀        | 说明                |
| -------- | --------- | ----------------- |
| 全球单播 GUA | 2000::/3  | 互联网可路由            |
| 唯一本地 ULA | fc00::/7  | 类似 IPv4 私有地址，不上公网 |
| 链路本地     | fe80::/10 | 每个接口自动有，仅同链路有效    |
| 组播       | ff00::/8  | 取代广播              |
| 回环       | ::1       | 相当于 127.0.0.1     |
| 未指定      | ::        | 相当于 0.0.0.0       |

表中三列：类型、前缀、说明。IPv6 还有**任播**：同一地址配置在多个节点，包被送到"最近"的一个，DNS 根服务器就用它。

## 自动配置：SLAAC

``` mermaid
sequenceDiagram
    participant H as 主机
    participant R as 路由器
    H->>R: 路由器请求 RS（ICMPv6，组播 ff02::2）
    R-->>H: 路由器通告 RA：前缀 2001:db8:1::/64，网关，DNS 等
    Note over H: 用前缀 + 自己的接口标识 生成全球地址
    H->>H: 重复地址检测 DAD
```

图中：主机发 RS，路由器回 RA 通告前缀；主机用前缀加上接口标识自行生成地址，并通过 DAD 确认没有冲突，**无需 DHCP
服务器**。需要分配额外信息（如 DNS 搜索域）时可配合无状态 DHCPv6。

## 共存与过渡

  - **双栈**（Dual Stack）：主机同时有 IPv4 和 IPv6 地址，优先用 IPv6，失败回退 IPv4（Happy
    Eyeballs，RFC 8305）；最主流的方案；
  - **隧道**：6in4、6to4、Teredo、ISATAP，把 IPv6 包封装在 IPv4 里穿越旧网络；
  - **转换**：**NAT64 + DNS64** 让纯 IPv6 客户端访问 IPv4 服务器；464XLAT 用于移动网络。

## 在 Linux 上查看与测试

``` bash
ip -4 addr; ip -6 addr
ip -6 route
ping -4 example.com; ping -6 example.com
curl -4 -I https://example.com; curl -6 -I https://example.com
dig AAAA example.com +short            # IPv6 地址记录
sysctl net.ipv6.conf.all.disable_ipv6  # 是否禁用
sudo tcpdump -ni eth0 icmp6            # 观察 RS/RA/NS/NA
```

测试自己的 IPv6 连通性：访问 `https://test-ipv6.com` 或 `curl -6
https://ifconfig.co`。

## 常见问题

1.  **IPv6 导致访问变慢**：IPv6 路径不通时要等超时才回退；排查 `curl -4/-6` 对比，必要时修复 IPv6
    路径而不是简单禁用；
2.  **防火墙**：IPv6 要单独配置（`ip6tables` 或 nftables 的 `inet` 表）；不要拦截全部 ICMPv6；
3.  **每个主机有公网地址**：安全依赖有状态防火墙，而不是 NAT"隐藏"；
4.  **隐私**：使用临时地址（`use_tempaddr=2`），避免从 MAC 导出的地址追踪设备；
5.  **日志与访问控制**：IPv6 地址多、变化快，以前缀（/64）为单位管理。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「1
基础与分层」章节。

## 相关文章

  - [IPv6
    报头与扩展头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)
  - [NDP 与邻居发现](https://junxnone.github.io/xwiki/#/0615_Network_NDP)
  - [私有地址与公网地址](https://junxnone.github.io/xwiki/#/0606_Network_Private_Public_Address)

## Reference

  - [RFC 8200 - IPv6
    Specification](https://www.rfc-editor.org/rfc/rfc8200)
  - [RFC 4862 - IPv6 SLAAC](https://www.rfc-editor.org/rfc/rfc4862)
  - [RFC 8305 - Happy Eyeballs
    Version 2](https://www.rfc-editor.org/rfc/rfc8305)
  - [RFC 6146 - NAT64](https://www.rfc-editor.org/rfc/rfc6146)
