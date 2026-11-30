-----

| Title     | Programing Package winget                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T20:05:24Z`                               |
| Updated @ | `2026-11-30T20:05:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/523) |

-----

# winget

**winget（Windows Package Manager）**是微软官方的**命令行包管理器**，Windows 10
1709+/Windows 11 内置（App
Installer）。一条命令安装、升级、卸载软件，并能**导出/导入软件清单**批量配置新机器，让
Windows 也有类似 Linux `apt` 的体验，见 [系统包管理
apt](0520_Programing_Package_apt.md)。同类工具有 [Scoop 与
Chocolatey](0524_Programing_Package_Scoop.md)。

## 基本用法

``` powershell
winget --version
winget search git                              # 搜索
winget search --id Git.Git --exact
winget show Git.Git                            # 详细信息：版本、安装程序类型、许可
winget install Git.Git                         # 按 ID 安装（推荐，避免重名）
winget install --id Microsoft.VisualStudioCode -e --silent
winget install Python.Python.3.12 --version 3.12.4
winget install --id Docker.DockerDesktop --scope machine
winget list                                    # 已安装软件（含非 winget 安装的）
winget list --upgrade-available                # 可升级列表
winget upgrade                                 # 查看可升级
winget upgrade --id Git.Git                    # 升级单个
winget upgrade --all --include-unknown         # 升级全部
winget uninstall Git.Git
winget source list ; winget source update      # 软件源
winget settings                                # 打开 settings.json
```

| 选项                                                       | 作用                                      |
| -------------------------------------------------------- | --------------------------------------- |
| `--id` / `-e`（`--exact`）                                 | 精确匹配 ID，**脚本中必须用**                      |
| `--silent`（`-h`）                                         | 静默安装，不弹窗                                |
| `--accept-package-agreements --accept-source-agreements` | 自动接受许可协议（自动化）                           |
| `--version`                                              | 指定版本                                    |
| `--scope`                                                | `user` 按用户安装，`machine` 全机安装（需管理员）       |
| `--override "参数"`                                        | 覆盖安装程序参数（如自定义安装路径）                      |
| `--location D:\Tools\x`                                  | 安装目录（部分安装器支持）                           |
| `--source`                                               | `winget` 社区仓库，`msstore` Microsoft Store |

## 软件源

| 源           | 说明                                                                                     |
| ----------- | -------------------------------------------------------------------------------------- |
| **winget**  | 社区仓库（GitHub `microsoft/winget-pkgs`，数万个包，**manifest 为 YAML**），经自动校验                    |
| **msstore** | Microsoft Store 应用                                                                     |
| 自定义源        | 企业可搭建私有 REST 源：`winget source add --name corp --arg https://... --type Microsoft.Rest` |

清单文件描述包名、版本、安装程序 URL 与 **SHA256 校验**、静默参数，所以安装时会**校验下载文件哈希**防篡改。Manifest
与 [YAML](0140_Doc_YAML.md) 格式相同，社区通过 Pull Request 提交，见 [Pull
Requests](0301_Tools_Github_PullRequests.md)。

## 批量配置新机器

### 导出/导入

``` powershell
winget export -o apps.json --include-versions          # 导出已安装的 winget 包
winget import -i apps.json --accept-package-agreements --accept-source-agreements    # 在新机器导入安装
```

### 配置即代码：winget configure（DSC）

``` yaml
# dev-machine.dsc.yaml
properties:
  configurationVersion: 0.2.0
  resources:
    - resource: Microsoft.WinGet.DSC/WinGetPackage
      id: git
      settings: { id: Git.Git, source: winget }
    - resource: Microsoft.WinGet.DSC/WinGetPackage
      id: vscode
      settings: { id: Microsoft.VisualStudioCode, source: winget }
    - resource: Microsoft.Windows.Developer/DeveloperMode
      directives: { allowPrerelease: true }
      settings: { Ensure: Present }
```

``` powershell
winget configure -f dev-machine.dsc.yaml               # 一次声明环境（安装软件 + 系统设置）
```

### 脚本示例（开发环境）

``` powershell
$apps = @("Git.Git","Microsoft.VisualStudioCode","Python.Python.3.12","OpenJS.NodeJS.LTS",
          "Kitware.CMake","Ninja-build.Ninja","LLVM.LLVM","7zip.7zip","Microsoft.WindowsTerminal")
foreach ($a in $apps) { winget install --id $a -e --silent --accept-package-agreements --accept-source-agreements }
```

对应开发者常用工具：[Git 概览](0111_Tools_Git.md)、[VS
Code](0299_Windows_VSCode.md)、[CMake
概览](0053_Build_Cmake.md)、[Ninja](0508_Build_Ninja.md)、[Clang](0500_Programing_Compiler_Clang.md)、[npm](0521_Programing_Package_npm.md)、MSYS2（见
[MinGW](0502_Programing_Compiler_MinGW.md)）、[Conda](0073_Tools_Conda.md)、[uv](0315_Programing_Python_Tools_uv.md)。

## 企业与自动化

| 场景            | 做法                                                                                     |
| ------------- | -------------------------------------------------------------------------------------- |
| 组策略/Intune    | 通过策略启用/禁用 winget 与源；Intune 可用 winget 应用部署                                              |
| 无人值守          | `--silent --accept-*`；返回码用于脚本判断                                                        |
| 离线/受限网络       | 内部源、预下载安装程序，设置代理，见 [Git 代理](0113_Tools_Git_config_proxy.md)                            |
| PowerShell 模块 | `Microsoft.WinGet.Client`（`Find-WinGetPackage`、`Install-WinGetPackage`），对象化输出          |
| CI            | GitHub Actions 的 Windows runner 上直接使用，见 [GitHub Actions](0122_Tools_Github_actions.md) |

## 与其他 Windows 包管理器对比

| 工具                                             | 特点                                                             |
| ---------------------------------------------- | -------------------------------------------------------------- |
| **winget**                                     | 官方内置、manifest 校验、GUI 与 CLI 软件都支持、DSC 配置                        |
| [Scoop](0524_Programing_Package_Scoop.md)      | **用户级安装，免管理员**，便携式（portable）软件，bucket 机制，适合开发者命令行工具            |
| [Chocolatey](0524_Programing_Package_Scoop.md) | 历史最久，包最多，企业版功能多，需管理员                                           |
| MSYS2 pacman                                   | 面向 MinGW/Unix 工具链，见 [MinGW](0502_Programing_Compiler_MinGW.md) |
| Microsoft Store                                | 图形商店                                                           |

## 常见问题

1.  **`winget` 不是内部命令**：安装/更新 "App Installer"（Microsoft Store），或 Windows
    Sandbox 无预装需手动安装。
2.  **安装后命令找不到**：PATH 未刷新，重开终端；部分包需要重启。
3.  **`unknown` 版本无法升级**：`--include-unknown`；或重新用 winget 安装。
4.  **安装到非系统盘**：`--location`（取决于安装器）；有些安装程序不支持。
5.  **`0x8a15000f Data required by the source is missing`**：`winget
    source reset --force` 修复源。
6.  **某软件版本过旧**：社区 manifest 更新有延迟，可自行提交 PR 或使用官方安装包。

## 相关文章

  - [Scoop 与 Chocolatey](0524_Programing_Package_Scoop.md)
  - [系统包管理 apt](0520_Programing_Package_apt.md)
  - [MinGW](0502_Programing_Compiler_MinGW.md)
  - [VS Code](0299_Windows_VSCode.md)
