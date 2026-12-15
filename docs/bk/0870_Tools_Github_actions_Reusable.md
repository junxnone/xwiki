-----

| Title     | Tools Github actions Reusable                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:43Z`                               |
| Updated @ | `2026-12-15T10:02:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/870) |

-----

# 复用 workflow 与自定义 Action

当多个仓库或工作流里出现重复的步骤时，应该抽象复用。GitHub Actions 提供三种机制：**可复用工作流（Reusable
workflow）**、**组合 Action（Composite action）**、以及 **JavaScript / Docker
Action**。

## 如何选择

|           | 可复用工作流                    | 组合 Action       | JavaScript / Docker Action |
| --------- | ------------------------- | --------------- | -------------------------- |
| 复用粒度      | 整个 job（含 runner 选择）       | 若干 step         | 一个 step                    |
| 定义位置      | `.github/workflows/*.yml` | `action.yml`    | `action.yml` + 代码          |
| 调用方式      | `jobs.<id>.uses`          | `steps[*].uses` | `steps[*].uses`            |
| 能否含多个 job | 是                         | 否               | 否                          |
| 复杂逻辑      | 靠 YAML                    | 靠 shell 脚本      | 任意代码                       |
| 适合        | 标准化整个流水线                  | 封装一组常用步骤        | 需要复杂逻辑或调用 API              |

## 可复用工作流

被调用方声明 `workflow_call`：

``` yaml
# .github/workflows/build.yml（在 org/shared-workflows 仓库）
name: Reusable build
on:
  workflow_call:
    inputs:
      node-version:
        type: string
        default: "20"
    secrets:
      NPM_TOKEN:
        required: false
    outputs:
      artifact-name:
        value: ${{ jobs.build.outputs.name }}

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      name: ${{ steps.pack.outputs.name }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: "${{ inputs.node-version }}" }
      - run: npm ci && npm run build
      - id: pack
        run: echo "name=dist-${{ github.sha }}" >> "$GITHUB_OUTPUT"
```

调用方：

``` yaml
jobs:
  ci:
    uses: org/shared-workflows/.github/workflows/build.yml@v1
    with:
      node-version: "22"
    secrets: inherit            # 或显式传递 secrets
```

要点：

  - 同仓库引用：`uses: ./.github/workflows/build.yml`。
  - 跨仓库引用时**固定到标签或提交 SHA**（如 `@v1`），不要用 `@main`。
  - 可复用工作流最多嵌套 4 层。
  - `secrets: inherit` 把调用方的所有 Secrets 传下去，权限较大，谨慎使用，见 [Secrets
    与环境](0871_Tools_Github_actions_Secrets.md)。
  - 私有仓库的可复用工作流，需在其 `Settings → Actions → Access` 中允许其他仓库访问。

## 组合 Action

``` yaml
# .github/actions/setup-project/action.yml
name: Setup project
description: 检出代码并安装依赖
inputs:
  node-version:
    default: "20"
runs:
  using: composite
  steps:
    - uses: actions/setup-node@v4
      with:
        node-version: ${{ inputs.node-version }}
        cache: npm
    - run: npm ci
      shell: bash               # 组合 Action 中 run 步骤必须声明 shell
```

使用：

``` yaml
steps:
  - uses: actions/checkout@v4
  - uses: ./.github/actions/setup-project
    with: { node-version: "22" }
```

## JavaScript Action

适合需要调用 GitHub API、处理复杂逻辑的场景：

``` yaml
# action.yml
name: Hello
inputs:
  who: { default: world }
runs:
  using: node20
  main: dist/index.js
```

``` js
const core = require('@actions/core');
const who = core.getInput('who');
core.info(`Hello ${who}`);
core.setOutput('time', new Date().toISOString());
```

发布时需要把依赖打包进 `dist/`（使用 `ncc`），或提交 `node_modules`。Docker Action 则在 `runs`
里指定 `image: Dockerfile`，只能在 Linux Runner 运行，启动稍慢。

## 发布与版本管理

  - 在仓库打语义化标签 `v1.2.3`，并维护一个**浮动的主版本标签** `v1`，指向最新的
    `v1.x.y`，让调用方自动获得兼容更新，参考 [语义化版本与 Tag
    策略](0814_Tools_Git_SemVer.md)。
  - 公开发布到 Marketplace 需要在仓库 Releases 页面勾选发布选项，并补充 `branding`。
  - 撰写清晰的输入、输出文档和示例。

## 安全

  - 调用第三方 Action 时，固定到**提交 SHA**，并配合 Dependabot 更新，见 [Dependabot
    与密钥扫描](0858_Tools_Github_Dependabot.md)。
  - 不要在复用组件里把输入直接拼进脚本，避免注入：用环境变量传递。

<!-- end list -->

``` yaml
- run: echo "$TITLE"
  env:
    TITLE: ${{ github.event.pull_request.title }}     # 而非直接 ${{ }} 内插到 run 里
```

## Reference

  - [GitHub Docs - Reusing
    workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
  - [GitHub Docs - Creating
    actions](https://docs.github.com/en/actions/creating-actions)
