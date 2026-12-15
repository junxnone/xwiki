-----

| Title     | Tools Github Codespaces                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:22Z`                               |
| Updated @ | `2026-12-15T10:02:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/859) |

-----

# Codespaces

Codespaces 是 GitHub 提供的**云端开发环境**：为仓库一键创建一台配置好的虚拟机（容器），在浏览器或本地 VS Code
里直接开发，无需在本机安装环境。

## 适用场景

  - 新成员入职：几分钟内得到一致的开发环境，免去环境搭建。
  - 临时贡献：不想在本机拉取大仓库、安装工具链。
  - 在平板或低配电脑上开发。
  - 评审 PR：直接在云端运行 PR 分支。
  - 教学与工作坊：每个人环境一致。

## 创建与使用

  - 仓库页面点击 `Code → Codespaces → Create codespace on main`。
  - 命令行：

<!-- end list -->

``` bash
gh codespace create --repo org/repo --branch main --machine standardLinux32gb
gh codespace list
gh codespace ssh
gh codespace code               # 用本地 VS Code 连接
gh codespace stop
gh codespace delete
```

  - 入口：浏览器里的 VS Code，或本地 VS Code 安装 GitHub Codespaces 扩展后连接，见 [VS Code
    Remote](0489_Tools_VSCode_Remote.md)。

## 开发容器配置 devcontainer

Codespaces 使用 **Dev Container** 规范，配置位于
`.devcontainer/devcontainer.json`：

``` json
{
  "name": "My Project",
  "image": "mcr.microsoft.com/devcontainers/python:3.12",
  "features": {
    "ghcr.io/devcontainers/features/node:1": { "version": "20" },
    "ghcr.io/devcontainers/features/docker-in-docker:2": {}
  },
  "postCreateCommand": "pip install -r requirements.txt",
  "forwardPorts": [8000],
  "customizations": {
    "vscode": {
      "extensions": ["ms-python.python", "esbenp.prettier-vscode"],
      "settings": { "python.defaultInterpreterPath": "/usr/local/bin/python" }
    }
  }
}
```

| 字段                      | 作用                             |
| ----------------------- | ------------------------------ |
| `image` / `build`       | 基础镜像，或自己的 Dockerfile           |
| `features`              | 可复用的工具包（Node、Docker、Git LFS 等） |
| `postCreateCommand`     | 创建后执行的初始化命令                    |
| `forwardPorts`          | 转发的端口，便于预览                     |
| `customizations.vscode` | 预装的扩展与设置                       |

这份配置在本地同样可用（VS Code 的 Dev Containers 扩展），不依赖 GitHub。

## 机器规格与计费

  - 规格从 2 核到 32/64 核，内存与存储随之增加。
  - 个人账号每月有免费额度（核心小时 + 存储），超出按量计费，组织可设置支出上限。
  - 空闲一段时间自动停止（默认 30 分钟），停止后不计算力费用，但仍占用存储。
  - 记得删除不再使用的 codespace。

## Secrets 与预构建

  - 在 `Settings → Codespaces → Secrets` 配置只对 Codespaces 可见的密钥，也可按仓库授权，见
    [Secrets 与环境](0871_Tools_Github_actions_Secrets.md)。
  - **Prebuilds**：提前在 CI 里构建好环境，创建 codespace 时直接使用，启动时间从分钟级缩短到数秒。
  - 个人偏好通过 **dotfiles** 仓库自动应用，见 [Git 管理配置文件
    dotfiles](0882_Tools_Git_Dotfiles.md)。

## 注意

  - 所有代码和数据在云端，注意企业合规；组织可限制可用的机器类型与仓库。
  - 网络依赖强，离线无法使用。
  - 默认使用仓库的权限，推送到别的仓库需要额外授权。
  - Codespaces 与 [自托管
    Runner](0487_Tools_Github_actions_SelfHosted.md)、CI 使用同一份
    devcontainer，可保证开发与构建环境一致。

## Reference

  - [GitHub Docs - Codespaces](https://docs.github.com/en/codespaces)
  - [Development Containers](https://containers.dev/)
