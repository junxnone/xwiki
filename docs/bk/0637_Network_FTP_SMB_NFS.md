-----

| Title     | Network FTP SMB NFS                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T14:19:54Z`                               |
| Updated @ | `2026-12-01T14:19:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/637) |

-----

# FTP SMB NFS

在网络上**访问和传输文件**有三类经典协议：**FTP**（文件传输，面向"传输"）、**SMB/CIFS**（Windows
网络共享，面向"共享"）、**NFS**（Unix/Linux
网络文件系统，面向"挂载"）。它们的使用场景、协议特点和安全问题各不相同。

## 对比

| 协议       | 端口                  | 模型            | 主要用于               | 认证与加密                        |
| -------- | ------------------- | ------------- | ------------------ | ---------------------------- |
| FTP      | 21（控制）+ 20 或动态（数据）  | 传输文件（上传/下载）   | 软件分发、批量交换          | 明文（FTPS 加密）                  |
| SFTP     | 22（SSH）             | 传输文件          | 安全文件传输             | SSH 加密，推荐                    |
| SMB/CIFS | 445                 | 网络共享（驱动器、打印机） | Windows 文件共享、NAS   | NTLM/Kerberos，SMB3 可加密       |
| NFS      | 2049（v4）/ 111 等（v3） | 远程文件系统挂载      | Linux/Unix 共享存储、集群 | 默认依赖 IP / UID 信任，Kerberos 可选 |

表中五列：协议、端口、模型、主要用于、认证与加密。

## FTP

FTP 使用**两条连接**：**控制连接**（21 端口，传命令和应答）与**数据连接**（传文件和目录列表）。

### 主动与被动模式

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器
    Note over C,S: 被动模式（PASV，常用）
    C->>S: 控制连接 21
    C->>S: PASV
    S-->>C: 227 进入被动模式，端口 50123
    C->>S: 数据连接 → 服务器 50123（由客户端发起）
    C->>S: RETR file.bin
    S-->>C: 文件数据（经数据连接）
```

图中：被动模式下**两条连接都由客户端发起**，对客户端侧的防火墙 / NAT
友好；主动模式（PORT）则由**服务器**连接回客户端指定的端口，经常被客户端防火墙或
NAT 挡住。服务器必须放行被动端口范围（如 50000–51000）。

### 特点与问题

  - 明文传输用户名和密码，已被视为不安全；
  - 与防火墙 / NAT 配合困难（数据端口动态），防火墙需要 FTP 应用层辅助（`nf_conntrack_ftp`）；
  - 现代替代：**SFTP**（基于 SSH 的文件传输协议，与 FTP 无关）、**FTPS**（FTP over
    TLS）、`rsync`、`scp`、HTTPS 下载、对象存储。

<!-- end list -->

``` bash
ftp ftp.example.com                 # 交互式；命令：ls、cd、get、put、passive、binary
curl -u user:pass ftp://host/file.txt -O          # 下载
curl -T upload.bin ftp://host/ --user user:pass   # 上传
lftp -u user,pass sftp://host                      # 支持 FTP/FTPS/SFTP
sftp user@host                                     # SFTP（走 SSH）
```

## SMB / CIFS

**SMB**（Server Message Block）是 Windows 文件和打印共享协议，在 445 端口运行（早期通过 NetBIOS
的 139 端口，已不推荐）。CIFS 是 SMB 1.0 的别称，现在泛指 SMB。

| 版本            | 年份          | 要点                                                      |
| ------------- | ----------- | ------------------------------------------------------- |
| SMB 1.0       | 1980s       | 老旧、不安全（WannaCry/EternalBlue 的目标），**应禁用**                |
| SMB 2.x       | 2006（Vista） | 命令数大减，管线化，性能大幅提升                                        |
| SMB 3.0/3.1.1 | 2012 起      | **加密**、多通道（Multichannel）、透明故障转移、预认证完整性、RDMA（SMB Direct） |

表中三列：版本、年份、要点。

Linux 访问与提供：

``` bash
sudo apt install cifs-utils samba smbclient
smbclient -L //192.168.1.10 -U alice                      # 列出共享
smbclient //192.168.1.10/share -U alice -c 'ls; get a.txt'
sudo mount -t cifs //192.168.1.10/share /mnt/share -o username=alice,vers=3.1.1,uid=1000,gid=1000
# /etc/fstab：//nas/share /mnt/share cifs credentials=/root/.smbcred,vers=3.1.1,_netdev,nofail 0 0
# Samba 服务端：/etc/samba/smb.conf
```

``` ini
[share]
   path = /srv/share
   read only = no
   valid users = alice
   server min protocol = SMB3
