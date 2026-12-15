-----

| Title     | Tools Git PreCommitChecks                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:18Z`                               |
| Updated @ | `2026-12-15T10:01:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/827) |

-----

# 提交前检查 格式化 与 密钥扫描

在代码**进入仓库之前**尽早发现问题，成本最低。常见的检查包括：代码格式化、Lint、类型检查、提交信息校验，以及**密钥与敏感信息扫描**。

## 检查分层

    本地编辑器 ──> pre-commit 钩子 ──> pre-push 钩子 ──> CI（服务端）──> 分支保护
       最快              快                 稍慢           完整、强制         最后防线

| 层级           | 优点          | 局限                  |
| ------------ | ----------- | ------------------- |
| 编辑器 / 保存时    | 即时反馈        | 依赖个人配置              |
| `pre-commit` | 提交前拦截       | 可被 `--no-verify` 跳过 |
| `pre-push`   | 可运行较慢的检查    | 同样可跳过               |
| **CI**       | **强制、不可绕过** | 反馈较慢                |

原则：**本地检查是为了快，CI 检查是为了强制**。两者规则应当一致，由同一份配置驱动。

## 代码格式化与 Lint

| 语言              | 常用工具                    |
| --------------- | ----------------------- |
| JS / TS         | Prettier、ESLint         |
| Python          | ruff、black、isort、mypy   |
| C / C++         | clang-format、clang-tidy |
| Go              | gofmt、golangci-lint     |
| Shell           | shfmt、shellcheck        |
| Markdown / YAML | markdownlint、yamllint   |

只对**暂存文件**运行，见 [husky 与 lint-staged](0826_Tools_Git_Husky.md)；Python
体系的常用方案见 [pre-commit](0117_Tools_Git_precommit.md)。

## 密钥扫描

误把令牌、密码提交进仓库是最常见的安全事故之一，一旦推送就应视为已泄露。

| 工具                                       | 特点                 |
| ---------------------------------------- | ------------------ |
| gitleaks                                 | 速度快，规则丰富，可扫描历史     |
| detect-secrets                           | Yelp 出品，基线机制便于渐进引入 |
| trufflehog                               | 可验证凭据是否有效          |
| GitHub Secret Scanning / Push Protection | 平台内置，推送时拦截         |

配置示例（`.pre-commit-config.yaml`）：

``` yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: check-added-large-files
        args: [--maxkb=1024]
      - id: end-of-file-fixer
      - id: trailing-whitespace
      - id: check-merge-conflict
```

安装并启用：

``` bash
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

## 在 CI 中兜底

``` yaml
# .github/workflows/lint.yml 片段
- uses: actions/checkout@v4
  with: { fetch-depth: 0 }
- uses: pre-commit/action@v3.0.1
- uses: gitleaks/gitleaks-action@v2
```

CI 重新运行同样的检查，并设为必须通过的状态检查（见 [分支保护](0813_Tools_Git_Codeowners.md)）。

## 发现密钥后

一旦密钥已提交并推送：**先轮换/作废密钥**，再清理历史。见
[清理泄露的密钥](0840_Tools_Git_LeakedSecrets.md)。

## 实践建议

  - 本地钩子保持在几秒内；耗时检查放到 CI。
  - 引入检查时先 `--all-files` 修复存量问题，或使用基线，避免一开始就阻塞所有人。
  - 为误报准备允许列表，如 `.gitleaksignore`。

## Reference

  - [pre-commit](https://pre-commit.com/)
  - [gitleaks](https://github.com/gitleaks/gitleaks)
  - [GitHub - Push
    protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
