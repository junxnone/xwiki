-----

| Title     | Tools Git AutoRelease                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:51Z`                               |
| Updated @ | `2026-12-15T10:02:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/874) |

-----

# 自动化发布与版本号

把发布过程自动化，能让发布从“紧张的手工仪式”变成“例行的、低风险的日常操作”。自动化的核心是：**由提交历史推导版本号和变更日志，由标签触发构建与发布**。

## 自动化链路

    合并到 main（Conventional Commits）
            │
            ▼
    工具计算下一个版本号（feat → minor，fix → patch，BREAKING → major）
            │
            ▼
    生成 CHANGELOG ─> 创建 tag vX.Y.Z ─> 创建 GitHub Release
            │
            ▼
    CI 由 tag 触发：构建、测试、打包、发布到 npm / PyPI / ghcr / 官网

前提是规范的提交信息，见 [Conventional
Commits](0469_Tools_Git_ConventionalCommits.md)，版本号规则见 [语义化版本与 Tag
策略](0814_Tools_Git_SemVer.md)。

## 方案对比

| 工具                         | 特点                                       | 适合          |
| -------------------------- | ---------------------------------------- | ----------- |
| **release-please**（Google） | 自动维护一个“发布 PR”，合并该 PR 即发布；多语言、支持 monorepo | 希望保留人工确认的团队 |
| **semantic-release**       | 完全自动：合并即发布                               | 持续交付、npm 库  |
| **changesets**             | 开发者手写变更说明文件，适合 monorepo 的多包版本            | JS 多包仓库     |
| **git-cliff + 脚本**         | 只生成日志，版本与发布自己控制                          | 轻量定制        |
| 手工打 tag                    | 最简单                                      | 小项目、低频发布    |

## release-please 示例

``` yaml
# .github/workflows/release-please.yml
name: release-please
on:
  push:
    branches: [main]
permissions:
  contents: write
  pull-requests: write
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v4
        with:
          release-type: node           # python、go、simple 等
```

工作方式：每次合并到 main，它根据提交更新一个 “chore: release x.y.z” 的 PR，里面是新版本号与
CHANGELOG；**合并这个 PR 就会打标签并创建 Release**。

## 由标签触发的发布流水线

``` yaml
name: publish
on:
  push:
    tags: ["v*.*.*"]
permissions:
  contents: write
  id-token: write          # 用于 npm provenance / OIDC 发布
jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, registry-url: "https://registry.npmjs.org" }
      - run: npm ci && npm test && npm run build
      - run: npm publish --provenance
        env: { NODE_AUTH_TOKEN: "${{ secrets.NPM_TOKEN }}" }
      - uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
          files: dist/*
```

Release 与附件见 [Releases 与
Assets](0481_Tools_Github_Releases.md)，容器镜像与包的发布见
[GitHub Packages](0860_Tools_Github_Packages.md)。

## 避坑：让工具能推送

  - 用默认 `GITHUB_TOKEN` 创建的标签/Release，**不会触发**其他由 `push tag` 或 `release`
    触发的工作流。需要使用 PAT 或 [GitHub App](0857_Tools_Github_Apps.md) 令牌，参见
    [触发条件与事件](0869_Tools_Github_actions_Triggers.md)。
  - 受保护分支可能阻止机器人直接推送版本号提交；使用“发布 PR”模式（release-please）或给机器人开绕过权限，见
    [分支保护](0813_Tools_Git_Codeowners.md)。
  - 浅克隆会让工具算错版本，需要 `fetch-depth: 0`，见 [CI
    中的克隆](0852_Tools_Git_CIClone.md)。

## 版本号来源的一致性

版本号会出现在多个地方（`package.json`、`pyproject.toml`、代码常量、镜像标签）。让**标签作为唯一来源**，其余由构建过程注入；或由工具统一修改并提交。

``` bash
git describe --tags --always --dirty       # 无标签时的开发版本号
```

## 发布前检查与回滚

  - 预发布版本（`-rc.1`）先在预发环境验证。
  - 发布流程要幂等，可重复运行；已发布的版本不能覆盖，修复发新版本。
  - 保留回滚路径：旧版本制品仍可用，或使用 `git revert` 后发布补丁版本，见
    [撤销已推送的提交](0795_Tools_Git_UndoPushed.md)。

## Reference

  - [release-please](https://github.com/googleapis/release-please)
  - [semantic-release](https://semantic-release.gitbook.io/)
  - [changesets](https://github.com/changesets/changesets)
