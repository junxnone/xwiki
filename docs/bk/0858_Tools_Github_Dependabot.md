-----

| Title     | Tools Github Dependabot                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:20Z`                               |
| Updated @ | `2026-12-15T10:02:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/858) |

-----

# Dependabot 与密钥扫描

GitHub 内置了一组安全功能，用来**自动发现依赖漏洞与泄露的密钥**。核心是 Dependabot 与 Secret
Scanning，公共仓库可免费使用。

## Dependabot 的三个功能

| 功能                              | 作用                    |
| ------------------------------- | --------------------- |
| **Dependabot alerts**           | 依赖中存在已知漏洞（CVE）时发出告警   |
| **Dependabot security updates** | 为有漏洞的依赖自动开 PR 升级到修复版本 |
| **Dependabot version updates**  | 按计划自动升级依赖到最新版本        |

### 开启

`Settings → Code security`（或 Security & analysis）：启用 Dependency
graph、Dependabot alerts、Dependabot security updates。

### 配置版本更新

在 `.github/dependabot.yml` 中声明：

``` yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    groups:
      dev-dependencies:
        dependency-type: "development"
    ignore:
      - dependency-name: "left-pad"
        update-types: ["version-update:semver-major"]

  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"

  - package-ecosystem: "pip"
    directory: "/"
    schedule:
      interval: "monthly"
```

支持 npm、pip、Maven、Gradle、Cargo、Go modules、Docker、GitHub Actions 等。把
`github-actions` 也加上，可以保持工作流中引用的 Action 版本更新。

### 处理 Dependabot 的 PR

  - 每个 PR 说明了变更日志与兼容性分数，CI 通过再合并。
  - 在 PR 评论里用 `@dependabot rebase`、`@dependabot ignore this dependency`
    等命令控制行为。
  - 使用 `groups` 把同类更新合并为一个 PR，减少噪音。
  - 小版本升级可配合自动合并（auto-merge）与必需的状态检查。

## Secret Scanning

扫描仓库历史和新提交中的**已知格式的密钥**（云厂商密钥、令牌、私钥等），发现后告警。

| 功能                     | 说明                   |
| ---------------------- | -------------------- |
| Secret scanning alerts | 扫描已有内容并告警            |
| **Push protection**    | 推送含密钥的提交时直接拦截        |
| 自定义模式                  | 为企业内部的密钥格式写正则        |
| 合作伙伴计划                 | 公共仓库泄露的令牌，会通知服务商自动吊销 |

在 `Settings → Code security` 中启用 Secret scanning 与 Push protection。

收到告警后的处理流程见
[清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)：**先吊销密钥**，再清理历史。本地的提前拦截见
[提交前检查](0827_Tools_Git_PreCommitChecks.md)。

## 其他相关功能

| 功能                    | 作用              |
| --------------------- | --------------- |
| Code scanning（CodeQL） | 静态分析，发现代码中的漏洞模式 |
| Security advisories   | 私下协调漏洞的披露与修复    |
| `SECURITY.md`         | 声明如何报告漏洞        |
| Dependency review     | PR 中展示依赖变化及其漏洞  |

CodeQL 通过 Actions 运行：

``` yaml
- uses: github/codeql-action/init@v3
  with: { languages: javascript, python }
- uses: github/codeql-action/analyze@v3
```

## 实践建议

1.  开启 alerts 与 security updates 是**零成本**的起点。
2.  提供锁文件（`package-lock.json`、`poetry.lock`），升级才可复现。
3.  把安全相关状态检查设为必需，见 [分支保护](0813_Tools_Git_Codeowners.md)。
4.  告警要有人负责，设置分级和处理时限，避免被忽略。
5.  工作流里引用第三方 Action 时固定到提交哈希，再让 Dependabot 更新。

## Reference

  - [GitHub Docs -
    Dependabot](https://docs.github.com/en/code-security/dependabot)
  - [GitHub Docs - Secret
    scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
