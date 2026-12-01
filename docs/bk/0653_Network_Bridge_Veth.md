-----

| Title     | Network Bridge Veth                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:17Z`                               |
| Updated @ | `2026-12-01T14:36:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/653) |

-----

# 网桥 bridge 与 veth

**Linux bridge**（网桥）是内核里的**软件二层交换机**；**veth**（virtual
Ethernet）是成对出现的虚拟网线，一端发出的帧从另一端收到。两者组合是**容器网络、虚拟机网络、网络命名空间实验**的基础：Docker
默认的 `docker0`、Kubernetes 的 CNI bridge 模式都是这个结构。

## 概念

``` mermaid
flowchart LR
    subgraph NS1[容器 / 命名空间 A]
      A["eth0 10.0.0.2"]
    end
    subgraph NS2[容器 / 命名空间 B]
      B["eth0 10.0.0.3"]
    end
    subgraph HOST[宿主机]
      VA[vethA] --- BR["br0 网桥<br/>10.0.0.1/24"]
      VB[vethB] --- BR
      BR --- E["物理网卡 eth1（可选）"]
    end
    A <-.-> VA
    B <-.-> VB
```

图中：每个命名空间通过一对 veth 连到宿主机；veth 的宿主侧端点接入网桥 `br0`；网桥像交换机一样学习 MAC 并转发，使 A、B
可以互通；`br0` 自己也可有 IP 作为网关；物理网卡接入网桥后，容器可以直接出现在物理网络里。

  - **veth pair**：一端放入容器命名空间（作为容器的 `eth0`），另一端留在宿主机并加入网桥；
  - **bridge**：学习 MAC，转发 / 泛洪（见 [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)），支持
    STP、VLAN 过滤、组播 Snooping；
  - 网桥自身对宿主机来说也是一个网络接口，可以配置 IP。

## 动手：搭一个两节点网络

``` bash
# 创建网桥并配置地址
sudo ip link add br0 type bridge
sudo ip addr add 10.0.0.1/24 dev br0
sudo ip link set br0 up
# 创建两个命名空间
sudo ip netns add ns1; sudo ip netns add ns2
# 为每个命名空间创建 veth 对：一端进 ns，另一端接 br0
for i in 1 2; do
  sudo ip link add veth$i type veth peer name eth0-ns$i
  sudo ip link set eth0-ns$i netns ns$i
  sudo ip link set veth$i master br0
  sudo ip link set veth$i up
  sudo ip -n ns$i addr add 10.0.0.$((i+1))/24 dev eth0-ns$i
  sudo ip -n ns$i link set eth0-ns$i up
  sudo ip -n ns$i link set lo up
  sudo ip -n ns$i route add default via 10.0.0.1
done
# 验证
sudo ip netns exec ns1 ping -c2 10.0.0.3          # ns1 → ns2（经 br0 二层转发）
sudo ip netns exec ns1 ping -c2 10.0.0.1          # ns1 → 网关
# 出外网：开启转发和 NAT
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.0.0.0/24 ! -o br0 -j MASQUERADE
sudo ip netns exec ns1 ping -c2 8.8.8.8
# 观察
bridge link; bridge fdb show br br0
sudo ip netns exec ns1 ip addr
# 清理
sudo ip netns del ns1; sudo ip netns del ns2; sudo ip link del br0
```

如果启用了 `br_netfilter`，网桥上的二层流量也会经过
iptables（`net.bridge.bridge-nf-call-iptables`），Docker/Kubernetes
依赖这一行为；这也是网桥内部流量被防火墙规则意外阻断的常见原因。

## 常用命令

``` bash
ip link add br0 type bridge [stp_state 1] [vlan_filtering 1]
ip link set eth1 master br0              # 把接口加入网桥（eth1 的 IP 要移到 br0 上）
ip link set eth1 nomaster                # 从网桥移除
bridge link show                         # 端口状态：forwarding / blocking、cost
bridge fdb show br br0                   # MAC 转发表
bridge vlan show                         # VLAN 过滤配置
bridge monitor                           # 实时监控变化
ip -d link show br0                      # 详细属性：ageing_time、stp_state、forward_delay
brctl show                               # 旧工具 bridge-utils
ip -s link show br0
```

