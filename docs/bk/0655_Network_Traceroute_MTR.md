-----

| Title     | Network Traceroute MTR                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:36:24Z`                               |
| Updated @ | `2026-12-01T14:36:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/655) |

-----

# traceroute 与 mtr

`traceroute` 和 `mtr` 用来**发现数据包经过的路径**，并定位延迟与丢包发生在**哪一跳**。其原理基于 [ICMP 与
TTL](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)：发送 TTL
逐渐增大的探测包，每一跳的路由器在 TTL 耗尽时返回"超时"消息，暴露自己的地址。

## traceroute

三种探测方式：

| 方式            | 命令                                        | 说明                                    |
| ------------- | ----------------------------------------- | ------------------------------------- |
| UDP（Linux 默认） | `traceroute host`                         | 向高端口（33434+）发 UDP，终点回"端口不可达"          |
| ICMP          | `traceroute -I host`                      | 发 ICMP Echo，终点回 Echo Reply；更容易通过防火墙   |
| TCP           | `traceroute -T -p 443 host`               | 发 TCP SYN，**穿过只放行 Web 的防火墙**，且更贴近真实业务 |
| Paris / 固定流   | `traceroute -N 1 -q 1`、`paris-traceroute` | 保持五元组不变，避免 ECMP 负载均衡下路径混乱             |

表中三列：方式、命令、说明。

``` bash
traceroute -n 8.8.8.8                       # -n 不做反向 DNS，速度快
traceroute -n -I 8.8.8.8
sudo traceroute -n -T -p 443 example.com
traceroute -n -m 20 -w 2 -q 1 8.8.8.8       # 最大 20 跳，等待 2 秒，每跳 1 个探测
traceroute -A 8.8.8.8                       # 显示每跳的 AS 号
tracepath -n 8.8.8.8                        # 不需要 root，同时探测路径 MTU
traceroute6 -n 2001:4860:4860::8888
```

``` text
 1  192.168.1.1     0.5 ms  0.4 ms  0.4 ms
 2  10.10.0.1       5.2 ms  5.0 ms  5.4 ms
 3  * * *
 4  203.0.113.9    20.1 ms 21.3 ms 19.8 ms
 5  8.8.8.8        25.0 ms 24.8 ms 25.2 ms
```

读法：每行一跳，三个时间是三次探测的往返时延；`* * *` 表示没有收到响应——可能是路由器**不回
ICMP**或被防火墙过滤，**不一定有问题**，只要之后的跳有回应说明包仍能转发。到达目的地才算成功。

### 看路径的常见现象

  - **某跳延迟突然升高且之后持续高**：该链路（或其后）的真实延迟增加，如跨洋；
  - **某跳延迟高但之后恢复正常**：该路由器对 ICMP 响应低优先级，不是真实问题；
  - **来回两个地址交替出现**：路由环路，TTL 耗尽；
  - **到某一跳后全是 `* * *`**：从那里往后被防火墙过滤，或路由黑洞；
  - **非对称路径**：traceroute 只显示去程，回程可能不同；需要从对端反向运行；
  - **MPLS 隐藏跳**：运营商核心网内部的跳数可能不可见。

## mtr：持续的 traceroute + ping

mtr 对路径上的每一跳**持续**发探测，实时统计丢包率和延迟，比一次性 traceroute 更适合排查"时好时坏"的问题。

``` bash
mtr 8.8.8.8                                  # 交互界面
mtr -rwzbc 100 8.8.8.8                       # 报告模式：-r 报告，-w 宽输出，-z 显示 AS，-b 显示地址和名字，-c 100 次
mtr -rn -c 100 -T -P 443 example.com         # 用 TCP 443 探测
mtr -rn -c 100 -u 8.8.8.8                    # 用 UDP
mtr -6 -rwc 50 ipv6.google.com
mtr --json -c 50 8.8.8.8 | jq                # JSON 输出，便于脚本
```

