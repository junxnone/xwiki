-----

| Title     | Tools Github actions Artifacts                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:38:21Z`                               |
| Updated @ | `2026-11-30T19:38:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/486) |

-----

# 构建产物与发布

CI 的输出不只是"通过/失败"：**构建产物（artifact）**——安装包、可执行文件、测试报告、覆盖率、日志——需要被**保存、在
job 之间传递、最终发布**。GitHub Actions 通过 `upload-artifact`/`download-artifact`
完成前两者，再配合 [Releases](0481_Tools_Github_Releases.md)、Packages 完成发布。语法见
[workflow 语法](0483_Tools_Github_actions_Syntax.md)。

## 产物的流转

``` mermaid
flowchart LR
    B["build job 编译 打包"] -->|"upload-artifact"| A["Artifact 存储 run 级别 默认保留 90 天"]
    A -->|"download-artifact"| T["test job 在其他系统验证"]
    A -->|"download-artifact"| P["publish job 签名 发布"]
    P --> R["GitHub Release Assets"]
    P --> K["Packages 或 PyPI npm 容器镜像仓库"]
    A -->|"网页 或 gh run download"| U["开发者手动下载排查"]
```

图中：每个 job 运行在**不同的机器**，不共享文件系统，所以通过 **Artifact 存储**中转；artifact 属于某次
workflow **运行（run）**，可在网页上直接下载，用于排错；发布 job 把最终产物推送到 Release 或包仓库。

## 上传与下载

``` yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make dist && sha256sum dist/* > dist/SHA256SUMS
      - uses: actions/upload-artifact@v4
        with:
          name: dist-linux                   # 名称，同一 run 内唯一（v4 不允许重名）
          path: |                            # 文件、目录、通配、排除
            dist/*
            !dist/*.tmp
          retention-days: 14                 # 保留期，默认 90，可省存储
          if-no-files-found: error           # 找不到文件则失败（warn/ignore）
          compression-level: 6               # 0-9；已压缩的文件用 0 更快
  test:
    needs: build
    runs-on: windows-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: dist-linux
          path: ./dist
      - run: ./dist/app --selftest
```

下载多个/全部：

``` yaml
- uses: actions/download-artifact@v4
  with:
    pattern: dist-*                          # 通配多个 artifact
    merge-multiple: true                     # 合并到同一目录
    path: ./dist
```

矩阵构建时让名称唯一：`name: dist-${{ matrix.os }}`，见
[矩阵构建](0484_Tools_Github_actions_Matrix.md)。

## 命令行与 API

``` bash
gh run list --workflow ci.yml -L 3
gh run download <run-id>                     # 下载该 run 的全部 artifact，见 gh CLI
gh run download <run-id> -n dist-linux       # 按名称
gh api repos/OWNER/REPO/actions/artifacts --jq '.artifacts[] | {name, size_in_bytes, expired}'
gh api -X DELETE repos/OWNER/REPO/actions/artifacts/<id>     # 删除以节省空间
```

## 测试报告与可视化

``` yaml
- run: pytest --junitxml=report.xml --cov --cov-report=xml
- uses: actions/upload-artifact@v4
  if: always()                               # 失败时也上传，便于排错
  with: { name: test-reports, path: "report.xml\ncoverage.xml\nlogs/" }
- run: |
    echo "### 测试摘要" >> "$GITHUB_STEP_SUMMARY"        # 运行页面显示 Markdown 摘要
    echo "通过 120 / 失败 2" >> "$GITHUB_STEP_SUMMARY"
```

`if: always()` 让失败时仍上传日志、核心转储、截图；覆盖率与报告见
[测试覆盖率](0545_Programing_test_Coverage.md)。

## 发布到各处

| 目的地                 | 做法                                                                                                              |
| ------------------- | --------------------------------------------------------------------------------------------------------------- |
| **GitHub Release**  | `gh release create v1.0 dist/*` 或 `softprops/action-gh-release`，见 [Releases](0481_Tools_Github_Releases.md)     |
| **GitHub Packages** | npm、Maven、NuGet、RubyGems、**容器镜像 `ghcr.io`**（`docker/login-action` + `build-push-action`）                        |
| **PyPI**            | `pypa/gh-action-pypi-publish`，推荐 **Trusted Publishing**（OIDC，无需保存 token），见 [pip](0095_Programing_Python_pip.md) |
| **npm**             | `npm publish --provenance`，需要 `id-token: write`                                                                 |
| **GitHub Pages**    | `actions/upload-pages-artifact` + `actions/deploy-pages`，见 [GitHub Pages](0126_Tools_Github_Pages.md)           |
| 云存储/服务器             | OIDC 登录 AWS/Azure/GCP 后上传，避免长期密钥                                                                                |

``` yaml
publish-image:
  runs-on: ubuntu-latest
  permissions: { contents: read, packages: write }
  steps:
    - uses: actions/checkout@v4
    - uses: docker/login-action@v3
      with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
    - uses: docker/build-push-action@v6
      with: { push: true, tags: "ghcr.io/${{ github.repository }}:${{ github.ref_name }}", cache-from: type=gha, cache-to: "type=gha,mode=max" }
```

## 供应链安全

| 措施                      | 说明                                                                         |
| ----------------------- | -------------------------------------------------------------------------- |
| **校验和**                 | 发布 `SHA256SUMS`，让用户验证下载                                                    |
| **签名**                  | GPG、Sigstore **cosign** 对制品/镜像签名                                           |
| **构建来源证明（attestation）** | `actions/attest-build-provenance` 生成 SLSA provenance，证明产物由哪个 workflow/提交构建 |
| **SBOM**                | 软件物料清单（`syft`、`cyclonedx`），列出依赖，便于漏洞扫描                                     |
| 最小权限                    | `permissions` 精确授予；发布 job 与构建 job 分离                                       |
| 固定 Action 版本            | 用 SHA 固定，防篡改                                                               |

## 保存空间与成本

  - artifact 与缓存**占用仓库存储配额**；设置合理的 `retention-days`，及时清理；
  - 大产物先压缩，或只保存必要内容；
  - 对频繁运行的 PR 流水线缩短保留期（如 3 天），Release 产物长期保存在 Release 中；
  - 区别于 [缓存依赖](0485_Tools_Github_actions_Cache.md)：缓存是尽力而为的加速，artifact
    是可靠的交付。

## 常见问题

1.  **`Error: Artifact name conflict`（v4）**：同一 run 内重名，名称加上矩阵值。
2.  **下载后丢失可执行权限**：artifact 压缩会丢失 Unix 权限，打包成 `tar.gz` 再上传。
3.  **跨 workflow 下载**：用 `run-id`、`github-token` 参数，或 `workflow_run`
    事件触发。
4.  **artifact 过期**：超过保留期被删除；重要产物放 Release。
5.  **上传路径写错**：`path` 相对 `$GITHUB_WORKSPACE`；用 `if-no-files-found:
    error` 尽早发现。
6.  **想把 artifact 当缓存**：不要，用缓存功能。

## 相关文章

  - [缓存依赖](0485_Tools_Github_actions_Cache.md)
  - [Releases](0481_Tools_Github_Releases.md)
  - [矩阵构建](0484_Tools_Github_actions_Matrix.md)
  - [自托管 Runner](0487_Tools_Github_actions_SelfHosted.md)