```

``` bash
sudo smbpasswd -a alice && sudo systemctl restart smbd
smbstatus                                                   # 当前连接与锁
nmap -p 445 --script smb-protocols 192.168.1.10             # 支持的版本（仅用于授权测试）
```

## NFS

**NFS**（Network File System）让客户端像访问本地文件系统一样**挂载**远程目录。

| 版本                    | 特点                                                        |
| --------------------- | --------------------------------------------------------- |
| NFSv3                 | 无状态，依赖 portmapper / mountd / lockd 等多个服务和端口，防火墙配置复杂       |
| **NFSv4 / 4.1 / 4.2** | **有状态**，单一端口 2049，内置锁与安全（Kerberos），支持 pNFS 并行访问、会话、服务器端复制 |

表中两列：版本、特点。

``` bash
# 服务端
sudo apt install nfs-kernel-server
echo '/srv/data 192.168.1.0/24(rw,sync,no_subtree_check,root_squash)' | sudo tee -a /etc/exports
sudo exportfs -ra && sudo exportfs -v
# 客户端
sudo apt install nfs-common
showmount -e 192.168.1.10
sudo mount -t nfs4 -o rw,hard,vers=4.1,rsize=1048576,wsize=1048576 192.168.1.10:/srv/data /mnt/data
nfsstat -c                                                  # 客户端统计：重传、超时
mountstats /mnt/data
```

### 重要的挂载与导出选项

  - `hard`（默认建议）：服务器无响应时无限重试，不丢数据；`soft` 超时返回错误，可能数据损坏；
  - `sync` / `async`：服务器是否写盘后才确认，影响性能与安全；
  - `root_squash`：把客户端 root 映射为匿名用户，防止客户端 root 篡改服务器文件；
  - `rsize/wsize`：读写块大小，影响吞吐；
  - 身份映射：NFSv3 靠 **UID/GID 数值一致**；NFSv4 用 `user@domain` 并可用
    Kerberos（`sec=krb5p`）。

## 安全建议

  - **FTP**：禁用匿名和明文，改用 SFTP / FTPS；
  - **SMB**：禁用 SMB1，强制签名/加密（SMB3），**不要把 445 暴露到公网**；限制可访问网段；
  - **NFS**：仅在可信内网使用，`exports` 限定客户端网段，不用 `*`；跨不可信网络必须配合 Kerberos 或 VPN；
  - 三者都不要对公网开放（端口扫描和勒索软件的常见入口）。

## 如何选择

  - 需要**批量传输/分发文件**：SFTP / rsync / HTTPS；
  - **Windows 终端**共享文件夹、与 AD 集成：SMB；
  - **Linux 服务器/集群共享存储**、容器持久卷：NFS（或 Ceph、GlusterFS 等分布式存储）；
  - 跨平台 NAS：SMB 通用性最好；
  - 云端：优先对象存储（S3 协议）和托管文件服务（EFS、Azure Files）。

## 常见问题

1.  **FTP 登录成功但列目录卡住**：被动端口被防火墙阻断，或 NAT 后服务器通告了内网地址；
2.  **SMB 连接失败**：SMB 版本不匹配（客户端禁了 SMB1）、防火墙 445、凭据错误、DNS / 时间（Kerberos）；
3.  **NFS 挂载 `Permission denied`**：`exports` 没包含客户端、UID
    不一致、`root_squash`；
4.  **NFS 卡死（D 状态进程）**：服务器不可达 + `hard` 挂载，用 `umount -f -l` 或恢复网络；
5.  **小文件多时很慢**：元数据操作频繁，每次一个往返；打包后传输，或调整缓存属性（`actimeo`）。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议」章节。

## 相关文章

  - [SSH](https://junxnone.github.io/linux/#/0011_Tools_Remote_ssh)
  - [防火墙](https://junxnone.github.io/linux/#/0271_Tools_Networks_Firewall)
  - [VPN 基础 IPsec
    WireGuard](https://junxnone.github.io/xwiki/#/0649_Network_VPN_IPsec_WireGuard)

## Reference

  - [RFC 959 - File Transfer
    Protocol](https://www.rfc-editor.org/rfc/rfc959)
  - [RFC 7530 / RFC 8881 - NFSv4 /
    NFSv4.1](https://www.rfc-editor.org/rfc/rfc8881)
  - [Microsoft - \[MS-SMB2\] Server Message Block Protocol Versions 2
    and 3](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/)
  - [Samba documentation](https://www.samba.org/samba/docs/)
