-----

| Title     | Network Cloud VPC SDN                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T15:06:35Z`                               |
| Updated @ | `2026-12-01T15:06:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/703) |

-----

# 云网络 VPC 与 SDN

公有云把物理网络**虚拟化**：每个租户拥有自己的**虚拟私有云（VPC）**，在里面自由规划
IP、子网、路由、防火墙，彼此隔离，却共用同一套物理网络。支撑这一切的技术是**叠加网络（Overlay）+
软件定义网络（SDN）**。理解它们，才能理解云上的路由表、安全组、对等连接、专线与容器网络。物理拓扑见 [Fat-Tree 与 Clos
拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)。

## VPC 是什么

**VPC**（Virtual Private Cloud）是云中逻辑隔离的私有网络，用户自己定义：

  - **CIDR 地址空间**（如 10.0.0.0/16），子网划分，见 [子网掩码与
    CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)；
  - **子网（Subnet）**：通常绑定到一个可用区（AZ），分**公有子网**（有到互联网网关的路由）与**私有子网**；
  - **路由表**：决定子网内流量的下一跳（本地、互联网网关、NAT 网关、对等连接、VPN / 专线网关、中转网关）；
  - **安全控制**：**安全组**（实例级、有状态、只允许规则）与**网络 ACL**（子网级、无状态、允许 / 拒绝规则）；
  - **网关与出口**。

<!-- end list -->

``` mermaid
flowchart TB
    I((互联网)) --- IGW[互联网网关 IGW]
    subgraph VPC["VPC 10.0.0.0/16"]
      IGW --- PUB["公有子网 10.0.1.0/24<br/>负载均衡、堡垒机、NAT 网关"]
      PUB --- NAT[NAT 网关]
      NAT --- PRI["私有子网 10.0.2.0/24<br/>应用服务器"]
      PRI --- DB["私有子网 10.0.3.0/24<br/>数据库（无公网路由）"]
    end
    VPC --- TGW["对等连接 / 中转网关 / VPN / 专线"]
    TGW --- OTHER["其他 VPC / 本地数据中心"]
```

图中：公有子网通过 IGW 与互联网互通；私有子网里的实例通过公有子网中的 **NAT
网关**出站访问互联网（只能主动出去）；数据库子网没有互联网路由。不同
VPC 或与本地数据中心互联，通过对等连接、中转网关、VPN 或专线。

### 常见组件

| 组件                                                            | 作用                                                                                        |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **互联网网关（IGW）**                                                | VPC 与公网互通，配合公网 IP / 弹性 IP                                                                 |
| **NAT 网关**                                                    | 让私有子网实例**主动**访问互联网，详见 [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)   |
| **安全组（Security Group）**                                       | 有状态的虚拟防火墙（实例 / 网卡级），默认拒绝入站；规则可引用其他安全组                                                     |
| **网络 ACL**                                                    | 子网边界的无状态过滤，规则有序号                                                                          |
| **弹性 IP / 弹性网卡（ENI）**                                         | 可迁移的公网 IP / 可挂载的网卡                                                                        |
| **VPC 对等连接（Peering）**                                         | 两个 VPC 私网互通，**地址不能重叠**，不可传递                                                               |
| **中转网关（Transit Gateway / CEN / Cloud Router）**                | 星型集中互联多个 VPC 与本地网络，可传递                                                                    |
| **VPN 网关 / 专线（Direct Connect / ExpressRoute / Interconnect）** | 与本地数据中心连接，见 [VPN 基础](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard) |
| **私有链接 / 端点（PrivateLink / Private Endpoint）**                 | 在 VPC 内通过私网地址访问云服务或他人服务，不出公网                                                              |
| **云负载均衡**                                                     | L4 / L7，见 [4 层与 7 层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)        |
| **云 DNS / 内网解析**                                              | VPC 内部域名解析，split-horizon                                                                  |

表中两列：组件、作用。

### 规划建议

  - **CIDR 不要重叠**（与其他 VPC、本地网络、容器网段）；预留足够空间（/16 或更大），云上 VPC 创建后调整困难；
  - 子网按**用途 × 可用区**划分（Web / 应用 / 数据 / 管理）；
  - 默认私有，最小暴露：只有负载均衡 / 堡垒机放在公有子网；
  - 出站用 NAT 网关，注意**每个 AZ 一个**（高可用与跨 AZ 流量费）；
  - 访问云服务（对象存储、数据库）用**端点**，避免走 NAT 产生成本与暴露面；
  - 安全组按**角色**分层（Web、App、DB），规则引用上游安全组而非 IP。

