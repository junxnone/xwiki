-----

| Title     | Tools Gitlab Runner                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:54Z`                               |
| Updated @ | `2026-11-30T19:31:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/482) |

-----

# GitLab Runner

**GitLab Runner** 是执行 GitLab CI/CD **作业（job）**的代理程序：GitLab 服务器只负责调度，真正跑
`.gitlab-ci.yml` 里脚本的是 Runner。Runner 可以装在**你自己的机器**上（自托管），也可以用
GitLab.com 提供的共享 Runner。流水线语法见 [GitLab
CI/CD](0134_Tools_Gitlab_CICD.md)，平台概览见
[GitLab](0133_Tools_Gitlab.md)。

## 架构

``` mermaid
flowchart LR
    G["GitLab 服务器 流水线与作业队列"] <-->|"Runner 主动轮询 HTTPS 长连接 领取作业 回传日志"| R["GitLab Runner 进程 常驻"]
    R --> E1["Shell executor 直接在主机运行"]
    R --> E2["Docker executor 每个作业一个容器"]
    R --> E3["Kubernetes executor 每个作业一个 Pod"]
    R --> E4["Docker Machine 或 VM executor 虚拟机"]
```

图中：Runner **主动连接 GitLab 拉取作业**（出站连接，因此内网机器不需要开放入站端口），按配置的
**executor**（执行器）在不同环境里运行脚本，日志与制品回传服务器。

## 安装与注册

``` bash
# 安装（Linux，官方仓库）
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
sudo apt install gitlab-runner
gitlab-runner --version

# 注册（新版：在 GitLab 界面 Settings → CI/CD → Runners 创建 Runner，得到 authentication token glrt-xxx）
sudo gitlab-runner register \
  --url https://gitlab.example.com \
  --token glrt-xxxxxxxxxxxx \
  --executor docker \
  --docker-image alpine:latest \
  --description "build-runner-01"
sudo gitlab-runner list ; sudo gitlab-runner status
sudo gitlab-runner verify
sudo systemctl restart gitlab-runner          # 服务管理见 systemctl
```

注册后配置写入 `/etc/gitlab-runner/config.toml`（系统服务方式）。旧的 registration token
方式已弃用，新版使用在界面创建 Runner 后得到的 **authentication token**。

## Runner 类型与范围

| 类型              | 说明                                            |
| --------------- | --------------------------------------------- |
| **共享（Shared）**  | 实例管理员提供，所有项目可用；GitLab.com 的共享 Runner 按分钟计费/配额 |
| **群组（Group）**   | 属于某个 Group，其下所有项目可用                           |
| **项目（Project）** | 仅供某个项目                                        |

用\*\*标签（tags）\*\*选择 Runner：

``` yaml
# .gitlab-ci.yml
build-gpu:
  tags: [gpu, linux]          # 只在带这些标签的 Runner 上运行
  script: [./train.sh]
```

## config.toml 常用配置

``` toml
concurrent = 4                        # 本 Runner 全局最大并发作业数
check_interval = 3

[[runners]]
  name = "build-runner-01"
  url = "https://gitlab.example.com"
  token = "glrt-xxxx"
  executor = "docker"
  limit = 2                           # 该 runner 同时最多 2 个作业
  [runners.docker]
    image = "ubuntu:24.04"
    privileged = false                # 需要 docker-in-docker 时才设 true（有安全风险）
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]   # 绑定 socket 方式构建镜像
    pull_policy = ["if-not-present"]
    shm_size = 0
  [runners.cache]
    Type = "s3"                       # 分布式缓存（多 Runner 共享），见 缓存依赖
```

| executor                           | 隔离性   | 说明                                                                                               |
| ---------------------------------- | ----- | ------------------------------------------------------------------------------------------------ |
| `shell`                            | 差     | 直接在主机上运行，环境污染风险高，适合需要特定硬件/环境；每个 job 用 `gitlab-runner` 用户                                         |
| `docker`                           | **好** | 每个作业新容器，镜像可指定，**最常用**，见 [Docker](https://junxnone.github.io/linux/#/0295_Linux_Container_Docker) |
| `docker-autoscaler`/`instance`     | 好     | 云上自动伸缩 VM                                                                                        |
| `kubernetes`                       | 好     | 每个作业一个 Pod，适合已有 K8s 集群                                                                           |
| `ssh` / `virtualbox` / `parallels` | 视情况   | 特殊场景                                                                                             |

## 安全与运维

1.  **不要在公共项目的 Runner 上使用 `privileged` 与 docker.sock 绑定**：任何人提交 MR
    都可能执行代码；对 fork MR 默认不使用受保护变量。
2.  使用 **Protected** Runner 只运行受保护分支/标签；敏感变量标记 Masked/Protected。
3.  **隔离**：为不同团队/安全域使用不同 Runner；shell executor 的 Runner 要最小权限。
4.  **清理**：Docker 作业遗留镜像与卷，定期 `docker system prune`，或使用 Runner 的 cleanup
    配置。
5.  **升级**：保持 Runner 版本与 GitLab 主版本匹配（次要版本差距不宜过大）。
6.  **监控**：Runner 暴露 Prometheus 指标（`listen_address`），观察排队时间、并发。

## 排错

``` bash
sudo gitlab-runner --debug run         # 前台调试日志
sudo journalctl -u gitlab-runner -f    # 服务日志，见 journalctl
sudo gitlab-runner verify              # 与服务器连通性与 token 是否有效
```

| 现象                                                     | 原因                                                                 |
| ------------------------------------------------------ | ------------------------------------------------------------------ |
| 作业一直 `pending`，提示 `stuck, no active runners`           | 没有匹配标签的在线 Runner；检查 tags 与 Runner 是否在线/启用                          |
| `ERROR: Job failed: execution took longer than 1h0m0s` | 超时，调大 `timeout`                                                    |
| `Cannot connect to the Docker daemon`                  | docker executor 需要访问 Docker；DinD 需要 `privileged` 与服务 `docker:dind` |
| `x509: certificate signed by unknown authority`        | 自签名证书，配置 `tls-ca-file`                                             |
| 缓存没生效                                                  | cache key/路径错误，或多 Runner 没有共享缓存                                    |
| `fatal: could not read Username`                       | 私有依赖需要 `CI_JOB_TOKEN` 或 deploy key                                 |

与 GitHub 的对比：GitLab Runner 对应 [自托管
Runner](0487_Tools_Github_actions_SelfHosted.md)（GitHub Actions
self-hosted runner），概念几乎相同。

## 相关文章

  - [GitLab CI/CD](0134_Tools_Gitlab_CICD.md)
  - [GitLab](0133_Tools_Gitlab.md)
  - [自托管 Runner](0487_Tools_Github_actions_SelfHosted.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
