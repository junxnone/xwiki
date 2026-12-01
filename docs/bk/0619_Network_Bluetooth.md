-----

| Title     | Network Bluetooth                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:19Z`                               |
| Updated @ | `2026-12-01T14:11:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/619) |

-----

# 蓝牙网络

蓝牙（Bluetooth）是**短距离、低功耗**的无线通信技术，工作在 2.4 GHz ISM
频段，用于耳机、键鼠、手柄、穿戴设备、传感器和物联网。它不是以
IP 为中心设计的，但也可以承载网络（PAN）。

## 经典蓝牙与低功耗蓝牙

| 维度   | 经典蓝牙 BR/EDR        | 低功耗蓝牙 BLE（Bluetooth Low Energy） |
| ---- | ------------------ | ------------------------------- |
| 引入   | 蓝牙 1.x–3.0         | 蓝牙 4.0（2010）起                   |
| 速率   | 1–3 Mbit/s（EDR）    | 1 / 2 Mbit/s（5.0 的 LE 2M）       |
| 功耗   | 较高                 | 极低（纽扣电池可用数月至数年）                 |
| 连接   | 持续连接，流式数据          | 短连接、间歇通信、突发数据                   |
| 典型用途 | 音频（A2DP）、文件传输、拨号网络 | 传感器、信标、手环、智能家居                  |
| 拓扑   | 点对点、微微网（1 主 7 从）   | 点对点、广播、Mesh、多连接                 |

表中三列：维度、经典蓝牙、BLE。两者不兼容，双模设备（如手机）同时支持。

## 协议栈

``` mermaid
flowchart TB
    A[应用 / Profile：A2DP HFP HID GATT] --> B[L2CAP：复用与分段]
    B --> C[HCI：主机与控制器接口]
    C --> D[Link Manager / Link Layer：链路管理]
    D --> E[Baseband / PHY：2.4 GHz 射频]
```

图中：最上层是各种应用配置文件（Profile）；L2CAP 负责多路复用和分段重组；HCI
是软件主机栈和蓝牙芯片之间的标准接口；底层是链路控制和射频。Linux
的主机栈是 **BlueZ**。

  - 采用**跳频扩频（FHSS）**：经典蓝牙在 79 个信道间每秒跳 1600 次，抗 Wi-Fi 等干扰；BLE 使用 40 个信道（3
    个广播信道 + 37 个数据信道）。

## 常用 Profile

| Profile    | 用途                              |
| ---------- | ------------------------------- |
| A2DP       | 高质量立体声音频传输（耳机）                  |
| HFP / HSP  | 免提 / 耳机通话                       |
| AVRCP      | 媒体远程控制                          |
| HID / HOGP | 键盘、鼠标、手柄（HID over GATT 是 BLE 版） |
| SPP        | 串口仿真（RFCOMM）                    |
| PAN / BNEP | 蓝牙个人局域网，承载以太网帧                  |
| OPP / FTP  | 文件传输                            |
| **GATT**   | BLE 的通用属性协议，以"服务 - 特征值"形式交换数据   |

表中两列：Profile、用途。

## BLE：广播与 GATT

  - **广播（Advertising）**：设备周期性广播小数据包（≤ 31
    字节，扩展广播可更长），任何扫描者都能收到；信标（iBeacon、Eddystone）靠它；
  - **连接**：中心设备（Central，如手机）连接外设（Peripheral，如手环）后，用 **GATT** 读写数据：
      - **服务（Service）**：一组相关功能，如心率服务；
      - **特征（Characteristic）**：具体数据项，可读、写、通知（Notify）；
      - **描述符**：特征的附加配置，如开启通知；
  - 配对与加密：LE Secure Connections（基于 ECDH）、Just Works、Passkey、Numeric
    Comparison。

## 蓝牙网络：PAN 与 Mesh

  - **PAN（个人局域网）**：通过 BNEP 在蓝牙上承载以太网，设备可共享手机的网络（蓝牙网络共享 /
    tethering），速度低、延迟高，已被 Wi-Fi 热点取代；
  - **Bluetooth Mesh**：基于 BLE 的多对多网状网络，使用**消息泛洪**（受控），节点中继，用于楼宇照明、传感器网络；
  - **与 IP 的关系**：IPv6 over BLE（6LoWPAN）可让 BLE 设备拥有 IPv6 地址；Matter
    等智能家居标准在 BLE 上做设备入网。

## 在 Linux 上使用（BlueZ）

``` bash
bluetoothctl                          # 交互式管理
#   power on / scan on / devices / pair XX:XX:.. / connect XX:XX:.. / trust XX:XX:..
hciconfig -a                          # 旧工具：适配器信息
sudo hcitool lescan                   # 旧工具：扫描 BLE 广播
sudo btmon                            # 实时监视 HCI 流量（相当于抓包）
sudo btmgmt info
gatttool -b XX:XX:XX:XX:XX:XX --primary      # 列出 GATT 服务（旧工具）
sudo systemctl status bluetooth
rfkill list                           # 无线开关：硬/软阻塞
```

Python 访问 BLE：

``` python
import asyncio
from bleak import BleakScanner, BleakClient

async def main():
    for d in await BleakScanner.discover(timeout=5):
        print(d.address, d.name)
    async with BleakClient("XX:XX:XX:XX:XX:XX") as c:
        for s in c.services:
            print(s.uuid)
asyncio.run(main())
```

抓取蓝牙空口包需要专用嗅探器（Ubertooth、nRF Sniffer），`btmon` 只能看主机侧 HCI。

## 与 Wi-Fi 的共存

两者都在 2.4 GHz：蓝牙的跳频能躲开 Wi-Fi 占用的信道（自适应跳频 AFH），但 Wi-Fi 2.4 GHz +
蓝牙音频同时使用时仍可能互相干扰，造成音频断续或 Wi-Fi 吞吐下降；解决方案：Wi-Fi 用 5/6
GHz，或使用芯片内的共存机制。

## 安全

  - 历史漏洞：BlueBorne、KNOB、BIAS 等；保持系统与固件更新；
  - 设备默认**不可发现**，不要长期保持"可被发现"；
  - 公共场合关闭 Just Works 配对，使用带确认的配对方式；
  - 注意 BLE 广播的**隐私**：使用可解析私有地址（RPA）避免被追踪。

## 常见问题

1.  **连不上 / 经常断**：电池低、距离远、干扰，重新配对（`remove` 后再 `pair`）；
2.  **耳机音质差**：HFP 通话模式降为单声道 8/16 kHz；A2DP 与 HFP
    之间切换；编码（SBC、AAC、aptX、LDAC、LC3）影响音质与延迟；
3.  **Linux 下蓝牙不工作**：`rfkill unblock bluetooth`，检查固件（`dmesg | grep -i
    bluetooth`）；
4.  **BLE 吞吐低**：调整连接间隔、MTU（`ATT_MTU` 默认 23，可协商到 247+）、使用 LE 2M PHY。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [WiFi
    基础与标准](https://junxnone.github.io/xwiki/#/0617_Network_WiFi_Basics)
  - [MQTT](https://junxnone.github.io/xwiki/#/0632_Network_MQTT)

## Reference

  - [Bluetooth Core
    Specification](https://www.bluetooth.com/specifications/specs/)
  - [BlueZ - Official Linux Bluetooth protocol
    stack](http://www.bluez.org/)
  - [bleak - Bluetooth Low Energy platform agnostic
    client](https://github.com/hbldh/bleak)
