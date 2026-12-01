-----

| Title     | Network WiFi Channel Roaming                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:11:15Z`                               |
| Updated @ | `2026-12-01T14:11:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/618) |

-----

# WiFi 信道与漫游

Wi-Fi 的体验很大程度取决于**信道规划**（谁和谁在同一频率上争用）和**漫游**（终端在多个 AP 之间移动时能否平滑切换）。

## 信道与信道宽度

信道是频段内划分的一段频率。**信道宽度**越大速率越高，但可用的互不重叠信道越少、越容易受干扰。

### 2.4 GHz

  - 信道 1–13（中国 1–13，美国 1–11），每个信道间隔 5 MHz，而 20 MHz 宽度的信道会重叠；
  - **只有 1、6、11 三个互不重叠**，所以相邻 AP 要用这三个之一，不要用 2、3、4…；
  - 不建议使用 40 MHz：几乎占满整个频段。

### 5 GHz

| 信道               | 说明                       |
| ---------------- | ------------------------ |
| 36–48（UNII-1）    | 室内，无需雷达检测                |
| 52–64（UNII-2）    | 需要 DFS（动态频率选择），检测到雷达必须撤出 |
| 100–144（UNII-2e） | DFS，可用信道多                |
| 149–165（UNII-3）  | 常用                       |

表中两列：信道段、说明。5 GHz 20 MHz 信道可用约 25 个，80 MHz 约 6 个，160 MHz 约 2
个。**DFS**：检测到气象雷达信号要立即换信道，会造成数十秒中断，且需要先监听 1–10 分钟才能启用。

### 6 GHz

Wi-Fi 6E/7 新增 1200 MHz 频谱，**59 个 20 MHz 信道**或 7 个 160 MHz、3 个 320 MHz
信道，且只有新设备，干扰少。

## 信道规划原则

  - **同信道干扰（CCI）**：两个 AP 在同一信道，必须轮流使用空口，即使是不同网络——相当于共享一条带宽；
  - **邻信道干扰（ACI）**：部分重叠，更糟，因为互相当噪声而不是礼让；
  - 目标：相邻 AP 使用**不同**信道，功率适当，不要过大；
  - **功率不是越大越好**：AP 发射功率大于终端，会出现"能听到 AP 但终端上行到不了"的单向链路；调整为与终端功率匹配（如 AP
    15–17 dBm）；
  - **不要盲目使用宽信道**：高密度部署用 20/40 MHz，低密度才用 80/160；
  - 自动信道功能（RRM）可用，但要验证。

<!-- end list -->

``` bash
sudo iw dev wlan0 scan | grep -E "SSID|freq|signal|primary channel"   # 看周围信道占用
nmcli -f SSID,CHAN,RATE,SIGNAL device wifi list                         # 简明列表
sudo iw dev wlan0 info | grep -E "channel|txpower"
```

图形化分析：Wi-Fi Analyzer（Android）、inSSIDer、Wireshark 配合监听模式；专业场景用频谱分析仪（识别非
Wi-Fi 干扰如微波炉、摄像头）。

## 漫游（Roaming）

终端在同一 ESS（相同 SSID 与安全配置的多个 AP）中移动时，从当前 AP 切换到另一个更好的 AP。**漫游决定权在终端**，AP
只能提供建议。

``` mermaid
sequenceDiagram
    participant S as 终端
    participant A1 as AP1（当前）
    participant A2 as AP2（目标）
    S->>A1: 数据通信，RSSI 逐渐下降
    Note over S: 低于漫游阈值，开始扫描
    S->>A2: 探测请求 / 认证 / 重关联
    A2-->>S: 认证与关联响应
    Note over S,A2: 完成 4 次握手后继续通信（切换中断数十到数百毫秒）
```

图中：终端发现当前信号变差，自行扫描并连接信号更好的 AP；每次漫游都要重新认证、关联和密钥协商，期间会有短暂中断。

### 影响漫游体验的因素

  - **粘性客户端（sticky client）**：终端过度粘着旧 AP，信号已很差仍不切换。对策：AP 侧的最小 RSSI
    门限、802.11k/v 引导；
  - **漫游耗时**：完整的 WPA2-Enterprise 认证可能需要几百毫秒到数秒，语音通话会中断；
  - **重叠覆盖**：相邻 AP 的覆盖应重叠约 15%–20%，信号边界在 −67 dBm 左右。

### 快速漫游标准

| 标准              | 作用                                       |
| --------------- | ---------------------------------------- |
| **802.11k**     | 邻居报告：AP 告诉终端附近有哪些 AP 及其信道，缩短扫描           |
| **802.11v**     | BSS 切换管理：AP 建议/要求终端迁移到更好的 AP，实现负载均衡      |
| **802.11r（FT）** | 快速 BSS 转换：预先派生密钥，漫游时跳过完整认证（耗时降至 \<50 ms） |
| PMK 缓存 / OKC    | 缓存主密钥，减少 802.1X 重复认证                     |

表中两列：标准、作用。同时启用 k/v/r 能显著改善语音和视频通话的漫游体验；部分老设备不兼容 11r，需要谨慎。

### 两种组网方式

  - **胖 AP / 独立 AP**：各自独立配置，同 SSID，管理繁琐，需手工同步；
  - \*\*瘦 AP + 无线控制器（AC）\*\*或云管理：统一配置、统一信道和功率、集中漫游决策；
  - **Mesh**：AP 之间无线回程，部署方便但会减半吞吐，优先使用有线回程。

## 在 Linux 上观察漫游

``` bash
iw dev wlan0 link                                   # 当前 BSSID，漫游后会变化
journalctl -u wpa_supplicant -f | grep -i -E "roam|CTRL-EVENT-CONNECTED"
sudo wpa_cli -i wlan0 roam aa:bb:cc:dd:ee:ff        # 手动漫游到指定 BSSID
sudo iw dev wlan0 scan | grep -E "BSS|signal|SSID"  # 同 SSID 下可见的所有 AP
```

## 常见问题

1.  **走动时掉线或卡顿**：重叠不够、漫游门限不合适、粘性客户端；启用 11k/v/r；
2.  **同一房间两台 AP 反而更慢**：信道相同相互干扰，或功率过大；
3.  **DFS 信道偶发断线**：雷达事件触发；高可靠场景避开 DFS 信道；
4.  **设备多时变慢**：每个 AP 建议关联终端 \< 30–50 个，高密场景（教室、会场）需要更多 AP + 较低功率 + 窄信道；
5.  **不同厂商 AP 混用**：漫游算法与 11r 兼容性问题。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [WiFi
    基础与标准](https://junxnone.github.io/xwiki/#/0617_Network_WiFi_Basics)
  - [以太网供电 PoE](https://junxnone.github.io/xwiki/#/0620_Network_PoE)

## Reference

  - [IEEE 802.11k/v/r
    Amendments](https://standards.ieee.org/ieee/802.11/10548/)
  - [Wi-Fi Alliance - Wi-Fi CERTIFIED Wi-Fi Agile
    Multiband](https://www.wi-fi.org/discover-wi-fi/specifications)
  - [wpa\_supplicant documentation](https://w1.fi/wpa_supplicant/)
