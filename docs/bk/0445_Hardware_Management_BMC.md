-----

| Title     | Hardware Management BMC                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:32:47Z`                               |
| Updated @ | `2026-11-29T15:32:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/445) |

-----

# BMC 与带外管理

**BMC（Baseboard Management Controller，基板管理控制器）** 是服务器主板上一颗**独立于主 CPU 的小型
SoC**，拥有自己的处理器、内存、固件和网口。**只要主板通电（哪怕主机关机、系统宕机），BMC
就在工作**，所以运维可以通过它做**带外管理（Out-of-Band）**：远程开关机、看传感器、读日志、挂载镜像、查看屏幕。本文介绍
BMC 的架构、IPMI 与 Redfish
接口、常用命令、日志排查与安全注意事项。启动流程见《[启动流程](/0424_Hardware_Boot)》，板级总线见《[板级互连](/0444_Hardware_Board_Interconnect)》。

## 带内与带外

``` mermaid
flowchart LR
    ADMIN["运维人员 / 管理平台"] -->|"带外：专用管理网口<br/>IPMI / Redfish / Web"| BMC["BMC<br/>(独立 SoC + 固件)"]
    BMC -->|"I2C / SMBus / PMBus"| SENS["传感器 / 风扇 / 电源 / VRM"]
    BMC -->|"KCS / eSPI / USB"| HOST["主机 CPU / OS"]
    BMC -->|"视频 / 键鼠 / 虚拟媒体"| KVM["远程 KVM / 虚拟光驱"]
    ADMIN -->|"带内：SSH / 驻留代理"| HOST
```

图中：

  - **带外（Out-of-Band）**：经专用的**管理网口**直接访问 BMC，**不依赖主机操作系统**，主机死机、未装系统也可用；
  - **带内（In-Band）**：通过主机操作系统里的 SSH 或代理访问，系统不可用就不可用；
  - BMC 通过 **I2C/SMBus/PMBus** 读取传感器、控制风扇与电源，通过 **KCS / eSPI / USB** 与主机
    CPU 交互。

## 主要功能

| 功能                             | 说明                                                        |
| ------------------------------ | --------------------------------------------------------- |
| **远程电源控制**                     | 开机 / 关机 / 强制重启 / 电源循环                                     |
| **传感器监控**                      | 温度、风扇转速、电压、电流、功耗                                          |
| **事件日志（SEL）**                  | 记录硬件事件：ECC 错误、过温、电源故障、掉电                                  |
| **串口重定向（SOL，Serial Over LAN）** | 远程访问系统串口控制台                                               |
| **远程 KVM**                     | 通过网络看到主机屏幕、使用键鼠，常含虚拟媒体（挂载 ISO 安装系统）                       |
| **固件更新**                       | 更新 BIOS、BMC、CPLD 与设备固件                                    |
| **用户与证书管理**                    | 账号、权限、TLS 证书                                              |
| **功耗封顶（Power Capping）**        | 限制整机功耗，数据中心常用，见《[CPU 功耗管理](/0415_Hardware_CPU_PowerMgmt)》 |

表中两列：「功能」是能力，「说明」是内容。

## 管理接口：IPMI 与 Redfish

| 接口                                                  | 特点                                                                       |
| --------------------------------------------------- | ------------------------------------------------------------------------ |
| **IPMI（Intelligent Platform Management Interface）** | 老牌标准，二进制协议，**IPMI over LAN（RMCP+）** 与本机 KCS 接口；功能完整但**安全性较差**，设计较老       |
| **Redfish**                                         | DMTF 制定的现代标准，**基于 HTTPS + JSON 的 REST API**，自描述、易脚本化，**逐步取代 IPMI**       |
| **厂商 Web/CLI**                                      | iDRAC（Dell）、iLO（HPE）、XClarity（Lenovo）、Supermicro IPMI、OpenBMC 的 Web UI 等 |

表中三列：「接口」，「特点」。

### ipmitool 常用命令

