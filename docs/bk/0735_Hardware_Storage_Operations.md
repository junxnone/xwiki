-----

| Title     | Hardware Storage Operations                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-09T10:48:50Z`                               |
| Updated @ | `2026-12-09T10:56:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/735) |

-----

# 存储运维：SMART 监测 分布式存储选型与冷存储

存储设备迟早会坏，容量会用光，数据还要长期保存。运维要做三件事：**监测健康状态**提前预警，**按场景选型**分布式存储的硬件，为冷数据选择**低成本介质**。本文讲
SMART 与 nvme-cli，分布式存储硬件选型，磁带与冷存储。基础见《[HDD 与
SSD](/0377_Hardware_Storage_HDDSSD)》《[NVMe](/0378_Hardware_Storage_NVMe)》《[RAID](/0379_Hardware_Storage_RAID)》。

## SMART 与 nvme-cli 健康监测

**SMART**（Self-Monitoring, Analysis and Reporting
Technology）是磁盘固件内置的**健康自检**机制，提供一组属性与自检命令。工具：`smartctl`（smartmontools），`smartd`（守护进程，周期检测并告警）。

**SATA/SAS 机械盘的重要属性**：

| 属性                                   | 含义            | 风险信号             |
| ------------------------------------ | ------------- | ---------------- |
| Reallocated\_Sector\_Ct（05）          | 已重映射的坏扇区数     | 持续增长             |
| Current\_Pending\_Sector（C5）         | 待重映射的不稳定扇区    | 非零且增长            |
| Offline\_Uncorrectable（C6）           | 离线扫描发现的不可纠正扇区 | 非零               |
| Reallocated\_Event\_Count（C4）        | 重映射事件数        | 增长               |
| UDMA\_CRC\_Error\_Count（C7）          | 接口 CRC 错误     | 多为线缆或接口问题，与盘本身无关 |
| Spin\_Retry\_Count、Seek\_Error\_Rate | 起转与寻道问题       | 上升               |
| Power\_On\_Hours、Temperature         | 使用时间、温度       | 参考，温度过高缩短寿命      |

表中三列：「属性」「含义」「风险信号」。**原始值（RAW）的含义因厂商而异**，应更多参考**归一化值与阈值**，且**SMART
通过不代表盘没问题**（统计显示相当比例的故障盘没有预警）。

**NVMe 的 SMART / Health Log**（`nvme smart-log /dev/nvme0` 或 `smartctl -a
/dev/nvme0`）：

| 字段                                              | 含义                                               |
| ----------------------------------------------- | ------------------------------------------------ |
| `critical_warning`                              | 位图：备用空间不足、温度、可靠性下降、只读、易失备份失效                     |
| `percentage_used`                               | **寿命已用百分比**（可超过 100）                             |
| `available_spare` / `available_spare_threshold` | 剩余备用块百分比与阈值                                      |
| `data_units_read/written`                       | 读写总量（单位 512 000 字节），用来估算写入总量与 **DWPD**（每日整盘写入次数） |
| `media_errors`                                  | 介质与数据完整性错误数                                      |
| `unsafe_shutdowns`                              | 异常掉电次数                                           |
| `temperature`、`warning_temp_time`               | 温度与过热累计时间                                        |
| `error_log`                                     | 错误日志条目                                           |

表中两列：「字段」「含义」。**`nvme-cli` 常用命令**：`nvme list`（列设备）、`nvme
id-ctrl`（控制器信息）、`nvme id-ns`（命名空间）、`nvme
smart-log`、`nvme error-log`、`nvme format`（格式化，**会清数据**）、`nvme
sanitize`、`nvme fw-download/fw-commit`（固件升级）、`nvme get-feature`、`nvme
telemetry-log`。**运维建议**：监控 `percentage_used`、`media_errors`、温度并设阈值告警；对
SSD 估算**剩余寿命 = (1 − percentage\_used) / 当前消耗速率**；周期性运行 SMART
短自检与长自检（`smartctl -t short|long`）；监控采集与告警用
`smartd`、**node\_exporter 的 textfile**或
**smartctl\_exporter**，见《[Prometheus
采集硬件指标](/0747_Hardware_Tools_Observability)》；与预测性维护的关系见《[预测性维护](/0760_Hardware_Datacenter_Reliability)》。固件缺陷的已知问题要关注厂商公告，升级流程见《[固件升级与回滚流程](/0754_Hardware_Practice_Operations)》。

## 分布式存储硬件选型

分布式存储（Ceph、HDFS、MinIO、GlusterFS、各类云盘）把数据**分片与复制**到多节点。硬件选型的核心是**让瓶颈出现在你想要的位置**，并算清**故障域**与**重建时间**。

