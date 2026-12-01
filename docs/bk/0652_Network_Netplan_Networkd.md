-----

| Title     | Network Netplan Networkd                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:14Z`                               |
| Updated @ | `2026-12-01T14:36:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/652) |

-----

# netplan 与 systemd-networkd

Linux 的网络配置在不同发行版上方式各异。现代系统常见的三种栈：**Netplan**（Ubuntu 的声明式配置前端，Server
默认）、**systemd-networkd**（轻量网络守护进程）、**NetworkManager**（桌面与笔记本为主）。本文讲前两者的关系和写法。命令行即时配置见
[ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)——它们重启就失效，需要用这些工具持久化。

## 它们的关系

``` mermaid
flowchart LR
    Y["/etc/netplan/*.yaml<br/>声明式 YAML"] --> N[netplan generate]
    N --> B1["renderer: networkd<br/>生成 systemd-networkd 配置"]
    N --> B2["renderer: NetworkManager<br/>生成 NM 配置"]
    B1 --> D1[systemd-networkd]
    B2 --> D2[NetworkManager]
    D1 --> K[内核：接口 地址 路由]
    D2 --> K
```

图中：Netplan 本身**不是守护进程**，只是把 YAML 翻译成后端（networkd 或
NetworkManager）的配置，真正干活的是后端；后端再通过 netlink 调用内核。

## Netplan

配置在 `/etc/netplan/*.yaml`（按文件名顺序合并），**缩进敏感，不能用 Tab**。

### 静态地址

``` yaml
# /etc/netplan/01-static.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.10/24, "2001:db8::10/64"]
      routes:
        - to: default
          via: 192.168.1.1
        - to: 10.8.0.0/24
          via: 192.168.1.254
          metric: 200
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
        search: [example.com]
      mtu: 1500
```

### DHCP

``` yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: true
      dhcp6: false
      dhcp4-overrides: { use-dns: false, route-metric: 100 }
```

### 网桥、Bond、VLAN

``` yaml
network:
  version: 2
  ethernets: { eth1: {}, eth2: {} }
  bonds:
    bond0:
      interfaces: [eth1, eth2]
      parameters: { mode: 802.3ad, lacp-rate: fast, mii-monitor-interval: 100 }
  vlans:
    bond0.10: { id: 10, link: bond0, addresses: [192.168.10.2/24] }
  bridges:
    br0:
      interfaces: [bond0]
      addresses: [192.168.1.10/24]
      parameters: { stp: false, forward-delay: 0 }
```

### Wi-Fi

``` yaml
network:
  version: 2
  wifis:
    wlan0:
      dhcp4: true
      access-points:
        "MyWiFi": { password: "secret" }
```

### 常用命令

``` bash
sudo netplan generate                 # 生成后端配置（检查语法）
sudo netplan try                      # 应用并等待确认，120 秒内不确认自动回滚（远程改配置必用）
sudo netplan apply                    # 直接应用
sudo netplan get; sudo netplan status # 查看（较新版本）
sudo chmod 600 /etc/netplan/*.yaml    # 新版本要求权限不能太宽（含 Wi-Fi 密码）
ls /run/systemd/network/              # 生成的 networkd 配置位置
```

## systemd-networkd

直接使用 `.network`、`.netdev`、`.link` 文件，位于 `/etc/systemd/network/`。

| 文件类型       | 作用                                               |
| ---------- | ------------------------------------------------ |
| `.network` | 配置接口的 IP、路由、DNS、DHCP；按 `[Match]` 匹配接口            |
| `.netdev`  | **创建**虚拟设备：bridge、bond、vlan、vxlan、wireguard、veth |
| `.link`    | 配置链路层属性与命名：MAC、MTU、重命名、WoL（由 udev 处理）            |

表中两列：文件类型、作用。

``` ini
# /etc/systemd/network/10-eth0.network
[Match]
Name=eth0

[Network]
Address=192.168.1.10/24
Gateway=192.168.1.1
DNS=1.1.1.1
DNS=8.8.8.8
Domains=example.com

[Route]
Destination=10.8.0.0/24
Gateway=192.168.1.254
Metric=200
```

``` ini
# DHCP + 创建网桥
# /etc/systemd/network/20-br0.netdev
[NetDev]
Name=br0
Kind=bridge
# /etc/systemd/network/21-eth1-br0.network
[Match]
Name=eth1
[Network]
Bridge=br0
# /etc/systemd/network/22-br0.network
[Match]
Name=br0
[Network]
DHCP=yes
```

``` bash
sudo systemctl enable --now systemd-networkd systemd-resolved
sudo networkctl reload                # 重新加载配置
networkctl                            # 接口一览：状态 configured / degraded / no-carrier
networkctl status eth0                # 地址、网关、DNS、驱动、邻居
networkctl lldp                       # LLDP 邻居
journalctl -u systemd-networkd -f     # 日志
resolvectl status                     # 配合 systemd-resolved 的 DNS 状态
```

## NetworkManager（桌面常用）

``` bash
nmcli device status; nmcli connection show
nmcli connection add type ethernet ifname eth0 con-name office ipv4.method manual ipv4.addresses 192.168.1.10/24 ipv4.gateway 192.168.1.1 ipv4.dns 1.1.1.1
nmcli connection modify office +ipv4.routes "10.8.0.0/24 192.168.1.254"
nmcli connection up office
nmcli device wifi connect "SSID" password "xxx"
nmtui                                  # 文本界面
```

## 如何选择

| 场景                      | 推荐                                                 |
| ----------------------- | -------------------------------------------------- |
| Ubuntu Server / 云镜像     | Netplan（后端 networkd），云厂商 cloud-init 会生成 Netplan 配置 |
| 桌面 / 笔记本（Wi-Fi、VPN 常变化） | NetworkManager                                     |
| 容器宿主、最小化系统、复杂虚拟网络       | systemd-networkd                                   |
| RHEL / Rocky / Fedora   | NetworkManager（`nmcli`、keyfile）                    |
| Debian 传统               | `/etc/network/interfaces`（ifupdown）或 networkd      |

表中两列：场景、推荐。**同一个接口只能由一个管理器负责**，同时被 NetworkManager 和 networkd 管理会互相覆盖。

## 排错

``` bash
ip -br addr; ip route                            # 实际生效状态
sudo netplan --debug apply 2>&1 | tail -30       # 看翻译与应用过程
sudo journalctl -u systemd-networkd -u NetworkManager --since "10 min ago"
networkctl status --all | grep -E "State|Address|Gateway"
cloud-init status --long; cat /etc/cloud/cloud.cfg.d/*network*     # 云主机：cloud-init 可能重写 netplan
```

常见问题：

1.  **YAML 缩进或 Tab 错误**：`netplan generate` 报错；
2.  **改完不生效**：没有 `apply`，或被 cloud-init 覆盖（需 `network: {config:
    disabled}`）；
3.  **远程改网络失联**：用 `netplan try`；
4.  **接口名变了**：`eth0` → `ens3`，用 `match: {macaddress: ...}` + `set-name`；
5.  **DNS 不对**：`/etc/resolv.conf` 指向 `127.0.0.53`（systemd-resolved 存根），用
    `resolvectl` 查看真实上游；
6.  **双栈优先级**：`gai.conf` 调整。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)
  - [网桥 bridge 与
    veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)
  - [链路聚合 LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP)

## Reference

  - [Netplan Documentation](https://netplan.readthedocs.io/)
  - [systemd.network(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.network.html)
  - [NetworkManager Reference](https://networkmanager.dev/docs/)
