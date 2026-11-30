-----

| Title     | Tools VSCode Remote                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:37Z`                               |
| Updated @ | `2026-11-30T19:38:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/489) |

-----

# Remote SSH 与 Dev Containers

VS Code 的 **Remote 开发**把"**界面**"留在本机，把"**代码、工具链、终端、扩展**"放到远端运行：远端可以是
**SSH 服务器**、**容器**、**WSL**。你获得本地的编辑体验，同时使用远端的性能、环境和网络。适合：在强大的服务器/GPU
机器上开发、保证团队环境一致、在 Windows 里使用 Linux 工具链。

## 架构

``` mermaid
flowchart LR
    L["本机 VS Code UI 界面 主题 快捷键"] <-->|"SSH 隧道 或 容器通道 或 WSL"| S["VS Code Server 远端后台"]
    S --> E["工作区扩展 语言服务 调试器 终端 文件访问"]
    S --> F["远端文件系统 与 工具链 编译器 Python"]
```

图中：本机只运行**界面**；首次连接时会在远端自动安装并启动 **VS Code
Server**；**工作区扩展**（语言服务、调试）运行在远端，直接访问远端文件与工具链，延迟小；**UI
扩展**（主题、键位）留在本机。

| 方式                       | 目标环境                             | 典型场景                                                                                      |
| ------------------------ | -------------------------------- | ----------------------------------------------------------------------------------------- |
| **Remote - SSH**         | 任何有 SSH 的 Linux/macOS/Windows 机器 | 服务器、GPU 机器、开发板、云主机                                                                        |
| **Dev Containers**       | 本机或远端的 Docker 容器                 | 统一团队环境、一次配置到处运行                                                                           |
| **WSL**                  | Windows 上的 Linux 子系统             | Windows 用户使用 Linux 工具链，见 [WSL](https://junxnone.github.io/linux/#/0195_Linux_Install_WSL) |
| **Tunnels / Codespaces** | 云端/无需 SSH 暴露的机器                  | 浏览器或本机连接远程开发机                                                                             |

## Remote - SSH

``` text
1. 安装扩展：Remote - SSH（ms-vscode-remote.remote-ssh）
2. 命令面板（Ctrl+Shift+P）→ Remote-SSH: Connect to Host… → 输入 user@host
3. 选择平台，首次连接自动安装 VS Code Server；然后 File → Open Folder 打开远端目录
```

使用 `~/.ssh/config` 管理主机，VS Code 会自动读取：

``` text
# ~/.ssh/config
Host gpu-box
    HostName 10.0.0.12
    User alice
    IdentityFile ~/.ssh/id_ed25519
    ProxyJump bastion                 # 经过跳板机，见 ssh config 与跳板机
    ServerAliveInterval 30            # 保活，减少断线
    ForwardAgent yes                  # 转发本机 ssh-agent，远端可用本机 Git 密钥
```

SSH 密钥与跳板机见 [ssh
密钥与免密登录](https://junxnone.github.io/linux/#/0188_Tools_Remote_ssh_Key)、[SSH
Key](0123_Tools_Github_SSHKey.md)。

| 功能           | 说明                                                 |
| ------------ | -------------------------------------------------- |
| 端口转发         | 远端启动服务（如 `:8000`）会自动提示/转发到本机，"Ports" 面板管理          |
| 集成终端         | 在远端执行命令                                            |
| 扩展           | 在远端安装的扩展与本机分开，`remote.SSH.defaultExtensions` 可自动安装 |
| 编辑大文件        | 直接编辑，无需 scp                                        |
| 使用本机的 Git 凭据 | 配置 ForwardAgent，或使用凭据助手转发                          |

**要求**：远端需要 `glibc`/`libstdc++` 版本满足 VS Code Server（过旧的发行版如 CentOS 7
新版已不支持）；远端能访问 Marketplace（内网需离线方案），Windows 本机需 OpenSSH 客户端。

## Dev Containers

在项目里放 `.devcontainer/devcontainer.json`，VS Code 据此**构建并进入容器**：

``` json
{
  "name": "cpp-dev",
  "build": { "dockerfile": "Dockerfile" },              // 或 "image": "mcr.microsoft.com/devcontainers/cpp:ubuntu-24.04"
  "features": {
    "ghcr.io/devcontainers/features/python:1": { "version": "3.12" },
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "customizations": {
    "vscode": {
      "extensions": ["ms-vscode.cpptools", "ms-vscode.cmake-tools", "charliermarsh.ruff"],
      "settings": { "editor.formatOnSave": true }
    }
  },
  "forwardPorts": [8000],
  "postCreateCommand": "pip install -r requirements.txt",    // 创建后执行一次
  "remoteUser": "vscode",
  "mounts": ["source=${localEnv:HOME}/.ssh,target=/home/vscode/.ssh,type=bind,readonly"]
}
```

``` bash
# 命令面板：Dev Containers: Reopen in Container
# CLI（CI 与脚本）：
npm i -g @devcontainers/cli
devcontainer up --workspace-folder .
devcontainer exec --workspace-folder . make test
```

| 元素                      | 作用                               |
| ----------------------- | -------------------------------- |
| `image` / `build`       | 使用现成镜像或自己的 Dockerfile            |
| **features**            | 可组合的安装片段（语言运行时、工具），免写 Dockerfile |
| `customizations.vscode` | 容器内自动安装的扩展与设置——**团队成员获得一致的环境**   |
| `postCreateCommand`     | 首次创建后的初始化命令                      |
| `docker-compose.yml`    | 多服务开发环境（应用 + 数据库）                |
| 卷与挂载                    | 源码绑定挂载；`node_modules` 等可用命名卷提速   |

容器基础见
[Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker)。Dev
Container 配置**可提交到仓库**，同时被 **GitHub Codespaces**、JetBrains
Gateway、DevPod 等使用，实现"克隆即开发"，GPU 可通过 `--gpus all` 传入容器。

## 选择与对比

| 需求                     | 方案                            |
| ---------------------- | ----------------------------- |
| 连现有服务器/开发板，改代码并运行      | Remote - SSH                  |
| 团队统一工具链版本，新人零配置        | Dev Containers                |
| Windows 上用 Linux 命令/构建 | WSL（同样用 Remote 扩展）            |
| 临时云端环境                 | Codespaces / Tunnels          |
| 只需要访问文件                | `sshfs` 挂载，但不如 Remote 的语言服务体验 |

## 常见问题

1.  **连接超时/反复断线**：网络与 `ServerAliveInterval`；远端防火墙；`Remote - SSH: Kill VS
    Code Server on Host` 清理重装。
2.  **服务器装不上 VS Code Server**：远端无外网，可离线下载 server 包放到
    `~/.vscode-server/bin/<commit>`；或配置代理。
3.  **扩展在远端不可用**：需要在远端环境单独安装（扩展页面显示 "Install in SSH: host"）。
4.  **Git 在容器里要输入密码**：转发 ssh-agent 或使用 HTTPS 凭据助手，见 [Git
    配置](0112_Tools_Git_config.md)。
5.  **性能慢**：避免通过网络文件系统打开大项目；Windows 容器里把代码放在容器卷/WSL 文件系统而非 `/mnt/c`。
6.  **多人共用一台服务器**：每人一个用户，注意端口与资源冲突，见 [VS Code
    扩展与设置同步](0488_Tools_VSCode_Extensions.md)。

## 相关文章

  - [VS Code](0299_Windows_VSCode.md)
  - [VS Code 扩展与设置同步](0488_Tools_VSCode_Extensions.md)
  - [SSH Key](0123_Tools_Github_SSHKey.md)
  - [VS Code 调试配置](0537_Programing_Debug_VSCode.md)
