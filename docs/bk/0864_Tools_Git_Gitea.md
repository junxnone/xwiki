-----

| Title     | Tools Git Gitea                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:24Z`                               |
| Updated @ | `2026-12-15T10:02:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/864) |

-----

# Gitea 与 Gogs 自托管

当 GitLab 对你而言过于臃肿，又希望自托管一个 Git 服务时，**Gitea**、**Gogs** 以及 Gitea 的分支
**Forgejo** 是轻量级的选择：单个 Go 二进制文件，几十 MB 内存即可运行。

## 对比

|              | Gitea                               | Gogs          | Forgejo         | GitLab CE |
| ------------ | ----------------------------------- | ------------- | --------------- | --------- |
| 语言           | Go                                  | Go            | Go（Gitea 分支）    | Ruby / Go |
| 资源占用         | 很低（树莓派可运行）                          | 极低            | 很低              | 高（4GB+）   |
| 安装           | 单二进制 / Docker                       | 单二进制 / Docker | 单二进制 / Docker   | 多组件       |
| Pull Request | 有                                   | 有             | 有               | 有（MR）     |
| CI/CD        | Gitea Actions（兼容 GitHub Actions 语法） | 无             | Forgejo Actions | 内置，功能最全   |
| 包仓库          | 有（多种）                               | 无             | 有               | 有         |
| 项目活跃度        | 高                                   | 低，维护缓慢        | 高               | 高         |

新部署优先 Gitea 或 Forgejo；Gogs 更新很慢，已有部署可平滑迁移到 Gitea。

## 用 Docker 快速部署 Gitea

``` yaml
services:
  gitea:
    image: gitea/gitea:latest
    restart: always
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=sqlite3
    volumes:
      - ./gitea:/data
      - /etc/localtime:/etc/localtime:ro
    ports:
      - "3000:3000"      # Web
      - "2222:22"        # SSH
```

浏览器访问 `http://host:3000` 完成初始化向导。数据库可选 SQLite（小团队足够）、MySQL、PostgreSQL。

## 主要功能

  - 仓库、组织与团队、权限、Issue、Wiki、里程碑、项目看板。
  - Pull Request 评审、分支保护、Webhook。
  - **Gitea Actions**：与 GitHub Actions 语法基本兼容，用 `act_runner`
    执行，可复用现有工作流，见 [workflow
    语法](0483_Tools_Github_actions_Syntax.md)。
  - 内置包注册表（Docker、npm、PyPI、Maven 等）。
  - 迁移功能：可以从 GitHub、GitLab、Gogs 导入仓库、Issue、PR、Wiki。

## 配置要点

配置文件 `app.ini`：

``` ini
[server]
DOMAIN = git.example.com
ROOT_URL = https://git.example.com/
SSH_PORT = 2222

[service]
DISABLE_REGISTRATION = true       # 关闭公开注册

[security]
INSTALL_LOCK = true
```

  - 用反向代理（Nginx / Caddy）提供 HTTPS。
  - SSH 与宿主机 22 端口冲突时，映射为其他端口，或使用 SSH 直通。
  - 对接 LDAP / OAuth2 实现统一登录。

## 备份

``` bash
gitea dump -c /etc/gitea/app.ini        # 导出仓库、数据库、配置
```

同样要演练恢复，见 [备份与镜像](0842_Tools_Git_Mirror.md)。

## 作为镜像或备份站

Gitea 支持**仓库镜像**：定期从 GitHub 拉取（Pull mirror）或向外推送（Push
mirror），可用作国内加速或灾备。

## 适用场景

  - 个人或小团队的私有代码托管。
  - 内网环境、资源受限的设备。
  - 需要与 GitHub Actions 语法兼容的轻量 CI。

规模较大、需要企业级功能（高级审批、合规、安全扫描）时，参考 [自托管
GitLab](0863_Tools_Gitlab_SelfHosted.md)；需要强制评审流程的场景见 [Gerrit
代码评审](0865_Tools_Git_Gerrit.md)。

## Reference

  - [Gitea Docs](https://docs.gitea.com/)
  - [Forgejo](https://forgejo.org/)
  - [Gogs](https://gogs.io/)
