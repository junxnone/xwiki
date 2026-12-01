-----

| Title     | Network RoadMap                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T05:58:07Z`                               |
| Updated @ | `2026-12-01T15:15:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/569) |

-----

# 网络 RoadMap

> 网络专题路线：从**分层模型与基础协议**，到**传输层、应用层、安全**，再到 **Linux
> 网络工具与内核网络栈**、**代理与隧道**、**高性能网络**。各条目都链接到对应文章；后续新增的网络系列文章也放在这里，新增未成文的规划条目用
> `[ ]` 标记（标题以 `Network` 开头）。

## 1 基础与分层

  - 总览
      - [x] [网络分层模型 OSI 与
        TCP/IP](https://junxnone.github.io/xwiki/#/0598_Network_OSI_TCPIP_Model)
      - [x]
        [数据封装与解封装](https://junxnone.github.io/xwiki/#/0599_Network_Encapsulation)
      - [x]
        [网络术语与单位速查](https://junxnone.github.io/xwiki/#/0600_Network_Terms_Units)
      - [x] [带宽 延迟 丢包
        抖动](https://junxnone.github.io/xwiki/#/0601_Network_Performance_Metrics)
      - [x]
        [网络学习路径与工具清单](https://junxnone.github.io/xwiki/#/0602_Network_Learning_Path)
  - 地址与命名
      - [x] [MAC 地址与 IP
        地址](https://junxnone.github.io/xwiki/#/0603_Network_MAC_IP_Address)
      - [x] [子网掩码与
        CIDR](https://junxnone.github.io/xwiki/#/0604_Network_Subnet_CIDR)
      - [x] [IPv4 与
        IPv6](https://junxnone.github.io/xwiki/#/0605_Network_IPv4_IPv6)
      - [x]
        [私有地址与公网地址](https://junxnone.github.io/xwiki/#/0606_Network_Private_Public_Address)
      - [x]
        [端口与套接字地址](https://junxnone.github.io/xwiki/#/0607_Network_Port_Socket_Address)

## 2 链路层与局域网

  - 以太网
      - [x]
        [以太网帧格式](https://junxnone.github.io/xwiki/#/0608_Network_Ethernet_Frame)
      - [x] [交换机与 MAC
        地址表](https://junxnone.github.io/xwiki/#/0609_Network_Switch_MAC_Table)
      - [x] [VLAN](https://junxnone.github.io/xwiki/#/0610_Network_VLAN)
      - [x] [生成树
        STP](https://junxnone.github.io/xwiki/#/0611_Network_STP)
      - [x] [链路聚合
        LACP](https://junxnone.github.io/xwiki/#/0612_Network_LACP)
      - [x] [MTU 与 Jumbo
        Frame](https://junxnone.github.io/xwiki/#/0613_Network_MTU_Jumbo)
  - 地址解析
      - [x] [ARP
        协议](https://junxnone.github.io/xwiki/#/0614_Network_ARP)
      - [x] [NDP
        与邻居发现](https://junxnone.github.io/xwiki/#/0615_Network_NDP)
      - [x] [广播 组播
        单播](https://junxnone.github.io/xwiki/#/0616_Network_Cast_Types)
  - 无线与接入
      - [x] [WiFi
        基础与标准](https://junxnone.github.io/xwiki/#/0617_Network_WiFi_Basics)
      - [x] [WiFi
        信道与漫游](https://junxnone.github.io/xwiki/#/0618_Network_WiFi_Channel_Roaming)
      - [x]
        [蓝牙网络](https://junxnone.github.io/xwiki/#/0619_Network_Bluetooth)
      - [x] [以太网供电
        PoE](https://junxnone.github.io/xwiki/#/0620_Network_PoE)

## 3 网络层

  - IP 协议
      - [x] [IPv4
        报头](https://junxnone.github.io/xwiki/#/0586_Network_IPv4_Header)
      - [x] [IPv6
        报头与扩展头](https://junxnone.github.io/xwiki/#/0587_Network_IPv6_Header)
      - [x]
        [分片与重组](https://junxnone.github.io/xwiki/#/0588_Network_IP_Fragmentation)
      - [x] [ICMP 与 ping
        traceroute](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)
  - 路由
      - [x]
        [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
      - [x]
        [静态路由与默认网关](https://junxnone.github.io/xwiki/#/0591_Network_Static_Route)
      - [x] [RIP
        OSPF](https://junxnone.github.io/xwiki/#/0592_Network_RIP_OSPF)
      - [x] [BGP
        基础](https://junxnone.github.io/xwiki/#/0593_Network_BGP)
      - [x]
        [策略路由](https://junxnone.github.io/xwiki/#/0594_Network_Policy_Routing)
  - 地址转换与过滤
      - [x]
        [NAT](https://junxnone.github.io/linux/#/0272_Tools_Networks_NAT)
      - [x]
        [防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)
      - [x] [iptables 与
        nftables](https://junxnone.github.io/xwiki/#/0595_Network_iptables_nftables)
      - [x] [DHCP](https://junxnone.github.io/xwiki/#/0596_Network_DHCP)
      - [x] [NAT 穿透 STUN TURN
        ICE](https://junxnone.github.io/xwiki/#/0597_Network_NAT_Traversal)

## 4 传输层

  - TCP
      - [x] [TCP
        报文格式](https://junxnone.github.io/xwiki/#/0570_Network_TCP_Header)
      - [x]
        [三次握手与四次挥手](https://junxnone.github.io/xwiki/#/0571_Network_TCP_Handshake)
      - [x] [TCP 状态机与
        TIME\_WAIT](https://junxnone.github.io/xwiki/#/0572_Network_TCP_State)
      - [x] [可靠传输
        序号与确认](https://junxnone.github.io/xwiki/#/0573_Network_TCP_Reliable)
      - [x]
        [滑动窗口与流量控制](https://junxnone.github.io/xwiki/#/0574_Network_TCP_Window)
      - [x] [拥塞控制 Reno Cubic
        BBR](https://junxnone.github.io/xwiki/#/0575_Network_TCP_Congestion)
      - [x] [重传 快速重传
        SACK](https://junxnone.github.io/xwiki/#/0576_Network_TCP_Retransmission)
      - [x] [Nagle
        与延迟确认](https://junxnone.github.io/xwiki/#/0577_Network_TCP_Nagle)
      - [x] [TCP
        Keepalive](https://junxnone.github.io/xwiki/#/0578_Network_TCP_Keepalive)
      - [x] [TCP
        参数调优](https://junxnone.github.io/xwiki/#/0579_Network_TCP_Tuning)
      - [x] [TCP
        常见故障排查](https://junxnone.github.io/xwiki/#/0580_Network_TCP_Troubleshooting)
  - UDP 与新协议
      - [x] [UDP
        协议](https://junxnone.github.io/xwiki/#/0581_Network_UDP)
      - [x] [QUIC
        协议](https://junxnone.github.io/xwiki/#/0582_Network_QUIC)
      - [x] [SCTP](https://junxnone.github.io/xwiki/#/0583_Network_SCTP)
      - [x] [可靠 UDP 与
        KCP](https://junxnone.github.io/xwiki/#/0584_Network_ReliableUDP_KCP)
      - [x] [组播与
        IGMP](https://junxnone.github.io/xwiki/#/0585_Network_Multicast_IGMP)

## 5 应用层协议

  - Web
      - [x]
        [HTTP/1.1](https://junxnone.github.io/xwiki/#/0621_Network_HTTP1)
      - [x]
        [HTTP/2](https://junxnone.github.io/xwiki/#/0622_Network_HTTP2)
      - [x]
        [HTTP/3](https://junxnone.github.io/xwiki/#/0623_Network_HTTP3)
      - [x] [HTTP 方法 状态码
        报头](https://junxnone.github.io/xwiki/#/0624_Network_HTTP_Methods_Status)
      - [x] [Cookie 与
        Session](https://junxnone.github.io/xwiki/#/0625_Network_Cookie_Session)
      - [x] [缓存与
        CDN](https://junxnone.github.io/xwiki/#/0626_Network_Cache_CDN)
      - [x] [REST 与 API
        设计](https://junxnone.github.io/xwiki/#/0627_Network_REST_API)
      - [x] [CORS](https://junxnone.github.io/xwiki/#/0628_Network_CORS)
  - 实时通信
      - [x]
        [WebSocket](https://junxnone.github.io/xwiki/#/0629_Network_WebSocket)
      - [x] [Server-Sent
        Events](https://junxnone.github.io/xwiki/#/0630_Network_SSE)
      - [x] [gRPC 与
        Protobuf](https://junxnone.github.io/xwiki/#/0631_Network_gRPC_Protobuf)
      - [x] [MQTT](https://junxnone.github.io/xwiki/#/0632_Network_MQTT)
      - [x]
        [WebRTC](https://junxnone.github.io/xwiki/#/0633_Network_WebRTC)
  - 名称与配置
      - [x]
        [DNS](https://junxnone.github.io/linux/#/0269_Tools_Networks_DNS)
      - [x]
        [hosts](https://junxnone.github.io/linux/#/0270_Tools_Networks_hosts)
      - [x] [DNS
        解析流程与记录类型](https://junxnone.github.io/xwiki/#/0634_Network_DNS_Resolution)
      - [x] [DoH 与
        DoT](https://junxnone.github.io/xwiki/#/0635_Network_DoH_DoT)
      - [x] [NTP
        时间同步](https://junxnone.github.io/xwiki/#/0636_Network_NTP)
  - 文件与远程
      - [x] [SSH
        概览](https://junxnone.github.io/linux/#/0011_Tools_Remote_ssh)
      - [x] [SSH
        Key](https://junxnone.github.io/linux/#/0188_Tools_Remote_ssh_Key)
      - [x] [SSH
        配置](https://junxnone.github.io/linux/#/0235_Tools_Remote_ssh_Config)
      - [x] [SSH
        转发](https://junxnone.github.io/linux/#/0236_Tools_Remote_ssh_Forward)
      - [x]
        [sftp](https://junxnone.github.io/linux/#/0239_Tools_Remote_sftp)
      - [x] [FTP SMB
        NFS](https://junxnone.github.io/xwiki/#/0637_Network_FTP_SMB_NFS)
      - [x] [SMTP IMAP
        邮件协议](https://junxnone.github.io/xwiki/#/0638_Network_Mail_SMTP_IMAP)

## 6 网络安全与加密

  - 加密基础
      - [x]
        [对称加密与非对称加密](https://junxnone.github.io/xwiki/#/0639_Network_Crypto_Basics)
      - [x]
        [哈希与数字签名](https://junxnone.github.io/xwiki/#/0640_Network_Hash_Signature)
      - [x] [数字证书与
        PKI](https://junxnone.github.io/xwiki/#/0641_Network_Certificate_PKI)
      - [x]
        [证书链与根证书](https://junxnone.github.io/xwiki/#/0642_Network_Cert_Chain)
  - TLS
      - [x]
        [TLS](https://junxnone.github.io/linux/#/0161_Tools_Networks_Proxy_Security_TLS)
      - [x] [TLS
        握手过程](https://junxnone.github.io/xwiki/#/0643_Network_TLS_Handshake)
      - [x]
        [TLS 1.3](https://junxnone.github.io/xwiki/#/0644_Network_TLS13)
      - [x] [HTTPS
        与证书部署](https://junxnone.github.io/xwiki/#/0645_Network_HTTPS_Deploy)
      - [x] [mTLS
        双向认证](https://junxnone.github.io/xwiki/#/0646_Network_mTLS)
  - 防护
      - [x] [常见网络攻击 DDoS
        中间人](https://junxnone.github.io/xwiki/#/0647_Network_Attacks_DDoS_MITM)
      - [x]
        [防火墙与访问控制设计](https://junxnone.github.io/xwiki/#/0648_Network_Access_Control_Design)
      - [x] [VPN 基础 IPsec
        WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)
      - [x] [Zero
        Trust](https://junxnone.github.io/xwiki/#/0650_Network_Zero_Trust)
      - [x]
        [抓包分析可疑流量](https://junxnone.github.io/xwiki/#/0651_Network_Suspicious_Traffic)

## 7 Linux 网络工具

  - 配置
      - [x] [Networks
        总览](https://junxnone.github.io/linux/#/0060_Tools_Networks)
      - [x]
        [ip](https://junxnone.github.io/linux/#/0190_Tools_Networks_ip)
      - [x]
        [NetworkManager](https://junxnone.github.io/linux/#/0268_Tools_Networks_NetworkManager)
      - [x]
        [端口](https://junxnone.github.io/linux/#/0056_Tools_Networks_Port)
      - [x] [netplan 与
        systemd-networkd](https://junxnone.github.io/xwiki/#/0652_Network_Netplan_Networkd)
      - [x] [网桥 bridge 与
        veth](https://junxnone.github.io/xwiki/#/0653_Network_Bridge_Veth)
      - [x] [虚拟网卡 TUN
        TAP](https://junxnone.github.io/xwiki/#/0654_Network_TUN_TAP)
  - 查看与排查
      - [x]
        [ss](https://junxnone.github.io/linux/#/0266_Tools_Networks_ss)
      - [x] [ss
        详解](https://junxnone.github.io/linux/#/0328_Tools_Networks_ss_Detail)
      - [x]
        [ping](https://junxnone.github.io/linux/#/0267_Tools_Networks_ping)
      - [x] [traceroute 与
        mtr](https://junxnone.github.io/xwiki/#/0655_Network_Traceroute_MTR)
      - [x] [curl 与
        wget](https://junxnone.github.io/xwiki/#/0656_Network_Curl_Wget)
      - [x] [nc 与
        socat](https://junxnone.github.io/xwiki/#/0657_Network_Nc_Socat)
      - [x] [nmap
        端口扫描](https://junxnone.github.io/xwiki/#/0658_Network_Nmap)
      - [x] [dig 与
        nslookup](https://junxnone.github.io/xwiki/#/0659_Network_Dig_Nslookup)
  - 抓包
      - [x]
        [tcpdump](https://junxnone.github.io/linux/#/0273_Tools_Networks_tcpdump)
      - [x] [tcpdump
        排错](https://junxnone.github.io/linux/#/0331_Tools_Networks_tcpdump_Troubleshooting)
      - [x]
        [Wireshark](https://junxnone.github.io/linux/#/0274_Tools_Networks_Wireshark)
      - [x] [BPF
        过滤表达式](https://junxnone.github.io/xwiki/#/0660_Network_BPF_Filter)
      - [x] [解读抓包
        握手与重传](https://junxnone.github.io/xwiki/#/0661_Network_Capture_Reading)
      - [x] [TLS
        抓包与解密](https://junxnone.github.io/xwiki/#/0662_Network_TLS_Decrypt)
  - 性能
      - [x]
        [iperf](https://junxnone.github.io/linux/#/0330_Tools_Networks_iperf)
      - [x] [sar
        网络指标](https://junxnone.github.io/linux/#/0329_Tools_Networks_sar_Network)
      - [x]
        [网络性能工具](https://junxnone.github.io/linux/#/0106_Tools_Networks_PerformanceTools)
      - [x]
        [带宽与时延测量方法](https://junxnone.github.io/xwiki/#/0663_Network_Bandwidth_Latency_Measure)
      - [x]
        [丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)
      - [x] [网络流量监控 iftop
        nethogs](https://junxnone.github.io/xwiki/#/0665_Network_Traffic_Monitor)

## 8 内核网络栈

  - 收发路径
      - [x]
        [SKB](https://junxnone.github.io/linux/#/0398_Linux_Kernel_Network_SKB)
      - [x]
        [Socket](https://junxnone.github.io/linux/#/0399_Linux_Kernel_Network_Socket)
      - [x]
        [NAPI](https://junxnone.github.io/linux/#/0403_Linux_Kernel_Network_NAPI)
      - [x]
        [netfilter](https://junxnone.github.io/linux/#/0400_Linux_Kernel_Network_netfilter)
      - [x]
        [网卡中断与软中断](https://junxnone.github.io/xwiki/#/0666_Network_IRQ_SoftIRQ)
      - [x]
        [一个包的接收与发送路径](https://junxnone.github.io/xwiki/#/0667_Network_Packet_Path)
  - IO 模型
      - [x]
        [epoll](https://junxnone.github.io/linux/#/0401_Linux_Kernel_Network_epoll)
      - [x]
        [io\_uring](https://junxnone.github.io/linux/#/0402_Linux_Kernel_Network_iouring)
      - [x] [阻塞 非阻塞
        多路复用](https://junxnone.github.io/xwiki/#/0668_Network_IO_Models)
      - [x] [Reactor 与
        Proactor](https://junxnone.github.io/xwiki/#/0669_Network_Reactor_Proactor)
  - 内核参数
      - [x] [sysctl
        网络参数](https://junxnone.github.io/xwiki/#/0670_Network_Sysctl)
      - [x] [连接队列
        backlog](https://junxnone.github.io/xwiki/#/0671_Network_Backlog)
      - [x]
        [缓冲区与窗口大小](https://junxnone.github.io/xwiki/#/0672_Network_Buffers)
      - [x] [conntrack
        连接跟踪](https://junxnone.github.io/xwiki/#/0673_Network_Conntrack)
      - [x] [eBPF 与 XDP
        网络](https://junxnone.github.io/xwiki/#/0674_Network_eBPF_XDP)

## 9 代理与隧道

  - 总览
      - [x]
        [代理总览](https://junxnone.github.io/linux/#/0080_Tools_Networks_Proxy)
      - [x]
        [协议总览](https://junxnone.github.io/linux/#/0182_Tools_Networks_Proxy_Protocol)
      - [x]
        [传输总览](https://junxnone.github.io/linux/#/0181_Tools_Networks_Proxy_Transport)
      - [x]
        [代理对比](https://junxnone.github.io/linux/#/0180_Tools_Networks_Proxy_Comparison)
  - 协议
      - [x]
        [VMess](https://junxnone.github.io/linux/#/0142_Tools_Networks_Proxy_Protocol_VMess)
      - [x]
        [VLESS](https://junxnone.github.io/linux/#/0143_Tools_Networks_Proxy_Protocol_VLESS)
      - [x]
        [Shadowsocks](https://junxnone.github.io/linux/#/0144_Tools_Networks_Proxy_Protocol_Shadowsocks)
      - [x]
        [Trojan](https://junxnone.github.io/linux/#/0145_Tools_Networks_Proxy_Protocol_Trojan)
      - [x]
        [Socks](https://junxnone.github.io/linux/#/0146_Tools_Networks_Proxy_Protocol_Socks)
      - [x] [HTTP
        代理](https://junxnone.github.io/linux/#/0147_Tools_Networks_Proxy_Protocol_HTTP)
      - [x]
        [WireGuard](https://junxnone.github.io/linux/#/0152_Tools_Networks_Proxy_Protocol_WireGuard)
  - 传输与安全
      - [x]
        [TCP](https://junxnone.github.io/linux/#/0154_Tools_Networks_Proxy_Transport_TCP)
      - [x]
        [WebSocket](https://junxnone.github.io/linux/#/0155_Tools_Networks_Proxy_Transport_WebSocket)
      - [x]
        [HTTP/2](https://junxnone.github.io/linux/#/0156_Tools_Networks_Proxy_Transport_HTTP2)
      - [x]
        [gRPC](https://junxnone.github.io/linux/#/0157_Tools_Networks_Proxy_Transport_gRPC)
      - [x]
        [mKCP](https://junxnone.github.io/linux/#/0158_Tools_Networks_Proxy_Transport_mKCP)
      - [x]
        [QUIC](https://junxnone.github.io/linux/#/0159_Tools_Networks_Proxy_Transport_QUIC)
      - [x]
        [XTLS](https://junxnone.github.io/linux/#/0162_Tools_Networks_Proxy_Security_XTLS)
      - [x]
        [Reality](https://junxnone.github.io/linux/#/0163_Tools_Networks_Proxy_Security_Reality)
  - 软件
      - [x]
        [V2Ray](https://junxnone.github.io/linux/#/0066_Tools_Networks_Proxy_V2Ray)
      - [x]
        [Xray](https://junxnone.github.io/linux/#/0175_Tools_Networks_Proxy_Xray)
      - [x]
        [sing-box](https://junxnone.github.io/linux/#/0176_Tools_Networks_Proxy_sing_box)
      - [x]
        [Clash](https://junxnone.github.io/linux/#/0177_Tools_Networks_Proxy_Clash)
      - [x]
        [Hysteria](https://junxnone.github.io/linux/#/0178_Tools_Networks_Proxy_Hysteria)
      - [x]
        [TUIC](https://junxnone.github.io/linux/#/0179_Tools_Networks_Proxy_TUIC)
      - [x]
        [Squid](https://junxnone.github.io/linux/#/0141_Tools_Networks_Proxy_Squid)
      - [x]
        [Privoxy](https://junxnone.github.io/linux/#/0139_Tools_Networks_Proxy_Privoxy)
      - [x]
        [proxychains](https://junxnone.github.io/linux/#/0140_Tools_Networks_Proxy_proxychains)
  - V2Ray 配置
      - [x]
        [路由](https://junxnone.github.io/linux/#/0164_Tools_Networks_Proxy_V2Ray_Routing)
      - [x] [DNS
        配置](https://junxnone.github.io/linux/#/0165_Tools_Networks_Proxy_V2Ray_DNS)
      - [x]
        [透明代理](https://junxnone.github.io/linux/#/0170_Tools_Networks_Proxy_V2Ray_Transparent)
      - [x]
        [排错](https://junxnone.github.io/linux/#/0174_Tools_Networks_Proxy_V2Ray_Troubleshooting)
  - 通用隧道
      - [x] [SSH
        隧道与端口转发](https://junxnone.github.io/xwiki/#/0675_Network_SSH_Tunnel)
      - [x] [反向代理
        Nginx](https://junxnone.github.io/xwiki/#/0676_Network_Nginx_Reverse_Proxy)
      - [x]
        [内网穿透](https://junxnone.github.io/xwiki/#/0677_Network_Intranet_Penetration)
      - [x] [VPN
        选型](https://junxnone.github.io/xwiki/#/0678_Network_VPN_Selection)

## 10 Socket 编程

  - 基础
      - [x] [Socket](/0109_Programing_Socket)
      - [x] [Socket 函数](/0110_Programing_Socket_Function)
      - [x] [TCP
        客户端与服务端示例](https://junxnone.github.io/xwiki/#/0679_Network_Socket_TCP_Example)
      - [x] [UDP
        收发示例](https://junxnone.github.io/xwiki/#/0680_Network_Socket_UDP_Example)
      - [x]
        [字节序与协议封包](https://junxnone.github.io/xwiki/#/0681_Network_Byte_Order_Framing)
      - [x]
        [粘包与拆包](https://junxnone.github.io/xwiki/#/0682_Network_Sticky_Packet)
  - 并发模型
      - [x] [多进程
        多线程服务器](https://junxnone.github.io/xwiki/#/0683_Network_Process_Thread_Server)
      - [x] [select poll
        epoll](https://junxnone.github.io/xwiki/#/0684_Network_Select_Poll_Epoll)
      - [x] [Reactor
        模型](https://junxnone.github.io/xwiki/#/0685_Network_Reactor_Pattern)
      - [x] [异步 IO
        框架](https://junxnone.github.io/xwiki/#/0686_Network_Async_IO_Framework)
      - [x]
        [连接池与心跳](https://junxnone.github.io/xwiki/#/0687_Network_Connection_Pool_Heartbeat)
  - 库与框架
      - [x] [libuv 与
        asio](https://junxnone.github.io/xwiki/#/0688_Network_Libuv_Asio)
      - [x] [Python socket 与
        asyncio](https://junxnone.github.io/xwiki/#/0689_Network_Python_Socket_Asyncio)
      - [x] [Go net
        包](https://junxnone.github.io/xwiki/#/0690_Network_Go_Net)
      - [x] [HTTP
        客户端库](https://junxnone.github.io/xwiki/#/0691_Network_HTTP_Client)
      - [x] [序列化 JSON
        Protobuf](https://junxnone.github.io/xwiki/#/0692_Network_Serialization)

## 11 高性能与数据中心网络

  - 网卡与卸载
      - [x] [网卡 NIC](/0442_Hardware_Network_NIC)
      - [x] [网卡中断合并与
        RSS](https://junxnone.github.io/xwiki/#/0693_Network_NIC_Coalescing_RSS)
      - [x] [TSO GSO
        GRO](https://junxnone.github.io/xwiki/#/0694_Network_TSO_GSO_GRO)
      - [x] [SR-IOV
        与虚拟网卡](https://junxnone.github.io/xwiki/#/0695_Network_SRIOV)
  - 旁路与加速
      - [x] [RDMA 与 InfiniBand](/0443_Hardware_Network_RDMA)
      - [x] [DPDK](https://junxnone.github.io/xwiki/#/0696_Network_DPDK)
      - [x] [XDP 与
        AF\_XDP](https://junxnone.github.io/xwiki/#/0697_Network_XDP_AF_XDP)
      - [x] [SmartNIC 与
        DPU](https://junxnone.github.io/xwiki/#/0698_Network_SmartNIC_DPU)
  - 数据中心
      - [x] [Fat-Tree 与 Clos
        拓扑](https://junxnone.github.io/xwiki/#/0699_Network_Fat_Tree_Clos)
      - [x] [ECMP
        与负载均衡](https://junxnone.github.io/xwiki/#/0700_Network_ECMP_LB)
      - [x] [4 层与 7
        层负载均衡](https://junxnone.github.io/xwiki/#/0701_Network_L4_L7_LB)
      - [x] [LVS Nginx
        HAProxy](https://junxnone.github.io/xwiki/#/0702_Network_LVS_Nginx_HAProxy)
      - [x] [云网络 VPC 与
        SDN](https://junxnone.github.io/xwiki/#/0703_Network_Cloud_VPC_SDN)
      - [x] [容器网络
        CNI](https://junxnone.github.io/xwiki/#/0704_Network_CNI)
      - [x]
        [服务网格](https://junxnone.github.io/xwiki/#/0705_Network_Service_Mesh)
      - [x] [PTP
        与精确时钟](https://junxnone.github.io/xwiki/#/0706_Network_PTP)
      - [x]
        [网络遥测](https://junxnone.github.io/xwiki/#/0707_Network_Telemetry)

## 12 实时与流媒体

  - 协议
      - [x] [RTP 与
        RTCP](https://junxnone.github.io/xwiki/#/0708_Network_RTP_RTCP)
      - [x] [RTSP](https://junxnone.github.io/xwiki/#/0709_Network_RTSP)
      - [x] [RTMP](https://junxnone.github.io/xwiki/#/0710_Network_RTMP)
      - [x] [HLS 与
        DASH](https://junxnone.github.io/xwiki/#/0711_Network_HLS_DASH)
      - [x] [WebRTC
        信令与媒体](https://junxnone.github.io/xwiki/#/0712_Network_WebRTC_Signaling_Media)
  - 质量
      - [x]
        [视频流延迟分析](https://junxnone.github.io/xwiki/#/0713_Network_Video_Latency)
      - [x] [丢包恢复 FEC
        NACK](https://junxnone.github.io/xwiki/#/0714_Network_FEC_NACK)
      - [x] [拥塞控制
        GCC](https://junxnone.github.io/xwiki/#/0715_Network_GCC)
      - [x]
        [抖动缓冲](https://junxnone.github.io/xwiki/#/0716_Network_Jitter_Buffer)

## 13 相关 RoadMap

  - 相关路线
      - [x] [Linux
        RoadMap](https://junxnone.github.io/linux/#/0130_Linux_RoadMap)
      - [x] [硬件 RoadMap](/0339_Hardware_RoadMap)
      - [x] [开发工具 RoadMap](/0337_Programing_DevTools_RoadMap)
      - [x] [C/C++ RoadMap](/0335_Programing_CPP_RoadMap)
      - [x] [Python RoadMap](/0333_Programing_Python_RoadMap)
      - [x] [Shell RoadMap](/0334_Programing_Shell_RoadMap)