``` bash
# 带外（通过网络）
ipmitool -I lanplus -H <BMC_IP> -U <user> -P <pass> chassis power status
ipmitool -I lanplus -H <BMC_IP> -U <user> -P <pass> chassis power cycle
ipmitool -I lanplus -H <BMC_IP> -U <user> -P <pass> sdr list        # 传感器读数
ipmitool -I lanplus -H <BMC_IP> -U <user> -P <pass> sel list        # 系统事件日志
ipmitool -I lanplus -H <BMC_IP> -U <user> -P <pass> sol activate    # 串口重定向
ipmitool ... chassis bootdev pxe                                    # 设置下次从 PXE 启动

# 带内（在主机上，经 KCS，需 ipmi_si / ipmi_devintf 模块）
sudo ipmitool sensor
sudo ipmitool fru                                                   # 资产信息
sudo ipmitool lan print 1                                           # BMC 网络配置
```

要点：

  - `-I lanplus` 表示使用 IPMI 2.0（RMCP+），比旧的 `lan` 接口安全；
  - **`sdr list` 与 `sel list`** 是排查硬件故障的首选：先看是否有**温度/风扇/电源/ECC
    事件**，再决定是否换件，见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》和《[内存
    ECC](/0414_Hardware_Memory_ECC)》；
  - 避免把密码直接写在命令行（会被 `ps`/历史记录看到），可用 `-f` 密码文件或环境变量。

### Redfish 示例

``` bash
curl -k -u user:pass https://<BMC_IP>/redfish/v1/Systems/                 # 系统列表
curl -k -u user:pass https://<BMC_IP>/redfish/v1/Chassis/1/Thermal        # 温度与风扇
curl -k -u user:pass -X POST -H "Content-Type: application/json" \
  -d '{"ResetType":"GracefulRestart"}' \
  https://<BMC_IP>/redfish/v1/Systems/1/Actions/ComputerSystem.Reset      # 重启
```

资源路径因厂商略有差异，应先从 `/redfish/v1/` 根节点逐层浏览。`-k` 跳过证书校验只适合测试环境。

## OpenBMC

**OpenBMC** 是 Linux 基金会的开源 BMC 固件栈（基于 Yocto），被多家云厂商和 OEM 采用：

  - 提供 Redfish、IPMI、Web UI、日志、传感器管理（`phosphor-*` 服务，通过 D-Bus 通信）；
  - 优势是**可审计、可定制**，便于大规模机队统一管理与修复安全问题。

## 日志与排查

  - 机器**无法启动或自行重启**：先看 BMC 的 **SEL** 和 **POST 码**，常能定位到内存训练失败、电源故障或过温；
  - 系统看不到串口输出：用 **SOL** 抓取启动期日志；
  - 传感器数值异常：对比 BMC 读数与 OS 内部读数（`sensors`、`turbostat`，见《[Linux
    硬件信息命令](/0400_Hardware_Info)》），确认是传感器问题还是真实温度/功耗问题；
  - 功耗和散热：BMC 控制风扇曲线，必要时调整风扇模式，见《[板级散热](/0426_Hardware_Board_Thermal)》。

## 安全注意事项

BMC 权限极高（可控制电源、挂载介质、更新固件），同时长期在线，**是服务器上的高价值攻击面**：

| 措施                    | 说明                                                |
| --------------------- | ------------------------------------------------- |
| **管理网口隔离**            | 放到**独立的管理网络/VLAN**，不要暴露到公网或业务网                    |
| **修改默认口令**            | 不使用出厂默认账号密码                                       |
| **禁用不用的服务**           | 关闭 IPMI over LAN（若不用）、Telnet、HTTP 明文等             |
| **及时升级固件**            | BMC 固件漏洞历史上较多，需要纳入补丁管理                            |
| **启用 TLS 与证书、最小权限账号** | 按角色分配权限，审计登录                                      |
| **固件签名与安全启动**         | 防止被篡改的固件，见《[CPU 安全](/0418_Hardware_CPU_Security)》 |

表中两列：「措施」，「说明」。

## 小结

  - BMC = **独立于主机的带外管理控制器**，主机宕机也可用；
  - 新部署优先 **Redfish**，传统环境用 **ipmitool（lanplus）**；
  - 出问题先看 **SEL 与传感器**，再动手换件；
  - BMC 必须放在**隔离的管理网络**并及时升级固件。

## Reference

  - [DMTF Redfish](https://www.dmtf.org/standards/redfish)
  - [OpenBMC](https://github.com/openbmc/openbmc)
  - [ipmitool](https://github.com/ipmitool/ipmitool)