## 数据面：Overlay 怎么实现隔离

物理网络是共享的三层 Clos 网络（见 [Fat-Tree 与 Clos
拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)），租户
VPC 的地址可以**重叠**（A 租户 10.0.0.0/16，B 租户也是
10.0.0.0/16）。云通过\*\*叠加（Overlay）\*\*隧道实现：

``` mermaid
sequenceDiagram
    participant VM1 as 租户 VM1 10.0.0.5（主机 A）
    participant VS1 as 主机 A 虚拟交换机 (OVS / 智能网卡)
    participant U as 物理 Underlay 网络（三层路由）
    participant VS2 as 主机 B 虚拟交换机
    participant VM2 as 租户 VM2 10.0.0.9（主机 B）
    VM1->>VS1: 原始包 10.0.0.5 → 10.0.0.9
    VS1->>VS1: 查映射表：10.0.0.9 在主机 B（物理 IP 192.168.5.20），VNI=5001
    VS1->>U: 封装：外层 IP 192.168.1.10 → 192.168.5.20 + UDP + VXLAN(VNI 5001) + 原始包
    U->>VS2: 按外层 IP 路由到主机 B
    VS2->>VS2: 解封装，按 VNI 5001 找租户网络
    VS2->>VM2: 递交原始包
```

图中：虚拟交换机根据**控制平面下发的映射表**（虚拟 IP → 物理主机 / VTEP + 租户标识 VNI）把租户包封装进外层
UDP；物理网络只看见主机之间的普通 IP 包；对端解封装并按 \*\*VNI（Virtual Network
Identifier，24 位）\*\*送入对应租户网络，所以不同租户即使 IP 相同也不会混淆。

常见封装：

| 封装                   | 说明                                                      |
| -------------------- | ------------------------------------------------------- |
| **VXLAN**（RFC 7348）  | UDP 4789，24 位 VNI（约 1600 万租户），最普及                       |
| **Geneve**（RFC 8926） | 可扩展 TLV 选项，OVN / NSX 等采用                                |
| **GRE / NVGRE**      | 较早期                                                     |
| **自研协议**             | 如 AWS Nitro 的 VPC 数据面、阿里 VPC（VxLAN 变体）、Google Andromeda |

封装带来 **MTU 减小**（VXLAN 约 50 字节），要调整实例 MTU 或使用 Jumbo，见 [MTU 与 Jumbo
Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)。

## SDN：控制与转发分离

**SDN**（Software-Defined Networking，软件定义网络）的核心思想：

  - **数据平面**（转发）：交换机 / 虚拟交换机只负责按**流表**转发；
  - **控制平面**（决策）：**集中的控制器**掌握全局拓扑与策略，计算并**下发流表 / 配置**；
  - **开放的南向接口**（OpenFlow、P4Runtime、gNMI / NETCONF / gRPC）与**北向
    API**（REST / gRPC，供编排系统与用户调用）。

<!-- end list -->

``` mermaid
flowchart TB
    APP["应用 / 云管平台 (OpenStack、K8s、控制台 API)"] -- 北向 API --> CTL["SDN 控制器<br/>(拓扑、策略、地址映射、流表计算)"]
    CTL -- "南向：OpenFlow / OVSDB / gRPC / P4Runtime" --> SW1[虚拟交换机 OVS 主机 A]
    CTL --> SW2[虚拟交换机 OVS 主机 B]
    CTL --> HW[硬件交换机 / 智能网卡]
```

图中：用户通过云控制台或 API 创建 VPC、子网、安全组；管理平台把意图交给 SDN
控制器；控制器计算后通过南向协议把转发规则下发到各主机的虚拟交换机或网卡硬件；**转发路径上没有控制器，故障不影响已建立的流**。

对比传统网络：

| 维度    | 传统网络          | SDN / 云网络            |
| ----- | ------------- | -------------------- |
| 配置    | 逐设备 CLI       | 集中 API / 声明式，自动化     |
| 策略粒度  | VLAN / ACL，粗  | **每个虚拟网卡 / 每条流**     |
| 多租户   | VLAN（最多 4094） | VXLAN / Geneve（千万级）  |
| 变更速度  | 小时–天          | **秒级**               |
| 故障与迁移 | 依赖设备          | 虚拟机 / 容器迁移，IP / 策略跟随 |

表中三列：维度、传统网络、SDN / 云网络。