``` text
HOST: myhost                Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- 192.168.1.1          0.0%   100    0.5   0.6   0.4   1.2   0.1
  2.|-- 10.10.0.1            0.0%   100    5.2   5.5   4.9   9.0   0.7
  3.|-- 203.0.113.9         30.0%   100   20.1  21.0  19.5  40.2   3.0
  4.|-- 198.51.100.4         0.0%   100   25.0  25.2  24.8  26.1   0.4
  5.|-- 8.8.8.8              0.0%   100   25.3  25.4  24.9  27.0   0.5
```

| 列                        | 含义                        |
| ------------------------ | ------------------------- |
| Loss%                    | 该跳探测的丢包率                  |
| Snt                      | 已发送探测数                    |
| Last / Avg / Best / Wrst | 最近 / 平均 / 最好 / 最差往返时延（毫秒） |
| StDev                    | 标准差，反映抖动                  |

表中两列：列、含义。

### 如何判断"真正的丢包"

**只有"从某一跳开始，之后每一跳都持续丢包"才是真实丢包**。上例第 3 跳 30% 丢包但第 4、5 跳 0%，说明第 3
跳路由器只是**对发给自己的 ICMP 限速**（控制平面低优先级），转发给后续路径的数据没有受影响。

| 现象                 | 结论                   |
| ------------------ | -------------------- |
| 中间某跳丢包高，后续跳正常      | ICMP 限速，忽略           |
| 某跳开始丢包并**一直延续到终点** | 真实丢包，问题在该跳或其后的链路     |
| 只有最后一跳丢包           | 目标主机限速 ICMP，或主机本身负载高 |
| 延迟从某跳起稳定升高         | 真实延迟（如跨洋链路）          |
| 某跳延迟高但下一跳低         | 该设备 ICMP 响应慢，不是转发延迟  |

## 排查实战

``` bash
# 1. 先确认是网络问题还是服务问题
curl -o /dev/null -s -w 'connect:%{time_connect} ttfb:%{time_starttransfer}\n' https://example.com
# 2. 路径与逐跳质量
mtr -rwzbc 200 example.com
# 3. 若 ICMP 被过滤，换 TCP 探测目标服务端口
sudo mtr -rwnbc 200 -T -P 443 example.com
# 4. 从对端反向 mtr，对比去回程
# 5. 同时在本机抓包验证
sudo tcpdump -ni eth0 'icmp or (host 203.0.113.9)' -c 50
```

把 mtr 结果（含时间、源、目的、报告）贴给运营商 / 云厂商工单，是定位线路问题的标准做法。注意同时提供**两个方向**的结果。

## 在线工具

  - 多地探测：RIPE Atlas、`ping.pe`、Looking
    Glass（运营商提供的路由器查询页面）、`bgp.tools`、`Speedchecker`；
  - 看路由：`whois -h whois.cymru.com " -v IP"` 查 AS。

## 安全与礼貌

  - 对**自己的或获授权**的目标使用；大量探测可能触发入侵检测；
  - 不要用超高频率或超大包数对第三方做压力测试；
  - 在 ICMP 被限速的网络里降低发包速率。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节。

## 相关文章

  - [ICMP 与 ping
    traceroute](https://junxnone.github.io/xwiki/#/0589_Network_ICMP)
  - [路由表与最长前缀匹配](https://junxnone.github.io/xwiki/#/0590_Network_Routing_Table)
  - [丢包与重传分析](https://junxnone.github.io/xwiki/#/0664_Network_Loss_Retransmission_Analysis)

## Reference

  - [traceroute(8) - Linux manual
    page](https://man7.org/linux/man-pages/man8/traceroute.8.html)
  - [mtr - GitHub](https://github.com/traviscross/mtr)
  - [Paris traceroute](https://paris-traceroute.net/)
  - [RIPE Atlas](https://atlas.ripe.net/)
