-----

| Title     | Windows BIOSInfo                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2023-03-28T03:40:35Z`                               |
| Updated @ | `2026-11-29T11:15:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/235) |

-----

# 查看 BIOS 版本号

更新 BIOS、排查兼容问题或提交问题报告时，经常需要先确认当前的 BIOS
版本。固件的概念见《[BIOS](/0316_X_BIOS)》，常用设置见《[BIOS
常用设置](/0344_X_BIOS_Settings)》。

## Windows

### 命令行 wmic

  - 进入 command line: <kbd>windows</kbd> + <kbd>r</kbd> -\> `cmd`

<!-- end list -->

    wmic bios get smbiosbiosversion

    SMBIOSBIOSVersion
    5.19

`wmic` 已被微软标记为弃用，较新的 Windows 11 默认不再提供，下面的方法更通用。

### PowerShell

``` powershell
Get-CimInstance Win32_BIOS | Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

输出示例：

    Manufacturer    SMBIOSBIOSVersion ReleaseDate
    ------------    ----------------- -----------
    Example Vendor  5.19              2024/6/12 0:00:00

### 系统信息

  - <kbd>windows</kbd> + <kbd>r</kbd> -\> `msinfo32`
  - 在"系统摘要"中查看 **BIOS 版本/日期**，同时可以看到 **BIOS 模式**（UEFI 或传统）和**安全启动状态**。

## Linux

``` bash
# 版本、日期、厂商（需要 root）
sudo dmidecode -s bios-version
sudo dmidecode -s bios-release-date
sudo dmidecode -s bios-vendor

# 不需要 root，直接读 sysfs
cat /sys/class/dmi/id/bios_version
cat /sys/class/dmi/id/bios_date
```

`dmidecode` 读取的是固件通过 **SMBIOS/DMI** 表提供的信息，所以 Windows 的
`SMBIOSBIOSVersion` 与 Linux 的 `bios_version` 是同一份数据。

## 版本号怎么看

| 字段           | 含义   | 说明                                         |
| ------------ | ---- | ------------------------------------------ |
| BIOS Vendor  | 固件厂商 | 如 American Megatrends (AMI)、Insyde、Phoenix |
| BIOS Version | 版本号  | 格式由主板/整机厂商自定，如 `5.19`、`F12`、`N3AET82W`     |
| Release Date | 发布日期 | 与厂商官网的更新日志对照                               |

表中三列：「字段」是查询输出里的项目，「含义」是它表示的内容，「说明」补充格式与对照方式。版本号没有统一格式，**需要到整机或主板厂商的官网，用型号对照更新说明**。

## 更新前的提醒

  - 先确认**主板/整机的准确型号**，只使用厂商提供的固件。
  - 更新过程中**不要断电或强制关机**；笔记本应接好电源适配器。
  - 部分平台更新后会**恢复默认设置**，建议更新前记录自己改过的选项。