### 把物理网卡桥接给虚拟机

``` bash
# 桥接模式：VM 的网卡与物理网卡在同一二层网络，拥有同网段 IP
sudo ip link add br0 type bridge
sudo ip link set eth0 master br0
sudo ip addr flush dev eth0
sudo dhclient br0                         # IP 现在在 br0 上
# QEMU/KVM：-netdev bridge,id=n0,br=br0 -device virtio-net-pci,netdev=n0；libvirt：<interface type='bridge'><source bridge='br0'/></interface>
```

注意：**无线网卡一般不能直接桥接**（Wi-Fi 要求每帧源 MAC 为已认证的站点），需要用 NAT、ProxyARP 或 4addr
模式。

## veth 的细节

``` bash
ip link add v0 type veth peer name v1
ip -d link show v0                       # 查看对端：link-netns / peer
ethtool -S v0                            # 对端 ifindex：peer_ifindex
ethtool -K v0 tx off                     # 排查校验和卸载造成的抓包异常
```

  - veth 是**点对点**的，不学习 MAC，两端都是普通接口，可配置 IP、路由、抓包；
  - 吞吐受 CPU 限制（走软件栈，非硬件）；小包场景开销明显，高性能容器网络会用 macvlan / ipvlan / SR-IOV /
    eBPF 绕过网桥；
  - 容器里 `cat /sys/class/net/eth0/iflink` 与宿主机上 `ip link` 的 ifindex
    对应，可用来找出某个容器对应的宿主侧 veth：

<!-- end list -->

``` bash
# 找到某个容器对应的宿主 veth
PID=$(docker inspect -f '{{.State.Pid}}' mycontainer)
IDX=$(sudo nsenter -t $PID -n cat /sys/class/net/eth0/iflink)
ip -o link | awk -F': ' -v i=$IDX '$1==i {print $2}'
```

## Bridge 与 macvlan / ipvlan 对比

| 方式            | 容器的 MAC / IP         | 容器间通信      | 与宿主机通信                    | 适用                 |
| ------------- | -------------------- | ---------- | ------------------------- | ------------------ |
| bridge + veth | 容器独立 MAC / IP        | 经网桥        | 经网桥 / 网关                  | 通用，Docker 默认       |
| macvlan       | 每个容器独立 MAC，直接出现在物理网络 | 同一父接口下的可互通 | **默认不通**（需建立 macvlan 子接口） | 容器需要"像物理机一样"出现在局域网 |
| ipvlan（L2/L3） | 共享父接口 MAC，独立 IP      | 同上         | 同上                        | 交换机限制 MAC 数量时      |
| host 网络       | 与宿主机共享网络栈            | —          | 直接                        | 高性能，缺少隔离           |

表中五列：方式、容器的 MAC / IP、容器间通信、与宿主机通信、适用。

## 常见问题

1.  **加入网桥后宿主机失联**：物理接口的 IP 要迁到网桥接口上；远程操作务必有带外访问或自动回滚；
2.  **容器互通但访问不了外网**：缺少 `ip_forward` 或 MASQUERADE；FORWARD 链默认 DROP（Docker
    会改写）；
3.  **ARP 或广播异常**：网桥有环路，开启 STP 或排查重复连接，见 [生成树
    STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)；
4.  **MTU 不一致**：veth、网桥与物理口 MTU 要一致（叠加网络减小）；
5.  **iptables 影响二层**：`bridge-nf-call-iptables`；
6.  **VLAN**：给网桥启用 `vlan_filtering`，每个端口设置 PVID，见
    [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [交换机与 MAC
    地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
  - [虚拟网卡 TUN
    TAP](https://junxnone.github.io/xwiki/#/0654_Network_TUN_TAP)
  - [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)
  - [容器网络 CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)

## Reference

  - [Linux Bridge
    documentation](https://www.kernel.org/doc/html/latest/networking/bridge.html)
  - [veth(4) - Linux manual
    page](https://man7.org/linux/man-pages/man4/veth.4.html)
  - [Linux virtual interfaces (Red
    Hat)](https://developers.redhat.com/blog/2018/10/22/introduction-to-linux-interfaces-for-virtual-networking)
