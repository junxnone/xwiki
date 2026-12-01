-----

| Title     | Network DHCP                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T13:02:52Z`                               |
| Updated @ | `2026-12-01T13:02:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/596) |

-----

# DHCP

DHCP（Dynamic Host Configuration Protocol）让主机在接入网络时**自动获得 IP
地址、子网掩码、默认网关、DNS 服务器**等配置，不必手工设置。基于 UDP：服务端端口
**67**，客户端端口 **68**。IPv6 对应 DHCPv6（546/547），也可以用 SLAAC。

## DORA：四步获取地址

``` mermaid
sequenceDiagram
    participant C as 客户端（0.0.0.0）
    participant S as DHCP 服务器
    C->>S: Discover（广播 255.255.255.255）：谁能给我地址
    S->>C: Offer：我提供 192.168.1.50，租期 24h
    C->>S: Request（广播）：我要这个地址（并告知其他服务器）
    S->>C: Ack：确认，附带网关、DNS 等选项
    Note over C: 配置接口，开始计时租期
```

图中：客户端还没有 IP，所以用源 0.0.0.0、目的广播地址发 Discover；服务器回复 Offer；客户端选定一个并以广播
Request，使其他服务器知道自己落选；服务器 Ack 后租约生效。简称
**DORA**（Discover、Offer、Request、Ack）。

## 租约与续约

地址不是永久分配，而是**租约（lease）**：

  - **T1 = 50% 租期**：客户端单播向原服务器发 Request 续约；
  - **T2 = 87.5% 租期**：续约失败则广播 Request，向任意服务器求助；
  - 租期用完仍未续上：放弃地址，重新走 DORA；
  - 客户端正常下线可发 **Release** 归还地址。

$$ T\_1 = 0.5\\times T\_{\\text{lease}}, \\qquad T\_2 = 0.875\\times
T\_{\\text{lease}} $$

其中：$T\_{\\text{lease}}$ 是租期总时长；$T\_1$ 是开始向原服务器续约的时间；$T\_2$
是转为广播求助的时间。租期越短，地址回收越快、但广播和服务器压力越大；办公网常设
8–24 小时，访客 Wi-Fi 常设 1 小时，地址池紧张时要缩短。

## 常见选项

| 选项号     | 名称               | 作用       |
| ------- | ---------------- | -------- |
| 1       | 子网掩码             |          |
| 3       | 路由器（默认网关）        |          |
| 6       | DNS 服务器          |          |
| 12      | 主机名              |          |
| 15      | 域名               | DNS 搜索后缀 |
| 42      | NTP 服务器          |          |
| 51      | 租约时间             |          |
| 66 / 67 | TFTP 服务器 / 启动文件名 | PXE 网络启动 |
| 121     | 无类静态路由           | 下发静态路由   |
| 43 / 60 | 厂商特定信息 / 厂商类标识   | 如设备 ZTP  |

表中三列：选项号、名称、作用。

## DHCP 中继

DHCP 依赖广播，而广播不能跨路由器。为了避免每个子网都部署一台服务器，路由器可配置 **DHCP 中继（relay
agent）**：它收到广播后，以单播转发给指定的服务器，并在报文里填入
`giaddr`（网关接口地址），服务器据此判断来自哪个子网并分配相应地址池的地址。

``` bash
# 在 Linux 路由器上运行中继
sudo apt install isc-dhcp-relay           # 或 dhcrelay
sudo dhcrelay -i eth1 10.0.0.2            # 监听 eth1 的客户端请求，转发给 10.0.0.2
```

## 在 Linux 上做客户端

``` bash
ip addr show eth0
sudo dhclient -v eth0                      # 传统客户端，-v 看过程
sudo dhclient -r eth0                      # 释放
cat /var/lib/dhcp/dhclient.leases          # 租约信息
nmcli device show eth0 | grep -i -E "ip4|dhcp"
networkctl status eth0                     # systemd-networkd
sudo tcpdump -ni eth0 -vv port 67 or port 68
```

抓包能直接看到四步和选项：

``` text
IP 0.0.0.0.68 > 255.255.255.255.67: BOOTP/DHCP, Request, DHCP-Message Discover
IP 192.168.1.1.67 > 192.168.1.50.68: BOOTP/DHCP, Reply, Offer, Your-IP 192.168.1.50, Lease-Time 86400, Router 192.168.1.1, DNS 192.168.1.1
```

## 在 Linux 上搭建服务器（dnsmasq）

dnsmasq 把 DHCP 与 DNS 缓存结合，适合小型网络和家庭实验：

``` bash
sudo apt install dnsmasq
cat <<'EOF' | sudo tee /etc/dnsmasq.d/lan.conf
interface=eth1
dhcp-range=192.168.50.100,192.168.50.200,255.255.255.0,12h
dhcp-option=option:router,192.168.50.1
dhcp-option=option:dns-server,192.168.50.1,8.8.8.8
dhcp-host=aa:bb:cc:dd:ee:ff,192.168.50.10,nas       # 按 MAC 固定分配地址（地址保留）
EOF
sudo systemctl restart dnsmasq
cat /var/lib/misc/dnsmasq.leases                     # 已分配的租约
```

大型环境常使用 ISC Kea（`kea-dhcp4`）、Windows Server DHCP，或路由器自带服务。

## 安全问题

  - **流氓 DHCP 服务器**：恶意设备抢先应答，下发错误网关/DNS，造成中间人；对策：交换机启用 **DHCP
    Snooping**，只信任连接合法服务器的端口；
  - **地址耗尽攻击（DHCP Starvation）**：伪造大量 MAC 申请完地址池；对策：端口安全限制 MAC 数、DHCP
    速率限制；
  - **IP 欺骗**：DHCP Snooping 生成的绑定表可用于 **动态 ARP 检测（DAI）** 和 **IP Source
    Guard**。

## 常见问题

1.  **拿到 169.254.x.x 地址**：DHCP 失败后系统自动分配的链路本地地址；检查链路、服务器、VLAN；
2.  **地址冲突**：静态地址落在地址池内；服务器发 Offer 前会 ping 探测，客户端拿到后会做 ARP 探测（`arping
    -D`）；
3.  **服务端没收到请求**：广播被交换机/VLAN 隔离或缺少中继；
4.  **多台 DHCP 服务器冲突**：家用路由器接进办公网，导致下发错误网关，需要排查 `tcpdump` 里多个 Offer；
5.  **租约信息重启丢失 / 地址变化**：用 MAC 保留固定地址。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层」章节。

## 相关文章

  - 上一篇：[iptables 与
    nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
  - 下一篇：[NAT 穿透 STUN TURN
    ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)
  - [UDP 协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
  - [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)

## Reference

  - [RFC 2131 - Dynamic Host Configuration
    Protocol](https://www.rfc-editor.org/rfc/rfc2131)
  - [RFC 2132 - DHCP Options and BOOTP Vendor
    Extensions](https://www.rfc-editor.org/rfc/rfc2132)
  - [RFC 8415 - DHCPv6](https://www.rfc-editor.org/rfc/rfc8415)
  - [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html)
