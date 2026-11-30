-----

| Title     | Programing Package Scoop                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:12:25Z`                               |
| Updated @ | `2026-11-30T20:12:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/524) |

-----

# Scoop 与 Chocolatey

除了微软官方的 [winget](0523_Programing_Package_winget.md)，Windows
上还有两个老牌的命令行包管理器：**Scoop** 与
**Chocolatey（choco）**。它们的差别在于**安装位置、权限要求、软件类型**，选哪个取决于你更看重"开发者便携体验"还是"系统级、企业级管理"。

## 对比

| 维度        | **Scoop**                                    | **Chocolatey**                       | winget         |
| --------- | -------------------------------------------- | ------------------------------------ | -------------- |
| 安装位置      | `~\scoop\apps\`（用户目录）                        | `C:\ProgramData\chocolatey`，软件装到系统位置 | 安装程序决定         |
| **管理员权限** | **不需要**（默认用户级）                               | 通常需要                                 | 视软件            |
| 软件类型      | \*\*便携式（portable）\*\*为主：解压即用，不写注册表           | 安装程序（MSI/EXE）与便携混合，**会改系统**          | 安装程序为主         |
| 包源        | **bucket**（Git 仓库，JSON 清单）                   | 社区仓库（nupkg 包，PowerShell 脚本）          | manifest（YAML） |
| 版本切换      | **`scoop reset` 轻松切换多个版本**（Python 3.11/3.12） | 较难，多版本需 side-by-side                 | 有限             |
| 卸载        | 删目录，**干净**                                   | 可能残留                                 | 取决于安装器         |
| 目标人群      | 开发者、命令行工具                                    | 系统管理员、企业（Business 版）                 | 通用             |
| 包数量       | 数千（main/extras/versions 等 bucket）            | **最多**（\>9000）                       | 数万             |
| GUI 应用    | 支持（extras bucket）                            | 支持                                   | 支持（最全）         |

表中 Scoop 的"便携式+用户级"是核心特点：不需要 UAC 提示，不污染系统，可以随时整个删除；Chocolatey
面向**系统级安装与集中管理**。

## Scoop

``` powershell
# 安装（普通 PowerShell，无需管理员）
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.scoop.sh | Invoke-Expression
scoop --version
```

``` powershell
scoop search git
scoop install git                      # 安装到 ~\scoop\apps\git\current，并把 shim 加入 PATH
scoop install python nodejs 7zip curl ripgrep fd jq
scoop list ; scoop info git
scoop update                           # 更新 Scoop 与 bucket
scoop update *                         # 更新所有应用
scoop uninstall git
scoop cleanup *                        # 清理旧版本
scoop cache rm *                       # 清理下载缓存

scoop bucket add extras                # 添加 bucket：extras（GUI 软件）、versions（多版本）、nerd-fonts、java
scoop bucket add versions
scoop install versions/python311       # 安装指定大版本
scoop reset python311                  # 切换当前使用的版本

scoop export > scoopfile.json          # 导出软件清单（含 bucket）
scoop import scoopfile.json            # 新机器一键还原
scoop hold git ; scoop unhold git      # 锁定版本，不被升级
scoop config proxy proxy.corp:913      # 代理，见 Git 代理
```

**shim 机制**：Scoop 在 `~\scoop\shims\` 放小的可执行"代理"，PATH
里只加这一个目录，真实程序在各自目录，因此**版本切换只需改
shim 指向**，PATH 不会越来越长。

**bucket**：就是一个 **Git 仓库**，里面是 JSON 软件清单；添加第三方 bucket = `git clone`，所以
Scoop 依赖 Git（`scoop install git` 先装），见 [Git 概览](0111_Tools_Git.md)。

``` json
// 一个清单示例（bucket/ripgrep.json）
{
  "version": "14.1.0",
  "url": "https://github.com/BurntSushi/ripgrep/releases/download/14.1.0/ripgrep-14.1.0-x86_64-pc-windows-msvc.zip",
  "hash": "sha256:...",
  "bin": "rg.exe",
  "checkver": "github",
  "autoupdate": { "url": "https://github.com/BurntSushi/ripgrep/releases/download/$version/ripgrep-$version-x86_64-pc-windows-msvc.zip" }
}
```

`checkver`/`autoupdate` 让社区 bot 自动发现新版本并更新清单；下载时校验 `hash`。清单语法对应
[YAML](0140_Doc_YAML.md) 之外的 JSON，社区贡献通过 [Pull
Requests](0301_Tools_Github_PullRequests.md)。

## Chocolatey

``` powershell
# 安装（管理员 PowerShell）
Set-ExecutionPolicy Bypass -Scope Process -Force
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
choco --version
```

``` powershell
choco search nodejs
choco install git vscode 7zip -y               # -y 自动确认
choco install python --version=3.12.4 -y
choco list                                     # 本地已装（旧版 --local-only）
choco outdated
choco upgrade all -y
choco uninstall git -y
choco pin add -n=nodejs                        # 固定版本
choco install packages.config -y               # 用清单文件批量安装
choco source add -n=corp -s=https://nexus.corp/repository/choco/    # 私有源
```

``` xml
<!-- packages.config -->
<?xml version="1.0" encoding="utf-8"?>
<packages>
  <package id="git" />
  <package id="vscode" />
  <package id="cmake" installArguments="ADD_CMAKE_TO_PATH=System" />
  <package id="python" version="3.12.4" />
