-----

| Title     | Network TUN TAP                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:21Z`                               |
| Updated @ | `2026-12-01T14:36:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/654) |

-----

# 虚拟网卡 TUN TAP

**TUN** 和 **TAP** 是 Linux
内核提供的**虚拟网络设备**：它们一端是内核网络栈里的普通网络接口，另一端是**用户态程序打开的文件描述符**。程序读这个设备就拿到内核"要发出的包"，写这个设备就像是"从网线上收到了包"。VPN（OpenVPN、WireGuard
用户态版、Tailscale）、虚拟机网络、隧道、网络仿真都靠它。

## TUN 与 TAP 的区别

| 特性                  | TUN           | TAP                |
| ------------------- | ------------- | ------------------ |
| 工作层次                | **三层**（IP 包）  | **二层**（以太网帧）       |
| 读写内容                | 原始 IP 包       | 完整以太网帧（含 MAC 头）    |
| 是否有 MAC 地址 / 参与 ARP | 否             | 是                  |
| 用途                  | 路由型 VPN、IP 隧道 | 桥接型 VPN、虚拟机网卡、二层互联 |
| 可加入网桥               | 否             | 是                  |

表中三列：特性、TUN、TAP。设备文件为 `/dev/net/tun`，通过 `ioctl(TUNSETIFF)` 并指定 `IFF_TUN`
或 `IFF_TAP` 创建。

``` mermaid
flowchart LR
    APP["应用程序 / 内核协议栈<br/>(目的 10.8.0.5)"] -->|路由到 tun0| T["tun0 接口"]
    T -->|read 得到 IP 包| P["用户态 VPN 进程"]
    P -->|加密 封装 经真实网卡发出| NIC["eth0 → 公网"]
    NIC2["eth0 收到加密包"] --> P
    P -->|解密后 write| T
    T --> STACK["内核协议栈 → 目的应用"]
```

图中：发往隧道网段的包按路由进入 `tun0`；用户态进程 `read` 出 IP 包，加密后用普通 socket
通过真实网卡发给对端；对端回包解密后 `write` 回
`tun0`，内核就当作从该接口收到了一个包，交给协议栈。

## 用命令创建

``` bash
# 创建 TUN / TAP 设备（持久，不依赖进程）
sudo ip tuntap add dev tun0 mode tun user $USER
sudo ip tuntap add dev tap0 mode tap
sudo ip addr add 10.8.0.1/24 dev tun0
sudo ip link set tun0 up
ip tuntap show                         # 列出
ip -d link show tun0
sudo ip tuntap del dev tun0 mode tun
```

此时设备已存在但**没有程序读写**，包进去后无人处理（会被丢弃）。需要用户态程序打开它。

## 写一个最小的程序（Python）

``` python
import os, fcntl, struct

TUNSETIFF = 0x400454ca
IFF_TUN, IFF_NO_PI = 0x0001, 0x1000

fd = os.open("/dev/net/tun", os.O_RDWR)
fcntl.ioctl(fd, TUNSETIFF, struct.pack("16sH", b"tun0", IFF_TUN | IFF_NO_PI))
# 之后：sudo ip addr add 10.8.0.1/24 dev tun0; sudo ip link set tun0 up
while True:
    pkt = os.read(fd, 2048)             # 得到一个 IPv4/IPv6 包
    ver = pkt[0] >> 4
    print(f"IPv{ver} len={len(pkt)} src={'.'.join(map(str, pkt[12:16]))} dst={'.'.join(map(str, pkt[16:20]))}")
    # 实际 VPN：这里加密并通过 UDP 发给对端；收到对端数据后 os.write(fd, 解密后的包)
```

`IFF_NO_PI` 表示不带 4 字节的包信息头（协议类型等）；`IFF_MULTI_QUEUE` 可创建多队列设备提高多核性能。

运行后 `ping 10.8.0.5` 就能在程序里看到 ICMP 包；在程序里构造 ICMP 应答 `write`
回去，就实现了一个"假的主机"。

