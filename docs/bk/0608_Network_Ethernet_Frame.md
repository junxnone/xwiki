-----

| Title     | Network Ethernet Frame                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:10:30Z`                               |
| Updated @ | `2026-12-01T14:10:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/608) |

-----

# 以太网帧格式

以太网（IEEE 802.3）是有线局域网的主流技术。一个\*\*帧（Frame）\*\*是链路层传输的基本单位：把上层的 IP
包装进去，加上目的/源 MAC 地址和校验。

## 帧结构（Ethernet II）

``` text
+-----------+-----+----------+----------+-----------+------------------+--------+
| 前导码 7B | SFD | 目的 MAC | 源 MAC   | 类型 2B   | 载荷 46–1500 B   | FCS 4B |
|           | 1B  |   6B     |   6B     | EtherType | （IP 包等）      |        |
+-----------+-----+----------+----------+-----------+------------------+--------+
              ↑ 由网卡硬件处理，抓包看不到       ↑ 抓包看到的帧从目的 MAC 开始（通常不含 FCS）
```

图中：前导码与起始帧定界符（SFD）用于接收端同步，由硬件处理；真正的"帧"从目的 MAC 开始，到 FCS 结束；中间的 EtherType
指示载荷是什么协议。

| 字段        | 长度         | 作用                                                     |
| --------- | ---------- | ------------------------------------------------------ |
| 前导码 + SFD | 8 字节       | 10101010… 同步信号，抓包不可见                                   |
| 目的 MAC    | 6 字节       | 接收方网卡地址（可为单播/组播/广播）                                    |
| 源 MAC     | 6 字节       | 发送方网卡地址                                                |
| EtherType | 2 字节       | 上层协议：0x0800 IPv4、0x86DD IPv6、0x0806 ARP、0x8100 VLAN 标签 |
| 载荷        | 46–1500 字节 | 上层数据；不足 46 字节要**填充**                                   |
| FCS       | 4 字节       | CRC-32 校验，错误帧直接丢弃                                      |

表中三列：字段、长度、作用。

## 长度限制与开销

  - 最小帧 64 字节（目的 MAC 到 FCS）：$6+6+2+46+4=64$；最大帧 1518 字节（载荷 1500）；
  - 最小长度的来源：早期共享介质上需要保证冲突检测；
  - 每帧之间还有 12 字节的**帧间隙（IFG）**，加上 8 字节前导码，线路上实际每帧多占 20 字节：

$$ \\eta = \\frac{L\_{\\text{载荷}}}{L\_{\\text{载荷}} + 38} $$

其中：$\\eta$ 是以太网效率；38 = 前导码 + SFD 8 + 帧头 14 + FCS 4 + IFG 12。载荷 1500 字节时
$\\eta\\approx 97.5%$，64 字节最小帧时只有约 $46/84\\approx 55%$。线速 1 Gbit/s 下最小帧约
**1.488 Mpps**：$10^9/(84\\times 8)$，这是网络设备小包处理能力的基准。

## EtherType 与 802.3 长度字段

早期还有 IEEE 802.3 帧格式，用这两个字节表示**长度**。规则：值 ≤ 1500 表示长度（802.3），值 ≥
1536（0x0600）表示 EtherType（Ethernet II）。现代网络几乎全部使用 Ethernet II。

## VLAN 标签（802.1Q）

在源 MAC 之后插入 4 字节标签，EtherType 先是 0x8100：

``` text
| 目的 MAC | 源 MAC | 0x8100 | TCI(2B) | 真正的 EtherType | 载荷 | FCS |
                               PCP(3) DEI(1) VLAN ID(12)
```

  - **VLAN ID**：12 位，1–4094；
  - **PCP**：3 位优先级（802.1p），用于 QoS；
  - 带标签后帧最大 1522 字节。详见
    [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)。

## 单播、组播与广播

  - 单播：目的 MAC 是某一块网卡的地址；
  - 广播：`ff:ff:ff:ff:ff:ff`，同一广播域所有主机接收（ARP 请求）；
  - 组播：目的 MAC 最低位为 1，如 `01:00:5e:xx:xx:xx`（IPv4
    组播）、`33:33:xx:xx:xx:xx`（IPv6 组播），见 [广播 组播
    单播](https://junxnone.github.io/xwiki/#/0616_Network_Cast_Types)。

## 用工具看帧

``` bash
sudo tcpdump -nei eth0 -c 3                    # -e 显示以太网头
# 10:00:00.1 aa:bb:cc:00:00:01 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 10.0.0.5 tell 10.0.0.2
sudo tcpdump -nei eth0 -XX -c 1 arp            # 十六进制显示整个帧
sudo tcpdump -nei eth0 ether broadcast         # 只看广播帧
sudo tcpdump -nei eth0 'ether proto 0x8100'    # 带 VLAN 标签的帧
ethtool -S eth0 | grep -i -E "crc|align|fcs|runt|giant"    # 网卡级错误计数：CRC 错误、过短/过长帧
ip -s link show eth0                           # errors / dropped
```

`rx_crc_errors` 增长通常是**物理层问题**：网线质量差、接触不良、光模块故障、双工不匹配。

## 双工与自协商

  - **全双工**：双方可同时收发，无冲突（现代交换机）；
  - **半双工**：共享介质，使用 CSMA/CD 冲突检测（集线器时代）；
  - **自协商**：双方通过 FLP 脉冲协商速率和双工；一端强制、一端自动会造成**双工不匹配**：一端全双工、另一端半双工，现象是链路
    UP 但大量 `late collision` 与丢包，吞吐极低。

<!-- end list -->

``` bash
ethtool eth0 | grep -E "Speed|Duplex|Auto-negotiation|Link detected"
```

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
  - [数据封装与解封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)
  - [MTU 与 Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)

## Reference

  - [IEEE 802.3 Ethernet](https://standards.ieee.org/ieee/802.3/7071/)
  - [IEEE 802.1Q VLAN](https://standards.ieee.org/ieee/802.1Q/10323/)
  - [IANA EtherType
    注册表](https://www.iana.org/assignments/ieee-802-numbers/ieee-802-numbers.xhtml)
