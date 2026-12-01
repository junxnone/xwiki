---
Title | Network IPv6 Header
-- | --
Created @ | `2026-12-01T13:02:19Z`
Updated @| `2026-12-01T13:02:19Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/587)

---
# IPv6 报头与扩展头

IPv6 用 128 位地址解决 IPv4 地址耗尽问题，同时**简化了报头**，把可选功能移到"扩展头"，让路由器转发更快。

## 报头结构

IPv6 基本报头固定 **40 字节**：

```text
+-------+---------------+-----------------------------+
|版本(4)| 流量类别 (8)  |        流标签 (20)          |
+-------+---------------+---------+---------+---------+
|     负载长度 (16)     | 下一个头 (8) | 跳数限制 (8) |
+-----------------------+----------------------------+
|                 源地址 (128)                       |
+----------------------------------------------------+
|                 目的地址 (128)                     |
+----------------------------------------------------+
```

图中：与 [IPv4 报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header) 相比，没有了头部长度、标识/标志/片偏移（分片移到扩展头）和头部校验和字段。

字段 | 长度 | 作用
-- | -- | --
版本 | 4 位 | 固定为 6
流量类别 | 8 位 | 等同 IPv4 的 DSCP + ECN
流标签 | 20 位 | 标识同一"流"，路由器可据此做负载均衡与 QoS，不必解析传输层
负载长度 | 16 位 | 基本头之后的字节数（含扩展头）
下一个头 | 8 位 | 指出紧跟其后的是扩展头还是上层协议（6 = TCP，17 = UDP，58 = ICMPv6）
跳数限制 | 8 位 | 等同 IPv4 的 TTL
源 / 目的地址 | 各 128 位 | 地址

表中三列：字段、长度、作用。

## 与 IPv4 的主要差异

- **去掉校验和**：链路层和传输层都有校验，路由器无需每跳重算，转发更快；
- **路由器不分片**：只有源主机可以分片，中间路由器遇到过大的包直接丢弃并回 ICMPv6"Packet Too Big"，所以 PMTUD 对 IPv6 是必须的；
- **没有广播**：由组播和任播取代；
- **ARP 被 NDP 取代**：用 ICMPv6 做邻居发现；
- **地址自动配置**：SLAAC，主机根据路由器通告的前缀自行生成地址；
- **最小 MTU 1280**：任何 IPv6 链路必须至少支持 1280 字节。

## 扩展头

可选功能以扩展头链的形式插在基本头与上层数据之间，每个头里的"下一个头"字段指向下一个：

```mermaid
flowchart LR
    A["IPv6 基本头<br/>下一个头=0"] --> B["逐跳选项头<br/>下一个头=43"] --> C["路由头<br/>下一个头=44"] --> D["分片头<br/>下一个头=6"] --> E["TCP 报文"]
```

图中：基本头先指出后面是逐跳选项头，再依次是路由头、分片头，最后才是 TCP。每个扩展头都包含自己的"下一个头"字段，形成一条链；处理顺序建议按固定次序出现。

扩展头 | 值 | 作用
-- | -- | --
逐跳选项 | 0 | 路径上**每个**路由器都要处理，如路由器告警
路由头 | 43 | 指定经过的中间节点（Type 0 因安全问题已被弃用）
分片头 | 44 | 源主机分片时携带：标识、偏移、MF 标志
目的选项 | 60 | 只有目的节点处理
认证头 AH | 51 | IPsec 完整性认证
封装安全载荷 ESP | 50 | IPsec 加密

表中三列：扩展头、值、作用。

## 地址类型与表示

- **全球单播**：2000::/3；**链路本地**：fe80::/10（每个接口自动有一个，邻居发现、路由协议用）；**唯一本地地址 ULA**：fc00::/7（相当于私有地址）；**组播**：ff00::/8；回环 ::1，未指定 ::；
- 书写：8 组 16 位十六进制，可省略前导 0，连续全 0 组可用 `::` 压缩一次，例如 `2001:0db8:0000:0000:0000:0000:0000:0001` 写作 `2001:db8::1`；
- 前缀长度表示法与 IPv4 的 CIDR 相同，常见 /64 用于一个子网。

地址空间有多大：

$$
N = 2^{128} \approx 3.4\times 10^{38}
$$

其中：$N$ 是 IPv6 的地址总数。一个 /64 子网就有 $2^{64}$ 个地址，所以 IPv6 里不再需要为节省地址而精细划分子网。

## 在 Linux 上查看

```bash
ip -6 addr                              # 各接口的 IPv6 地址（scope global / link）
ip -6 route                             # IPv6 路由表
ping -6 ::1
ping -6 fe80::1%eth0                    # 链路本地地址必须带接口名
ip -6 neigh                             # 邻居表（IPv6 的 ARP）
sysctl net.ipv6.conf.all.disable_ipv6   # 是否禁用 IPv6
sudo tcpdump -ni eth0 ip6               # 抓 IPv6 包
curl -6 -I https://ipv6.google.com
```

## 常见问题

1. **IPv6 优先导致访问变慢**：双栈主机解析出 AAAA 记录后优先走 IPv6，若 IPv6 路径不通会先超时再回退（Happy Eyeballs 缓解此问题）；排查 `curl -4` 与 `curl -6` 对比；
2. **ICMPv6 不能全部过滤**：Packet Too Big、邻居发现、路由通告都依赖 ICMPv6，防火墙一刀切拦截会导致连接异常；
3. **隐私扩展**：SLAAC 默认可能用基于 MAC 的地址（暴露设备标识），Linux 可用临时地址：`sysctl net.ipv6.conf.all.use_tempaddr=2`；
4. **过渡技术**：双栈、隧道（6in4、6to4）、NAT64 + DNS64 等。

## 所属系列

本文属于 xwiki [网络 RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3 网络层」章节。

## 相关文章

- 上一篇：[IPv4 报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)
- 下一篇：[分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)
- [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

- [RFC 8200 - Internet Protocol, Version 6 (IPv6) Specification](https://www.rfc-editor.org/rfc/rfc8200)
- [RFC 4291 - IP Version 6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)
- [RFC 4861 - Neighbor Discovery for IP version 6](https://www.rfc-editor.org/rfc/rfc4861)

