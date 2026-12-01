-----

| Title     | Network WiFi Basics                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:12Z`                               |
| Updated @ | `2026-12-01T14:11:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/617) |

-----

# WiFi 基础与标准

Wi-Fi 是基于 **IEEE 802.11**
的无线局域网技术。与有线以太网相比，它使用共享的无线电介质，带来了半双工、干扰、隐藏节点、安全等一系列特有问题。

## 基本概念

  - **STA**（Station）：终端，如手机、笔记本；
  - **AP**（Access Point）：接入点，连接无线与有线网络；
  - **SSID**：网络名；**BSSID**：AP 无线网卡的 MAC 地址；
  - **BSS**：一个 AP 及其关联的终端构成的基本服务集；**ESS**：多个 AP 使用同一 SSID
    组成的扩展服务集（漫游的基础，见 [WiFi
    信道与漫游](https://junxnone.github.io/xwiki/#/0618_Network_WiFi_Channel_Roaming)）；
  - **频段**：2.4 GHz、5 GHz、6 GHz；**信道宽度**：20/40/80/160 MHz。

## 标准演进

| 名称       | 标准             | 频段                  | 最大理论速率       | 关键技术                                     |
| -------- | -------------- | ------------------- | ------------ | ---------------------------------------- |
| Wi-Fi 4  | 802.11n（2009）  | 2.4 / 5 GHz         | 600 Mbit/s   | MIMO，40 MHz 信道                           |
| Wi-Fi 5  | 802.11ac（2013） | 5 GHz               | 约 6.9 Gbit/s | 80/160 MHz，256-QAM，下行 MU-MIMO            |
| Wi-Fi 6  | 802.11ax（2019） | 2.4 / 5 GHz         | 约 9.6 Gbit/s | OFDMA，1024-QAM，上下行 MU-MIMO，BSS Color，TWT |
| Wi-Fi 6E | 802.11ax       | 2.4 / 5 / **6 GHz** | 同 Wi-Fi 6    | 新增 6 GHz 频段，干净、信道多                       |
| Wi-Fi 7  | 802.11be（2024） | 2.4 / 5 / 6 GHz     | 约 46 Gbit/s  | 320 MHz，4096-QAM，多链路操作 MLO               |

表中五列：名称、标准、频段、最大理论速率、关键技术。理论速率是在最优条件下，实际吞吐通常是其 **50%
以下**，并由所有关联设备**共享**。更早的 802.11a/b/g 已基本淘汰（b
仅 11 Mbit/s，g 54 Mbit/s）。

## 频段特性

| 频段      | 优势                     | 劣势                                 |
| ------- | ---------------------- | ---------------------------------- |
| 2.4 GHz | 穿墙好、覆盖广、设备兼容性好         | 仅 3 个互不重叠信道（1、6、11），干扰多（微波炉、蓝牙、邻居） |
| 5 GHz   | 信道多、速率高、干扰少            | 穿墙差，覆盖半径小；部分信道需雷达避让（DFS）           |
| 6 GHz   | 大量干净信道，160/320 MHz 宽信道 | 穿墙更差，需要 Wi-Fi 6E/7 设备              |

表中三列：频段、优势、劣势。

## 为什么无线比有线复杂

  - **半双工共享介质**：同一信道上同一时刻只能有一个设备发送，必须用
    **CSMA/CA**（带冲突避免的载波侦听）：先听信道是否空闲，随机退避，发送后等待
    ACK，无 ACK 则重传；
  - **隐藏节点**：A 和 C 都能连 AP，但互相听不到，同时发送会在 AP 处冲突；用 RTS/CTS 缓解；
  - **链路质量随距离、障碍、干扰变化**，速率动态调整（自适应调制编码 MCS）；
  - **管理帧**：Beacon、探测、认证、关联等。

$$ \\text{信号强度 (dBm)} =
10\\log\_{10}\\left(\\frac{P}{1,\\text{mW}}\\right) $$

其中：$P$ 是以毫瓦计的功率；dBm 是相对 1 mW 的分贝值，越接近 0 越强：−50 dBm 极好，−67 dBm 可流畅看视频，−70
dBm 一般，−80 dBm 不稳定，−90 dBm 基本不可用。每下降 3 dB 功率减半。

## 认证与加密

| 协议                           | 说明                          |
| ---------------------------- | --------------------------- |
| 开放（Open）                     | 无加密，不推荐（可用 OWE 增强）          |
| WEP                          | 已被破解，禁止使用                   |
| WPA / WPA2-PSK（AES-CCMP）     | 预共享密钥；存在离线字典攻击风险，密码要足够长     |
| WPA2/WPA3-Enterprise（802.1X） | 每个用户独立凭证（RADIUS + EAP），企业首选 |
| **WPA3-Personal（SAE）**       | 抗离线字典攻击，前向保密；新设备首选          |

表中两列：协议、说明。

## 在 Linux 上查看

``` bash
iw dev                                    # 无线接口
iw dev wlan0 link                         # 当前连接：SSID、频率、信号、速率
iw dev wlan0 scan | grep -E "SSID|freq|signal"     # 扫描周围 AP（需要 root）
nmcli device wifi list                    # NetworkManager 列出网络与信号
nmcli device wifi connect "SSID" password "xxx"
iwconfig wlan0                            # 旧工具
watch -n1 'iw dev wlan0 station dump'     # AP 模式下的关联终端
sudo tcpdump -ni wlan0mon -e              # 监听模式抓 802.11 帧（需要支持 monitor 的网卡）
```

## 常见问题

1.  **信号满格但网速慢**：同信道干扰、终端过多（共享带宽）、旧设备拖慢整个 BSS（低速率设备占用更多空口时间）；
2.  **2.4 GHz 卡顿**：改用 5/6 GHz；2.4 GHz 固定用 1/6/11 信道；
3.  **覆盖不足**：增加 AP、使用有线回程的 Mesh；
4.  **延迟抖动**：无线重传、省电模式，游戏 / 视频会议建议有线或 5/6 GHz；
5.  **安全**：关闭 WPS，使用 WPA3 / WPA2-AES，访客网络隔离。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [WiFi
    信道与漫游](https://junxnone.github.io/xwiki/#/0618_Network_WiFi_Channel_Roaming)
  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [蓝牙网络](https://junxnone.github.io/xwiki/#/0619_Network_Bluetooth)

## Reference

  - [IEEE 802.11 Wireless
    LAN](https://standards.ieee.org/ieee/802.11/10548/)
  - [Wi-Fi Alliance - Discover
    Wi-Fi](https://www.wi-fi.org/discover-wi-fi)
  - [iw - Linux
    wireless](https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html)
