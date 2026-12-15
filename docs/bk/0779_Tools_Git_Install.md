-----

| Title     | Tools Git Install                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:37:03Z`                               |
| Updated @ | `2026-12-15T09:59:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/779) |

-----

# 安装 Git 与图形客户端

Git 本身是命令行工具，各平台都有官方或社区提供的安装方式；图形客户端则在命令行之上提供可视化的历史、差异和合并界面。

## 安装命令行 Git

| 平台            | 方式                                                                                                   |
| ------------- | ---------------------------------------------------------------------------------------------------- |
| Windows       | 官方安装包 [git-scm.com](https://git-scm.com/download/win)，或 `winget install Git.Git`、`scoop install git` |
| macOS         | `brew install git`，或安装 Xcode Command Line Tools                                                      |
| Debian/Ubuntu | `sudo apt install git`                                                                               |
| Fedora/RHEL   | `sudo dnf install git`                                                                               |

安装后验证：

``` bash
git --version
```

Debian/Ubuntu 自带版本可能偏旧，需要较新版本时可使用 `ppa:git-core/ppa`。

## Windows 安装时的关键选项

  - **行尾转换**：默认 `Checkout Windows-style, commit Unix-style`（即
    `core.autocrlf=true`），跨平台协作时一般合适，见 [CRLF 与 LF](0145_X_CRLF.md)。
  - **默认编辑器**：建议选 VS Code 或 Vim，避免被默认编辑器困住。
  - **终端**：自带的 Git Bash 提供类 Unix 环境，见 [Git
    Bash](0256_Tools_Git_Bash.md)。
  - **凭据管理器**：勾选 Git Credential Manager，可保存 HTTPS 凭据。

## 初次使用的最小配置

``` bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
```

## 图形客户端

| 客户端            | 平台          | 特点                                                    |
| -------------- | ----------- | ----------------------------------------------------- |
| Git GUI / gitk | 随 Git 附带    | 轻量、功能基础                                               |
| GitHub Desktop | Win / macOS | 简单，面向 GitHub 工作流                                      |
| Sourcetree     | Win / macOS | 功能全面，支持 Git Flow                                      |
| GitKraken      | 全平台         | 图形化分支图突出                                              |
| TortoiseGit    | Windows     | 集成在资源管理器右键菜单                                          |
| VS Code 内置     | 全平台         | 无需额外安装，见 [VS Code 的 Git 集成](0878_Tools_Git_VSCode.md) |

图形客户端适合浏览历史和处理冲突；掌握命令行有助于排障和自动化。

## Reference

  - [Git Downloads](https://git-scm.com/downloads)
  - [Pro Git - Installing
    Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