### 代表实现

  - **Open vSwitch (OVS) + OVN**（OpenStack Neutron、Kubernetes Kube-OVN
    的基础）：OVN 提供逻辑交换机 / 路由器 / ACL / NAT / LB，转换成 OVS 流表；
  - **VMware NSX**、**Cisco ACI**、**Juniper Contrail / Tungsten Fabric**；
  - **公有云自研**：AWS（Nitro + VPC 数据面）、GCP（Andromeda）、Azure（VFP /
    SmartNIC）、阿里云（飞天 + 神龙 + VPC）、腾讯云、华为云；
  - **Calico、Cilium、Antrea** 等 Kubernetes CNI 也含 SDN 概念，见 [容器网络
    CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)；
  - **EVPN-VXLAN**（BGP 作为控制平面，无集中控制器）：物理数据中心中实现多租户二三层叠加；
  - **数据面加速**：OVS-DPDK、OVS 硬件卸载（SmartNIC / DPU，见 [SmartNIC 与
    DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)）。

<!-- end list -->

``` bash
# OVS 基本操作
sudo ovs-vsctl show                                   # 网桥、端口、隧道（vxlan / geneve）
sudo ovs-vsctl add-br br-int && sudo ovs-vsctl add-port br-int vxlan0 -- set interface vxlan0 type=vxlan options:remote_ip=192.168.5.20 options:key=5001
sudo ovs-ofctl dump-flows br-int                      # OpenFlow 流表
sudo ovs-appctl dpctl/dump-flows                      # 数据面缓存流（megaflow）
sudo ovs-appctl ofproto/trace br-int in_port=2,tcp,nw_src=10.0.0.5,nw_dst=10.0.0.9,tp_dst=80     # 追踪某个包经过哪些规则
ovn-nbctl show; ovn-sbctl show                        # OVN 北向（逻辑）/ 南向（物理）数据库
```

## 云上排错思路

连通性问题自上而下逐层检查（"**路由 → 安全组 → ACL → 实例防火墙 → 应用**"）：

1.  **实例**：IP / 路由 / 本机防火墙 / 服务监听（`ss -ltnp`、`ip route`、`iptables -L`）；
2.  **安全组**：入站 / 出站规则是否放行端口与来源（有状态，回包自动放行）；
3.  **网络 ACL**：无状态，**回包也要放行**（临时端口范围）；
4.  **路由表**：目的网段是否指向正确的下一跳（IGW / NAT / 对等 / TGW）；对等连接需**双向**添加路由；
5.  **网关**：IGW 需要公网 IP；NAT 网关位于公有子网且路由正确；
6.  **DNS / 内网解析**；
7.  **MTU**：覆盖网络开销、PMTU，见
    [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)；
8.  **云提供的诊断工具**：VPC Flow Logs（记录 ACCEPT / REJECT 的五元组）、Reachability
    Analyzer / Network Analyzer、流量镜像。

<!-- end list -->

``` bash
curl -s http://169.254.169.254/latest/meta-data/                  # 实例元数据（AWS 风格；注意 SSRF 风险）
ip -br addr; ip route; sudo tcpdump -ni eth0 'host 10.0.3.5' -c 10
nc -zv 10.0.3.5 5432                                              # 能否到达数据库端口
traceroute -T -p 5432 -n 10.0.3.5
```

## 常见问题

1.  **VPC 对等不通**：地址重叠、缺少双向路由、安全组 / ACL 未放行对端网段、不支持传递路由；
2.  **私有子网不能上网**：缺 NAT 网关 / 路由，或 NAT 在私有子网里；
3.  **NAT 网关带宽 / 端口耗尽**：同一目的的连接数 \> 约 5.5 万，需要多个 EIP / 多 NAT，见
    [conntrack
    连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)；
4.  **跨 AZ / 公网流量费**：架构设计需关注；
5.  **MTU 导致大包卡住**：实例 MTU 与路径不一致；
6.  **安全组"全开放 0.0.0.0/0"**：高危，应限制来源、使用堡垒机 / 端点，见
    [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「11
高性能与数据中心网络」章节。

## 相关文章

  - [容器网络 CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)
  - [Fat-Tree 与 Clos
    拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)
  - [SR-IOV
    与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)

## Reference

  - [RFC 7348 - VXLAN](https://www.rfc-editor.org/rfc/rfc7348)
  - [RFC 8926 - Geneve](https://www.rfc-editor.org/rfc/rfc8926)
  - [OVN Architecture](https://www.ovn.org/en/architecture/)
  - [AWS VPC User
    Guide](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
  - [Google -
    Andromeda](https://research.google/pubs/andromeda-performance-isolation-and-velocity-at-scale-in-cloud-network-virtualization/)