## 典型用途

  - **VPN**：OpenVPN（`dev tun` 路由模式 / `dev tap` 桥接模式）、WireGuard（内核实现，不通过
    TUN，但 `wireguard-go` 用户态实现使用 TUN）、Tailscale、ZeroTier；
  - **虚拟机 / 网络仿真**：QEMU 的 `-netdev tap` 把 TAP 加入网桥，使虚拟机与物理网络二层互通，见 [网桥
    bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)；
  - **代理与透明代理**：`tun2socks`、Clash / sing-box 的 TUN 模式，让所有应用的 IP 流量被接管再转为
    SOCKS/HTTP，见 [代理
    sing-box](https://junxnone.github.io/linux/#/0176_Tools_Networks_Proxy_sing_box)；
  - **用户态协议栈 / 网络测试**：lwIP、gVisor netstack、Scapy 构造包，抓包后回放；
  - **隧道**：自定义封装（IP-in-UDP）。

## OpenVPN 示例（对比路由与桥接）

``` ini
# 路由模式（TUN）：客户端在独立子网，推送路由
dev tun
server 10.8.0.0 255.255.255.0
push "route 192.168.10.0 255.255.255.0"

# 桥接模式（TAP）：客户端像接在公司二层网络里（广播可达，性能较差）
dev tap0
server-bridge 192.168.10.1 255.255.255.0 192.168.10.100 192.168.10.200
```

大多数场景用 **TUN（路由）**：广播少，效率高，易于隔离；仅当需要二层协议（如 NetBIOS 广播、非 IP 协议、PXE）时才用
TAP。

## 用 tcpdump 和 ip 观察

``` bash
sudo tcpdump -ni tun0                  # TUN 上看到的是没有以太网头的 IP 包（链路类型 RAW）
sudo tcpdump -nei tap0                 # TAP 上可以看到 MAC 头
ip route show dev tun0
ip -s link show tun0                   # 收发包计数
ls -l /dev/net/tun                     # 设备文件权限；容器中需要 --device /dev/net/tun --cap-add NET_ADMIN
```

## 注意事项

  - **权限**：创建 / 配置需要 `CAP_NET_ADMIN`；容器内使用要显式授予；
  - **MTU**：隧道封装增加头部，TUN 的 MTU 要小于物理 MTU（如 1500 → 1400），否则分片或丢包，见 [MTU 与
    Jumbo
    Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)；
  - **回环陷阱**：VPN 自己的加密流量不能再被路由进 `tun0`，否则无限循环；要为 VPN 服务器地址保留一条走物理网卡的路由；
  - **性能**：每个包要经内核 → 用户态 → 内核两次拷贝，吞吐受限；高性能场景用内核实现（WireGuard、IPsec）或多队列 +
    批处理（`vnet_hdr`、GSO）；
  - **安全**：TUN/TAP 程序拿到的是明文流量，权限和隔离要严格。

## 与相关虚拟设备对比

| 设备                      | 说明                     |
| ----------------------- | ---------------------- |
| veth                    | 成对的虚拟网线，一端进容器；两端都在内核   |
| macvlan / ipvlan        | 在物理网卡上创建多个"子接口"        |
| **tun / tap**           | 另一端是**用户态进程**          |
| dummy                   | 只丢弃发出的包，用于给本机分配永远存在的地址 |
| bridge / bond / vlan    | 内核里的二层聚合 / 虚拟交换        |
| wireguard / vxlan / gre | 内核内置的隧道设备              |

表中两列：设备、说明。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [网桥 bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)
  - [VPN 基础 IPsec
    WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)

## Reference

  - [Linux Universal TUN/TAP device
    driver](https://www.kernel.org/doc/html/latest/networking/tuntap.html)
  - [tuntap -
    ip-tuntap(8)](https://man7.org/linux/man-pages/man8/ip-tuntap.8.html)
  - [OpenVPN
    Manual](https://openvpn.net/community-resources/reference-manual-for-openvpn-2-6/)