| 维度           | 考虑点                                                                                                                         |
| ------------ | --------------------------------------------------------------------------------------------------------------------------- |
| **介质**       | HDD（大容量低成本，吞吐顺序读写好、随机 IOPS 差）、SATA SSD、NVMe SSD（低延迟高 IOPS）；常用**分层**：元数据与 WAL/DB 放 NVMe，数据放 HDD（如 Ceph 的 BlueStore 的 DB/WAL） |
| **网络**       | 复制与重建流量大，**网络带宽往往是瓶颈**；通常用 25/100 GbE，公共网与集群网分离；RDMA 可降延迟，见《[RDMA](/0443_Hardware_Network_RDMA)》                            |
| **CPU 与内存**  | 纠删码、压缩、加密、校验消耗 CPU；每 OSD（盘）需要一定核数与内存（缓存与元数据），NVMe 节点 CPU 需求高                                                                |
| **冗余策略**     | 副本（3 副本，容量利用率 33%，读写简单）与**纠删码**（EC，如 8+3，利用率约 73%，读写与重建放大更大，适合冷温数据）；对比 RAID，见《[RAID](/0379_Hardware_Storage_RAID)》          |
| **故障域**      | 盘、主机、机架、机房；副本或 EC 分片分布在不同域；容量规划要留出**一个故障域失效后重新平衡**的空间                                                                       |
| **重建时间**     | 盘越大、网络越慢，重建窗口越长，窗口内再故障的概率越高；这是**限制单盘容量与选择 EC 参数**的依据                                                                        |
| **密度与功耗**    | 每机架容量、每 TB 功耗与散热，见《[机架与供电 PDU](/0759_Hardware_Datacenter_Infra)》                                                            |
| **控制器与 HBA** | 直通 HBA（IT 模式）优于带缓存的 RAID 卡，让软件看到真实盘与错误                                                                                      |
| **耐久度**      | 写密集场景选高 DWPD 的 SSD；读密集场景选读密集型降低成本                                                                                           |

表中两列：「维度」「考虑点」。**简单估算**：集群**可用容量** = 原始容量 × 冗余效率 × (1 −
预留与满载水位)；**吞吐上限**取决于网络、盘总带宽、CPU 中最小者；**重建时间** ≈
单盘容量 / 重建带宽。**常见误区**：只看容量不看 IOPS；忽略故障后恢复期间对前台业务的影响；在 HDD 上跑小块随机写不做 SSD
加速层；盘与节点型号批次过于单一（同批次故障相关）。选型总流程参考《[硬件选型指南](/0450_Hardware_Practice_Selection)》。

## 磁带与冷存储

**冷数据**（极少访问、需要长期保存）适合用**每 TB 成本最低、离线时零能耗**的介质：

| 介质                                   | 特点                                                                                                                           |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| **磁带（LTO、IBM TS11xx）**               | 单盘数十 TB（压缩后更高）；**顺序**读写速度很高（数百 MB/s），随机访问慢（需要卷绕，秒到分钟级）；离线存放无需供电、可作\*\*气隙（air gap）\*\*防勒索；寿命长（数十年量级）；磁带库（tape library）机械手自动换带 |
| **大容量 HDD（SMR、归档盘）**                 | 在线可访问，成本高于磁带，写入要顺序                                                                                                           |
| **云归档层**（S3 Glacier、Archive Storage） | 极低存储价格，**取回有延迟与费用**，取回前需要解冻                                                                                                  |
| **光盘归档（Blu-ray 库）**                  | 长寿命、离线，容量较小                                                                                                                  |
| **DNA 存储、玻璃存储**                      | 研究与早期阶段，面向超长期归档                                                                                                              |

表中两列：「介质」「特点」。**设计要点**：**数据分级与生命周期策略**（热 → 温 →
冷自动迁移）；归档需要**元数据索引**在线，数据本体离线；定期**校验与迁移**（磁带约每代
LTO 向前兼容读取 1 到 2 代，需要规划迁移）；**3-2-1 备份原则**（3 份拷贝、2 种介质、1 份异地）；磁带适合
\*\*WORM（一次写多次读）\*\*满足合规要求；恢复演练要定期做，**没有验证过的备份不是备份**。成本评估见《[TCO
计算案例](/0761_Hardware_Datacenter_Cost)》。

## 相关文章

  - 存储进阶技术见《[存储进阶](/0734_Hardware_Storage_Advanced)》；排障见《[硬件问题排查](/0423_Hardware_Practice_Troubleshooting)》。

## Reference

  - [smartmontools](https://www.smartmontools.org/)
  - [nvme-cli](https://github.com/linux-nvme/nvme-cli)
  - [Ceph Hardware
    Recommendations](https://docs.ceph.com/en/latest/start/hardware-recommendations/)
  - [LTO Ultrium Technology Roadmap](https://www.lto.org/roadmap/)
