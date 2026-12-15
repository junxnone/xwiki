-----

| Title     | Tools Gitlab SelfHosted                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:22Z`                               |
| Updated @ | `2026-12-15T10:02:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/863) |

-----

# 自托管 GitLab

GitLab 提供社区版（CE）与企业版（EE）可自行部署的安装包。自托管适合**代码不能出内网**、需要深度定制或与内部系统（LDAP、内网
CI）集成的团队。

## 部署方式

| 方式          | 说明                         | 适合      |
| ----------- | -------------------------- | ------- |
| Omnibus 安装包 | 官方推荐，一个包含所有组件的 deb/rpm     | 大多数场景   |
| Docker 镜像   | `gitlab/gitlab-ce`，便于迁移与升级 | 快速部署、测试 |
| Helm Chart  | Kubernetes 云原生部署           | 大规模、高可用 |
| 源码安装        | 手动安装各组件                    | 不推荐     |

## 资源要求（参考）

| 用户规模      | 建议配置                       |
| --------- | -------------------------- |
| 约 100 用户  | 4 核 / 8 GB 起               |
| 约 1000 用户 | 8 核 / 16 GB 起              |
| 更多        | 拆分数据库、Gitaly、Redis，使用高可用架构 |

最低内存建议 **4GB**，因为 GitLab 包含 Rails 应用、Sidekiq、PostgreSQL、Redis、Gitaly
等多个组件。

## 使用 Docker 部署示例

``` yaml
# docker-compose.yml
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    hostname: gitlab.example.com
    restart: always
    ports:
      - "80:80"
      - "443:443"
      - "2222:22"
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://gitlab.example.com'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
    volumes:
      - ./config:/etc/gitlab
      - ./logs:/var/log/gitlab
      - ./data:/var/opt/gitlab
    shm_size: "256m"
```

首次启动需要几分钟，初始 root 密码位于 `/etc/gitlab/initial_root_password`（24 小时后自动删除）。

## 基本配置

核心配置文件 `/etc/gitlab/gitlab.rb`，修改后执行 `gitlab-ctl reconfigure`：

``` ruby
external_url 'https://gitlab.example.com'
gitlab_rails['smtp_enable'] = true            # 邮件通知
gitlab_rails['ldap_enabled'] = true           # LDAP 登录
nginx['ssl_certificate'] = "/etc/gitlab/ssl/gitlab.crt"
```

常用管理命令：

``` bash
gitlab-ctl status
gitlab-ctl restart
gitlab-ctl tail                # 查看日志
gitlab-rake gitlab:check       # 健康检查
```

## CI Runner

GitLab 本身不执行 CI 作业，需要注册 Runner，见 [GitLab
Runner](0482_Tools_Gitlab_Runner.md)。在自托管环境中，Runner 与 GitLab
同在内网，拉取代码与缓存都更快。

## 备份与恢复

``` bash
gitlab-backup create               # 备份仓库、数据库、上传文件
# 同时需要手动备份 /etc/gitlab/gitlab.rb 与 gitlab-secrets.json
gitlab-backup restore BACKUP=<时间戳>
```

要点：

  - `gitlab-secrets.json` 保存加密密钥，**丢失将无法恢复部分数据**（如 CI 变量），必须单独备份。
  - 备份前后版本必须**完全一致**。
  - 定期演练恢复，见 [备份与镜像](0842_Tools_Git_Mirror.md) 中对恢复演练的建议。

## 升级

  - 阅读官方的 **upgrade path**：不能随意跨大版本，必须按指定的中间版本逐步升级。
  - 升级前备份；先在测试环境验证。
  - Omnibus：`apt-get install gitlab-ce=<版本>`；Docker：更换镜像标签并重启。

## 安全加固

  - 全程使用 HTTPS，开启 2FA，禁用公开注册。
  - 限制管理员数量，定期审计。
  - 及时升级，关注安全公告。
  - SSH 端口与主机 SSH 冲突时改映射端口或修改主机 sshd 端口。

## 替代方案

资源有限的小团队可以考虑更轻量的 [Gitea / Gogs](0864_Tools_Git_Gitea.md)；不同平台的对比见
[代码托管平台对比](0868_Tools_Git_Platforms.md)。迁移到 GitLab 见
[迁移仓库与保留历史](0841_Tools_Git_Migrate.md)。

## Reference

  - [GitLab Docs - Install self-managed
    GitLab](https://docs.gitlab.com/ee/install/)
  - [GitLab Docs - Back up and
    restore](https://docs.gitlab.com/ee/administration/backup_restore/)
