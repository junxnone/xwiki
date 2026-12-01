-----

| Title     | Network Switch MAC Table                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:10:33Z`                               |
| Updated @ | `2026-12-01T14:10:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/609) |

-----

# 交换机与 MAC 地址表

**交换机**（二层交换机）连接同一网段内的多台设备，按帧里的目的 MAC
地址，把帧**只转发到目标所在的端口**。它取代了集线器（把收到的帧向所有端口广播），消除了冲突、大幅提升了局域网效率。

## 交换机的四个基本动作

| 动作          | 触发                  | 做什么                            |
| ----------- | ------------------- | ------------------------------ |
| 学习（Learn）   | 收到一个帧               | 把**源 MAC** 与**入端口**记录到 MAC 地址表 |
| 转发（Forward） | 目的 MAC 在表里          | 只从对应端口发出                       |
| 泛洪（Flood）   | 目的 MAC 未知 / 广播 / 组播 | 从**除入端口外的所有端口**发出              |
| 过滤（Filter）  | 目的 MAC 就在入端口所在网段    | 丢弃，不转发                         |
| 老化（Age）     | 表项长时间未更新（默认 300 秒）  | 删除该表项                          |

表中三列：动作、触发、做什么。

``` mermaid
sequenceDiagram
    participant A as 主机 A (端口1)
    participant SW as 交换机
    participant B as 主机 B (端口2)
    participant C as 主机 C (端口3)
    A->>SW: 帧 A→B（目的 MAC 未知）
    Note over SW: 学习：A 在端口 1；B 未知，泛洪到端口 2、3
    SW->>B: 转发
    SW->>C: 转发（C 丢弃，目的不是它）
    B->>SW: 回复 B→A
    Note over SW: 学习：B 在端口 2；A 已知，只发到端口 1
    SW->>A: 单播转发
```

图中：第一个帧因为不知道 B 在哪，交换机向其他端口泛洪，同时学到 A 的位置；B 回复时交换机又学到 B 的位置并只转发给 A。之后 A↔B
的通信只占用端口 1 和 2，不再打扰 C。

## MAC 地址表（CAM 表）

  - 保存 **（VLAN, MAC）→ 端口** 的映射，由硬件 CAM / TCAM 存储，容量有限（几千到几十万条）；
  - 表项动态学习，老化时间一般 300 秒；
  - 也可手工添加静态表项（用于固定设备或安全）；
  - 表满后新地址无法学习，帧只能泛洪，性能下降且泄露流量——**MAC 泛洪攻击**（macof）就利用这一点。

Linux 作为软交换机（bridge）时可以查看：

``` bash
bridge fdb show br br0                  # 转发数据库：MAC、端口、VLAN、是否 permanent / 老化
bridge fdb show dev eth1
sudo bridge fdb add aa:bb:cc:dd:ee:ff dev eth1 master static     # 静态表项
ip -d link show br0 | grep ageing       # 老化时间
sudo ip link set br0 type bridge ageing_time 30000                # 单位 1/100 秒
```

Cisco 风格设备：`show mac address-table`；华为：`display mac-address`。

## 冲突域与广播域

  - **冲突域**：同一介质上可能发生碰撞的范围。集线器所有端口同一冲突域；交换机**每个端口一个冲突域**（全双工下无冲突）；
  - **广播域**：广播帧能到达的范围。交换机**不隔离广播**，同一 VLAN 内所有端口属于同一广播域；**路由器或 VLAN**
    才能隔离。

| 设备          | 隔离冲突域 | 隔离广播域        |
| ----------- | ----- | ------------ |
| 集线器         | 否     | 否            |
| 二层交换机       | 是     | 否（除非划分 VLAN） |
| 路由器 / 三层交换机 | 是     | 是            |

表中三列：设备、是否隔离冲突域、是否隔离广播域。

## 转发方式

  - **存储转发（Store-and-forward）**：收完整个帧，校验 FCS 无误再转发，错误帧不外传，延迟较大（主流）；
  - **直通（Cut-through）**：读到目的 MAC 就开始转发，延迟极低（数据中心、高频交易），但会转发错误帧；
  - **无碎片（Fragment-free）**：收满 64 字节再转发，介于两者之间。

## 二层交换机与三层交换机

  - 二层交换机只看 MAC；
  - **三层交换机**同时具备路由功能：VLAN 间通信由交换机内的 SVI
    接口用硬件转发（ASIC），速度远高于传统路由器，园区网和数据中心的核心
    / 汇聚层普遍使用。

## 环路与广播风暴

交换网络若有环路（冗余链路），广播帧会无限循环、MAC
表反复漂移，几秒内耗尽带宽，称为**广播风暴**。解决办法：\*\*生成树协议（STP）\*\*阻塞冗余链路，见
[生成树
STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)；或使用链路聚合把多条链路捆绑，见
[链路聚合 LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP)。

## 常见问题

1.  **MAC 漂移**：同一 MAC 在不同端口间来回出现，意味着环路或 MAC 地址冲突（`show mac
    address-table` 里看到该 MAC 频繁变化）；
2.  **虚拟机迁移后短时断网**：MAC 表仍指向旧端口，需要 RARP/GARP 广播通知交换机更新；
3.  **端口安全**：限制每个端口可学习的 MAC 数量，防止泛洪攻击与未授权接入；
4.  **镜像端口（SPAN）**：把某端口流量复制到抓包端口，用
    [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
    分析。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「2
链路层与局域网」章节。

## 相关文章

  - [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
  - [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)
  - [网桥 bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)

## Reference

  - [IEEE 802.1D MAC
    Bridges](https://standards.ieee.org/ieee/802.1D/3391/)
  - [Linux bridge
    documentation](https://www.kernel.org/doc/html/latest/networking/bridge.html)
