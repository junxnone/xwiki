-----

| Title     | Network PoE                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:22Z`                               |
| Updated @ | `2026-12-01T14:11:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/620) |

-----

# 以太网供电 PoE

**PoE**（Power over Ethernet）通过**同一根网线**同时传输数据和电力，给 AP、IP 摄像头、IP
电话、门禁、小型交换机等设备供电，不用单独布电源线。

## 为什么用 PoE

  - **简化布线**：吊顶上的 AP、摄像头不方便取电；
  - **集中供电与备电**：交换机端接 UPS，全网设备断电后仍能工作；
  - **远程控制**：可在交换机上远程重启某个端口的受电设备；
  - 安全：低电压（\< 57 V），且先检测后供电。

## 角色

  - **PSE**（Power Sourcing Equipment，供电设备）：PoE 交换机、PoE
    注入器（Injector）、中跨设备（Midspan）；
  - **PD**（Powered Device，受电设备）：AP、摄像头、电话等；
  - 双方通过**检测—分级—供电**的握手确保安全：

<!-- end list -->

``` mermaid
sequenceDiagram
    participant PSE as PSE（交换机端口）
    participant PD as PD（受电设备）
    PSE->>PD: 检测：施加小电压，测量签名电阻（约 25 kΩ）
    PD-->>PSE: 回应有效签名，确认是 PoE 设备
    PSE->>PD: 分级：识别功率等级
    PSE->>PD: 上电：供应 44–57 V 直流
    Note over PSE,PD: 持续监测电流；断开或过载则切断
```

图中：PSE 先用低电压探测对方是否为有效 PoE 设备，再识别需要多大功率，最后才正式供电；普通网卡不会有这个签名电阻，因此不会被误供电烧坏。

## 标准

| 标准             | 别名            | PSE 输出功率 | PD 可用功率 | 线对  | 典型设备                |
| -------------- | ------------- | -------- | ------- | --- | ------------------- |
| 802.3af        | PoE（Type 1）   | 15.4 W   | 12.95 W | 2 对 | IP 电话、基础 AP、摄像头     |
| 802.3at        | PoE+（Type 2）  | 30 W     | 25.5 W  | 2 对 | 双频 AP、PTZ 摄像头       |
| 802.3bt Type 3 | PoE++ / 4PPoE | 60 W     | 51 W    | 4 对 | Wi-Fi 6/6E AP、LED 灯 |
| 802.3bt Type 4 | PoE++ / 高功率   | 90–100 W | 71.3 W  | 4 对 | 显示屏、笔记本、小型 PTZ      |

表中六列：标准、别名、PSE 输出功率、PD 可用功率、线对、典型设备。线缆上有损耗（线越长越大），所以 PD 实际可用功率低于 PSE 输出。

PD 可获得的功率可以估算：

$$ P\_{\\text{PD}} = P\_{\\text{PSE}} - I^2 R\_{\\text{线}} $$

其中：

  - $P\_{\\text{PD}}$：受电设备实际得到的功率；
  - $P\_{\\text{PSE}}$：供电设备端口输出功率；
  - $I$：线路电流；
  - $R\_{\\text{线}}$：网线的直流电阻（越长、越细、铜包铝线电阻越大）。

所以**必须用纯铜线**，铜包铝（CCA）网线电阻高，易发热且超距后供电不稳。

## 供电线对

  - **Alternative A**：用数据线对 1/2、3/6 同时传数据与电力；
  - **Alternative B**：用空闲线对 4/5、7/8（100M 以太网时）；
  - 千兆以太网使用四对线传输数据，PoE 在变压器中心抽头上叠加直流；
  - 802.3bt 使用**四对**线同时供电。

## 距离与线缆

  - 以太网标准距离 **100 m**；PoE 不改变这个限制，超长需要中继 / 延长器；
  - 推荐 Cat5e / Cat6 **纯铜**线；大功率 PoE++ 在束扎网线时发热明显，注意线缆温升与规格；
  - 光口交换机 + 光电转换器 + PoE 可跨更远。

## 配置与管理

PoE 交换机一般可按端口设置：开关、最大功率、优先级、定时开关；整机有**功率预算**：

$$ \\sum\_{i} P\_i \\le P\_{\\text{预算}} $$

其中：$P\_i$ 是第 $i$ 个端口分配的功率（按分级，不是实际消耗）；$P\_{\\text{预算}}$ 是交换机 PoE
总功率预算。超出预算时按优先级断开低优先级端口。例：24 口 PoE 交换机总预算 370 W，插满 24 个
30 W 的 PoE+ 设备需要 720 W，会超出，需要关注总预算而不仅是单口功率。

Linux 中常见的使用方式是**监控**：许多 PoE 交换机提供 SNMP / Web / CLI：

``` bash
snmpwalk -v2c -c public 192.168.1.2 1.3.6.1.2.1.105     # POWER-ETHERNET-MIB：端口供电状态与功率
ethtool --show-pse eth0                                 # 较新内核（6.x+）支持 PSE 控制的接口
ip -s link show eth1                                    # PD 掉线可能表现为 link flap
```

交换机 CLI（Cisco 风格）：

``` text
show power inline
interface GigabitEthernet0/5
 power inline auto max 30000
 power inline never          # 关闭该口供电
```

## 无标准与被动 PoE

  - **被动 PoE**（Passive PoE）：直接在线对上加固定电压（常见 24 V、48
    V），**不做检测**，错误接到普通网卡可能烧毁设备。常见于
    Ubiquiti 等厂商的部分产品；
  - 使用前确认设备支持的 PoE 标准与电压，**不要把被动 PoE 注入器接到不支持的设备**。

## 常见问题

1.  **PD 不上电**：线缆太长或质量差、功率等级不够、交换机预算耗尽、线对断路；
2.  **设备反复重启**：功率不足（如摄像头红外灯开启时电流增大）、预算过载；
3.  **网速上不去**：PoE 不影响速率，问题多在线缆质量（CCA、线序错误）；
4.  **PoE 与 PoE 注入器同时接**：避免两个电源同时馈电；
5.  **雷击与浪涌**：室外设备使用带浪涌保护的 PoE 防雷器，并接地；
6.  **温升**：高功率下线缆内部发热，大束敷设要降额。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [WiFi
    基础与标准](https://junxnone.github.io/xwiki/#/0617_Network_WiFi_Basics)
  - [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)

## Reference

  - [IEEE 802.3af/at/bt Power over
    Ethernet](https://standards.ieee.org/ieee/802.3bt/6749/)
  - [Ethernet Alliance -
    PoE](https://ethernetalliance.org/technology/poe/)
