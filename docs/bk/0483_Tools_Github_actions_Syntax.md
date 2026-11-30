-----

| Title     | Tools Github actions Syntax                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:59Z`                               |
| Updated @ | `2026-11-30T19:31:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/483) |

-----

# workflow 语法

GitHub Actions 的工作流（workflow）是仓库里 `.github/workflows/*.yml` 的
[YAML](0140_Doc_YAML.md) 文件。理解它的**层级结构**与**表达式语法**，就能读懂和编写绝大多数 CI/CD
流程。Actions 概览见 [GitHub Actions](0122_Tools_Github_actions.md)。

## 层级结构

``` mermaid
flowchart TD
    W["workflow 工作流 一个 yml 文件"] --> O["on 触发事件"]
    W --> J1["job 作业 build"]
    W --> J2["job 作业 test needs build"]
    J1 --> S1["step 步骤 uses checkout"]
    J1 --> S2["step 步骤 run make"]
    J2 --> S3["step 步骤 run pytest"]
    J1 --> R["runs-on 运行环境"]
```

图中：一个 **workflow** 由**触发条件**与若干 **job** 组成；job 默认**并行**，用 `needs`
建立依赖；每个 job 在独立的 runner 上运行一系列 **step**（执行命令 `run` 或调用现成动作
`uses`）。

## 最小示例

``` yaml
name: CI                              # 显示名（可选）
on:                                   # 触发事件
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read                      # 最小权限原则
env:
  NODE_ENV: test                      # 工作流级环境变量

jobs:
  build:
    runs-on: ubuntu-latest            # 运行环境（runner 标签）
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4     # 使用现成 Action，@版本固定
      - name: Install
        run: npm ci
      - name: Test
        run: npm test
        env:
          CI: "true"                  # 步骤级环境变量
```

## 顶层关键字

| 关键字            | 作用                                |
| -------------- | --------------------------------- |
| `name`         | 工作流名称                             |
| `on`           | 触发事件，见下文“触发条件”                    |
| `env`          | 环境变量（工作流/job/step 三级，越内层优先）       |
| `permissions`  | `GITHUB_TOKEN` 的权限；默认可能较宽，建议显式最小化 |
| `concurrency`  | 并发控制：同组只运行一个，可取消旧运行               |
| `defaults.run` | 默认 shell 与工作目录                    |
| `jobs`         | 作业集合                              |

``` yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true            # 新提交到来时取消同分支未完成的旧运行，节省资源
defaults:
  run:
    shell: bash
    working-directory: ./app
```

## job 关键字

| 关键字                      | 作用                                                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `runs-on`                | runner：`ubuntu-latest`、`windows-latest`、`macos-latest`，或自托管标签，见 [自托管 Runner](0487_Tools_Github_actions_SelfHosted.md) |
| `needs`                  | 依赖的 job（等它成功后运行）；数组表示全部                                                                                               |
| `if`                     | 条件执行，如 `if: github.ref == 'refs/heads/main'`                                                                          |
| `strategy.matrix`        | 矩阵构建，见 [矩阵构建](0484_Tools_Github_actions_Matrix.md)                                                                    |
| `outputs`                | job 输出，供下游 job 使用                                                                                                     |
| `container` / `services` | 在容器中运行 / 启动数据库等服务容器                                                                                                   |
| `environment`            | 部署环境（可需审批、带环境级 Secrets）                                                                                               |
| `timeout-minutes`        | 超时                                                                                                                    |
| `continue-on-error`      | 失败不阻塞整体                                                                                                               |

``` yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.ver.outputs.version }}     # 暴露 step 输出
    steps:
      - uses: actions/checkout@v4
      - id: ver
        run: echo "version=$(cat VERSION)" >> "$GITHUB_OUTPUT"    # 设置 step 输出

  deploy:
    needs: build                                    # 依赖
    if: github.ref == 'refs/heads/main' && needs.build.result == 'success'
    runs-on: ubuntu-latest
    environment: production
    steps:
      - run: echo "deploying ${{ needs.build.outputs.version }}"
```

## step：run 与 uses

``` yaml
steps:
  - name: 运行命令
    run: |                                # 多行脚本
      echo "line1"
      make -j"$(nproc)"
    shell: bash                           # bash / pwsh / python / cmd
    working-directory: ./src
  - name: 使用 Action
    uses: actions/setup-python@v5         # owner/repo@ref
    with:                                 # 传给 Action 的输入
      python-version: "3.12"
      cache: pip                          # 见 缓存依赖
  - uses: ./.github/actions/my-action     # 本仓库的自定义 Action
  - uses: docker://alpine:3.20            # 直接用 Docker 镜像
```

