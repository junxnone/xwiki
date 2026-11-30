-----

| Title     | Tools Github actions SelfHosted                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:26Z`                               |
| Updated @ | `2026-11-30T19:38:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/487) |

-----

# 自托管 Runner

GitHub Actions 默认使用 **GitHub 托管的 Runner**（临时虚拟机，2\~4
核，按分钟计费/配额）。需要**特殊硬件**（GPU、ARM、FPGA、嵌入式板）、**内网资源**（私有仓库、数据库）、**更高性能/更低成本**、或**固定环境**时，可以注册**自托管
Runner（self-hosted runner）**：你自己的机器主动连接 GitHub 领取并执行作业。GitLab 的对应概念见
[GitLab Runner](0482_Tools_Gitlab_Runner.md)。

## 工作方式

``` mermaid
flowchart LR
    G["GitHub Actions 服务 作业队列"] <-->|"Runner 出站 HTTPS 长轮询 领取作业"| R["自托管 Runner 你的机器 runner 服务"]
    R --> W["执行 job 的 steps 工作目录 _work"]
    W -->|"日志 状态 artifact"| G
```

图中：Runner 只需要**出站**访问 GitHub（443），不需要开放入站端口，所以可部署在内网、NAT
后；收到匹配的作业后在本机执行，结果回传。

在 workflow 里通过 **`runs-on` 标签**选择：

``` yaml
jobs:
  train:
    runs-on: [self-hosted, linux, x64, gpu]       # 必须同时匹配所有标签
    steps:
      - uses: actions/checkout@v4
      - run: nvidia-smi && python train.py
```

## 安装与注册

仓库（或组织）→ Settings → Actions → Runners → **New self-hosted
runner**，页面给出命令：

``` bash
mkdir actions-runner && cd actions-runner
curl -o actions-runner-linux-x64.tar.gz -L https://github.com/actions/runner/releases/download/v2.x.y/actions-runner-linux-x64-2.x.y.tar.gz
tar xzf actions-runner-linux-x64.tar.gz
./config.sh --url https://github.com/OWNER/REPO --token <注册令牌> \
            --name build-01 --labels gpu,x64 --work _work     # 注册令牌有效期约 1 小时
./run.sh                                                       # 前台运行（测试）
# 安装为系统服务，见 systemctl
sudo ./svc.sh install && sudo ./svc.sh start && sudo ./svc.sh status
./config.sh remove --token <令牌>                              # 注销
```

注册层级：

| 层级 | 谁能用                                     |
| -- | --------------------------------------- |
| 仓库 | 仅该仓库                                    |
| 组织 | 组织内仓库，可用 **Runner 组**限制哪些仓库/workflow 可用 |
| 企业 | 企业内的组织                                  |

服务管理见
[systemctl](https://junxnone.github.io/linux/#/0186_Tools_OS_systemctl)；系统要求：Linux
x64/ARM64/ARM、Windows、macOS，需要 Git。

## 临时（ephemeral）与自动伸缩

| 模式                                 | 说明                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| **持久** Runner                      | 长期运行，多个作业复用同一环境；速度快（缓存留存），但**环境会被污染**，作业间可能互相影响                              |
| **临时（`--ephemeral`）**              | 每执行**一个作业就自动注销并销毁**，下次重新创建，环境干净，**推荐**，尤其公开仓库                                |
| **Actions Runner Controller（ARC）** | 在 Kubernetes 里按作业数**自动伸缩** Runner Pod                                        |
| 云上自动伸缩                             | AWS/Azure/GCP + 脚本或第三方（`philips-labs/terraform-aws-github-runner`、`runs-on`） |
| 更大 GitHub 托管 Runner                | 官方的付费大机型，免运维                                                                 |

``` bash
./config.sh --url ... --token ... --ephemeral --unattended --replace
```

## 安全注意（非常重要）

| 风险                         | 说明与措施                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------- |
| **公开仓库的 PR 会在你的机器上执行任意代码** | **不要在公开仓库使用持久自托管 Runner**；若必须，限制只对协作者的 PR 运行、使用临时 Runner、隔离网络                      |
| 持久环境残留                     | 上一个作业的文件、凭据、后台进程可能影响下一个；用临时 Runner 或容器隔离                                           |
| 最小权限账户                     | Runner 用普通用户运行，不要 root，不要加入 `docker` 组（等同 root）                                    |
| 网络隔离                       | Runner 放独立网段/VLAN，限制访问内网敏感资源                                                       |
| Secrets                    | 只在需要的 job 使用，环境级 Secrets + 审批，见 [workflow 语法](0483_Tools_Github_actions_Syntax.md) |
| 更新                         | Runner 版本需要保持最新（过旧会被拒绝），默认自动更新                                                     |
| Runner 组策略                 | 限定哪些仓库与 workflow 可使用                                                               |

## 运维

``` bash
journalctl -u actions.runner.* -f            # 服务日志，见 journalctl
tail -f _diag/Runner_*.log                   # Runner 自身日志
df -h _work ; docker system prune -af        # 清理工作目录与 Docker 缓存（持久 Runner 需定期）
gh api repos/OWNER/REPO/actions/runners --jq '.runners[] | {name, status, busy}'   # 查看 Runner 状态，见 gh CLI
```

| 现象                | 处理                                                 |
| ----------------- | -------------------------------------------------- |
| Runner 显示 Offline | 服务未运行、网络/代理问题（设置 `HTTPS_PROXY`，写入 `.env`）、令牌过期     |
| 作业一直 `Queued`     | 没有匹配标签的在线 Runner                                   |
| 磁盘满               | 定期清理 `_work`、Docker；使用临时 Runner                    |
| 构建环境不一致           | 在 job 中使用 `container:` 指定镜像，保证环境                   |
| 需要 Docker         | 安装 Docker 并让 Runner 用户可访问（权衡安全）或使用 rootless/Podman |

## 代理与内网环境

``` bash
# 在 Runner 目录的 .env 文件中
HTTPS_PROXY=http://proxy.corp:913
NO_PROXY=localhost,127.0.0.1,.corp
# 重启服务使其生效
sudo ./svc.sh stop && sudo ./svc.sh start
```

代理见 [Git 代理](0113_Tools_Git_config_proxy.md)；Runner 需要能访问
`github.com`、`api.github.com`、`*.actions.githubusercontent.com` 等域名。

## 何时选择

| 需求                      | 选择                    |
| ----------------------- | --------------------- |
| 通用构建测试                  | GitHub 托管 Runner（零运维） |
| GPU / ARM / 嵌入式板 / 特殊硬件 | **自托管**               |
| 访问内网资源                  | 自托管（或 VPN/OIDC）       |
| 大量构建分钟、成本敏感             | 自托管或更大托管机型对比成本        |
| 需要预装大型依赖/缓存             | 自托管 + 持久缓存（权衡干净度）     |
| 公开仓库                    | 托管 Runner；自托管需严格隔离    |

## 相关文章

  - [GitLab Runner](0482_Tools_Gitlab_Runner.md)
  - [workflow 语法](0483_Tools_Github_actions_Syntax.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