</packages>
```

Chocolatey 的包是 **nupkg**（NuGet 格式），内含 PowerShell
安装脚本（`chocolateyInstall.ps1`），在安装时运行；社区仓库的包经过审核与扫描，但**安装脚本会执行代码**，企业应使用**内部仓库**（Nexus/Artifactory/ProGet）。**Business
版**提供集中管理、包构建器、Windows 更新集成等。

## 开发环境清单示例

``` powershell
# Scoop 版：用户级，免管理员
scoop install git
scoop bucket add extras ; scoop bucket add versions
scoop install cmake ninja llvm python nodejs-lts 7zip ripgrep fd jq make mingw   # 常用开发工具

# Chocolatey 版：系统级
choco install git cmake ninja llvm python nodejs-lts 7zip visualstudio2022buildtools -y
```

对应的主题：[CMake
概览](0053_Build_Cmake.md)、[Ninja](0508_Build_Ninja.md)、[Clang](0500_Programing_Compiler_Clang.md)、[MinGW](0502_Programing_Compiler_MinGW.md)、[MSVC](0501_Programing_Compiler_MSVC.md)（Build
Tools）、[npm](0521_Programing_Package_npm.md)、[uv](0315_Programing_Python_Tools_uv.md)。同时使用多个包管理器会造成**同一软件多处安装**，PATH
中顺序决定使用哪个，建议统一选一种为主。

## 选择建议

| 需求                           | 选择                                                                   |
| ---------------------------- | -------------------------------------------------------------------- |
| 没有管理员权限（公司电脑）、要装命令行工具        | **Scoop**                                                            |
| 需要多版本并存/切换（Python、Java、Node） | **Scoop**（versions bucket）                                           |
| 想要官方、与系统整合、GUI 软件齐全          | **winget**                                                           |
| 企业批量管理、需要私有仓库与集中报告           | **Chocolatey**（Business）或 winget + Intune                            |
| 同时需要多种                       | 允许共存，但管理清单要清晰（用 `scoop export`/`winget export`/`packages.config` 备份） |

## 常见问题

1.  **PowerShell 禁止脚本**：执行策略 `RemoteSigned`（当前用户），见安装命令。
2.  **安装后命令找不到**：Scoop 的 shim 目录没在 PATH，重开终端；`scoop checkup` 诊断。
3.  **Scoop 安装慢/失败**：设置代理 `scoop config proxy`，或使用镜像 bucket，见 [Git
    代理](0113_Tools_Git_config_proxy.md)。
4.  **全局（所有用户）安装**：`scoop install -g xxx` 需要管理员。
5.  **Chocolatey 与已安装软件冲突**：`choco list --local-only` 与"程序和功能"对比，使用
    `choco upgrade` 前先确认包来源。
6.  **想在 CI 中使用**：GitHub Windows runner 预装了 Chocolatey；也可 `winget`，见
    [GitHub Actions](0122_Tools_Github_actions.md)。

## 相关文章

  - [winget](0523_Programing_Package_winget.md)
  - [系统包管理 apt](0520_Programing_Package_apt.md)
  - [MinGW](0502_Programing_Compiler_MinGW.md)
  - [Git 概览](0111_Tools_Git.md)