**安全建议**：第三方 Action 固定到**完整 commit SHA**（`uses:
actions/checkout@<40位哈希>`）防止供应链攻击；官方动作至少固定大版本。

## 触发条件

``` yaml
on:
  push:
    branches: [main, "release/**"]        # 分支过滤，支持通配
    tags: ["v*.*.*"]
    paths: ["src/**", "!docs/**"]         # 仅这些路径变化才触发
  pull_request:
    types: [opened, synchronize, reopened]
  schedule:
    - cron: "0 2 * * 1-5"                 # 定时（UTC），语法同 crontab
  workflow_dispatch:                      # 手动触发，可带输入
    inputs:
      env: { description: "环境", required: true, default: staging, type: choice, options: [staging, prod] }
  workflow_call:                          # 被其他 workflow 复用
  release:
    types: [published]
  issues:
    types: [opened, edited, labeled]      # 本 wiki 的 issue 同步即用此类事件
```

## 表达式与上下文

`${{ ... }}` 中可用**上下文**与**函数**：

| 上下文       | 内容            | 例子                                                                               |
| --------- | ------------- | -------------------------------------------------------------------------------- |
| `github`  | 事件与仓库信息       | `github.sha`、`github.ref_name`、`github.actor`、`github.event.pull_request.number` |
| `env`     | 环境变量          | `env.NODE_ENV`                                                                   |
| `secrets` | 密钥            | `secrets.DEPLOY_KEY`（日志中自动打码）                                                    |
| `vars`    | 配置变量          | `vars.REGION`                                                                    |
| `matrix`  | 矩阵当前值         | `matrix.os`                                                                      |
| `needs`   | 依赖 job 的输出与结果 | `needs.build.outputs.version`                                                    |
| `steps`   | 前面步骤的输出       | `steps.ver.outputs.version`                                                      |
| `runner`  | runner 信息     | `runner.os`、`runner.temp`                                                        |

| 函数                                                     | 作用            |
| ------------------------------------------------------ | ------------- |
| `contains(a, b)`、`startsWith`、`endsWith`               | 字符串/数组判断      |
| `format('{0}-{1}', a, b)`                              | 格式化           |
| `toJSON()`、`fromJSON()`                                | JSON 转换（动态矩阵） |
| `hashFiles('**/package-lock.json')`                    | 文件哈希，用于缓存 key |
| `success()` / `failure()` / `always()` / `cancelled()` | 状态函数，用于 `if`  |

``` yaml
- name: 失败时上传日志
  if: failure()                           # 前面步骤失败才运行
  uses: actions/upload-artifact@v4
  with: { name: logs, path: logs/ }
- name: 总是清理
  if: always()
  run: ./cleanup.sh
```

## 环境文件与命令

``` bash
echo "name=value" >> "$GITHUB_OUTPUT"       # 设置 step 输出
echo "MY_VAR=hello" >> "$GITHUB_ENV"        # 设置后续步骤的环境变量
echo "/opt/tool/bin" >> "$GITHUB_PATH"      # 追加 PATH
echo "### 构建摘要" >> "$GITHUB_STEP_SUMMARY"   # 在运行页面显示 Markdown 摘要
echo "::warning file=app.py,line=10::注意"  # 工作流命令：注释警告
echo "::add-mask::$SECRET"                  # 掩码敏感值
```

## 复用

  - **可复用工作流**：`on: workflow_call` + 调用方 `uses:
    org/repo/.github/workflows/ci.yml@main`；
  - **复合 Action**（`action.yml`，`runs: using: composite`）与
    **JavaScript/Docker Action**；
  - 模板仓库与组织级 `.github` 仓库的启动工作流。

## 常见问题

1.  **YAML 缩进错误/不触发**：用编辑器的 Actions 扩展或 `actionlint` 校验；注意 `on:` 在 YAML
    1.1 里 `on` 可能被当布尔，GitHub 已处理。
2.  **`${{ }}` 里引号**：字符串用单引号 `'text'`；比较用 `==`。
3.  **PR 来自 fork 时 `secrets` 为空**：安全设计；用 `pull_request_target` 要非常小心。
4.  **`if` 里直接写表达式**：可省略 `${{ }}`，但以 `!` 开头时必须用 `${{ }}`。
5.  **job 间传文件**：用 artifacts，见
    [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)。
6.  **调试**：设置 secret `ACTIONS_STEP_DEBUG=true`，或本地 `act` 运行。

## 相关文章

  - [矩阵构建](0484_Tools_Github_actions_Matrix.md)
  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)
  - [自托管 Runner](0487_Tools_Github_actions_SelfHosted.md)
