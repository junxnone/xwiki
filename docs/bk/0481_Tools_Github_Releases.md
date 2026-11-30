-----

| Title     | Tools Github Releases                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:49Z`                               |
| Updated @ | `2026-11-30T19:31:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/481) |

-----

# Releases

**GitHub Release** 是把仓库的某个 **tag** 包装成一次**正式发布**：带版本说明（Release
Notes）、可下载的**二进制附件（Assets）**、自动生成的源码压缩包。用户在仓库右侧 "Releases"
就能下载稳定版本，工具（`gh release download`、安装脚本、包管理器）也靠它获取制品。

## Release、Tag 与 Assets

``` mermaid
flowchart LR
    C["提交 a1b2c3d"] --> T["Tag v1.2.0 见 tag 文章"]
    T --> R["Release v1.2.0 标题 说明 Pre-release 标志"]
    R --> S["自动生成 Source code zip 与 tar.gz"]
    R --> A["上传的 Assets 安装包 二进制 校验和"]
```

图中：Release 建立在 **tag** 之上（见 [tag](0116_Tools_Git_tag.md)）；GitHub 自动为 tag
提供源码压缩包，你还可以上传**自己构建的制品**作为附件。

| 概念                 | 说明                                         |
| ------------------ | ------------------------------------------ |
| **Tag**            | 指向提交的标签，标记版本；Release 必须关联一个 tag（可在创建时一并创建） |
| **Release notes**  | 变更说明：新功能、修复、破坏性变更、升级指南；可自动生成               |
| **Assets**         | 附件，单个最大 2 GiB，数量不限                         |
| **Pre-release**    | 预发布（alpha/beta/rc）标记，不会被当作"最新"             |
| **Latest**         | 最新正式版（`releases/latest` 指向它）               |
| **Draft**          | 草稿，未公开，用于准备说明与上传                           |
| Immutable releases | 发布后锁定 tag 与资产，防篡改（新特性）                     |

## 创建 Release

``` bash
# 1. 打标签（语义化版本）
git tag -a v1.2.0 -m "Release 1.2.0" && git push origin v1.2.0

# 2. 命令行创建（gh CLI）
gh release create v1.2.0 dist/app-linux.tar.gz dist/app-win.zip dist/SHA256SUMS \
    --title "v1.2.0" --generate-notes            # 自动生成说明：基于合并的 PR 与贡献者
gh release create v1.3.0-rc1 --prerelease --notes "候选版本"
gh release create v2.0.0 --draft --notes-file CHANGELOG.md     # 草稿
gh release upload v1.2.0 extra.zip --clobber     # 追加/覆盖附件
gh release edit v1.2.0 --latest                  # 设为最新
gh release delete v1.2.0 --yes --cleanup-tag     # 删除并同时删 tag
gh release list
gh release view v1.2.0
gh release download v1.2.0 --pattern "*.tar.gz" --dir ./dl     # 下载附件
```

网页：仓库 → Releases → **Draft a new release** → 选择/新建 tag → Generate
release notes → 上传文件 → Publish。命令行详情见 [gh
CLI](0478_Tools_Github_CLI.md)。

## 自动生成 Release Notes

`--generate-notes`（或网页的 Generate）会按**合并的 PR 标题**和**标签**分类。用
`.github/release.yml` 定制分类：

``` yaml
changelog:
  exclude:
    labels: [ignore-for-release, dependencies]
  categories:
    - title: 🚀 新功能
      labels: [feature, enhancement]
    - title: 🐛 修复
      labels: [bug]
    - title: 📚 文档
      labels: [documentation]
    - title: 其他
      labels: ["*"]
```

PR 有规范的标题与标签（见 [提交信息规范](0469_Tools_Git_ConventionalCommits.md)、[Issues 与
Projects](0479_Tools_Github_Issues.md)），说明才有价值。更高级的方案是 **release-please
/ semantic-release**：根据提交类型**自动决定版本号、写 CHANGELOG、创建 Release**。

## 用 Actions 自动发布

推送 tag 时构建并创建 Release：

``` yaml
name: release
on:
  push:
    tags: ["v*.*.*"]
permissions:
  contents: write                  # 创建 Release 需要写权限
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v4
      - run: make dist
      - uses: actions/upload-artifact@v4
        with: { name: dist-${{ matrix.os }}, path: dist/* }
  publish:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { path: dist, merge-multiple: true }
      - name: Checksums
        run: cd dist && sha256sum * > SHA256SUMS
      - name: Create release
        env: { GH_TOKEN: "${{ github.token }}" }
        run: gh release create "$GITHUB_REF_NAME" dist/* --generate-notes
```

产物传递见 [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)，矩阵见
[矩阵构建](0484_Tools_Github_actions_Matrix.md)，Actions 基础见 [GitHub
Actions](0122_Tools_Github_actions.md)、[workflow
语法](0483_Tools_Github_actions_Syntax.md)。

## 好的发布实践

| 实践                            | 说明                                                             |
| ----------------------------- | -------------------------------------------------------------- |
| **语义化版本** `MAJOR.MINOR.PATCH` | 破坏性变更升 MAJOR，新功能升 MINOR，修复升 PATCH，见 [版本号定义](0146_X_Version.md) |
| 提供**校验和**与签名                  | `SHA256SUMS`、`gpg --detach-sign`、Sigstore/cosign，供用户验证         |
| 命名规范                          | `app-1.2.0-linux-x86_64.tar.gz`，包含版本与平台                        |
| 说明包含**升级指南/破坏性变更**            | 用户最关心                                                          |
| 预发布先走 rc                      | `v1.3.0-rc1`，标记 Pre-release                                    |
| 不要事后改 tag                     | tag 应不可变；发现问题发布新版本                                             |
| 附带 SBOM/许可证                   | 合规，见 [开源协议](0147_X_OpenSourceLicense.md)                       |

## 通过 API/链接下载

``` bash
# 最新版附件的稳定链接（脚本/安装器常用）
https://github.com/owner/repo/releases/latest/download/app-linux.tar.gz
# 指定版本
https://github.com/owner/repo/releases/download/v1.2.0/app-linux.tar.gz
gh api repos/owner/repo/releases/latest --jq '.tag_name'      # 最新版本号
curl -L https://github.com/owner/repo/archive/refs/tags/v1.2.0.tar.gz -o src.tar.gz   # 源码包
```

## 常见问题

1.  **源码压缩包缺子模块/LFS 文件**：自动生成的源码包**不含**子模块与 LFS 内容；需要自己打包上传，见 [Git
    LFS](0473_Tools_Git_LFS.md)、[submodule](0114_Tools_Git_submodule.md)。
2.  **tag 打错了**：删除 Release 与 tag（`git push --delete origin
    v1.2.0`），重新发布；已被下载的版本不要改动。
3.  **大文件超过 2 GiB**：拆分或改用外部存储。
4.  **私有仓库的 Release 下载需认证**：使用 token（`gh release download` 或
    `Authorization` 头）。
5.  **想让 CI 在发布时触发**：监听 `release: types: [published]` 事件。

## 相关文章

  - [tag](0116_Tools_Git_tag.md)
  - [构建产物与发布](0486_Tools_Github_actions_Artifacts.md)
  - [gh CLI](0478_Tools_Github_CLI.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
