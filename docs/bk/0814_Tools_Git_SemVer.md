-----

| Title     | Tools Git SemVer                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:13Z`                               |
| Updated @ | `2026-12-15T10:00:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/814) |

-----

# 语义化版本与 Tag 策略

给每次发布一个清晰的版本号，并用 Git tag
固定下来，是可复现构建、回滚和沟通变更影响的基础。语义化版本（SemVer）是目前最通用的版本号规则。

## 语义化版本 SemVer

格式 `MAJOR.MINOR.PATCH`，如 `2.4.1`：

| 位     | 何时递增              | 兼容性     |
| ----- | ----------------- | ------- |
| MAJOR | 做了**不兼容**的 API 修改 | 可能破坏使用方 |
| MINOR | 以向后兼容的方式**新增功能**  | 兼容      |
| PATCH | 向后兼容的**缺陷修复**     | 兼容      |

约定：

  - 递增高位时，低位清零：`1.4.7 → 1.5.0 → 2.0.0`。
  - 预发布版本加后缀：`2.0.0-alpha.1`、`2.0.0-rc.2`，优先级低于正式版。
  - 构建元数据以 `+` 标识：`1.0.0+20250101`，不参与优先级比较。
  - `0.y.z` 表示初期开发，API 随时可能改变。

## Tag 的类型

| 类型   | 创建                                     | 特点                     |
| ---- | -------------------------------------- | ---------------------- |
| 轻量标签 | `git tag v1.0.0`                       | 只是指向提交的指针              |
| 附注标签 | `git tag -a v1.0.0 -m "Release 1.0.0"` | 含作者、日期、说明，可签名；**发布推荐** |
| 签名标签 | `git tag -s v1.0.0 -m "..."`           | 附注标签 + GPG/SSH 签名      |

``` bash
git tag -a v1.2.0 -m "Release 1.2.0"
git push origin v1.2.0           # tag 不会随 push 自动推送
git push origin --tags           # 推送所有标签
git describe --tags              # 当前提交相对最近标签的描述
git tag -l "v1.*"
```

## 策略建议

1.  **标签名统一格式**：`v` + 版本号，如 `v1.2.3`，便于工具匹配。
2.  **只对发布提交打标签**，通常是主干或 `release/*` 分支上的提交。
3.  **已发布的标签不要移动或删除**。需要修正就发新的 patch 版本。
4.  **在 CI 中根据标签触发发布**，见 [自动化发布与版本号](0874_Tools_Git_AutoRelease.md)。
5.  变更内容通过 [变更日志](0815_Tools_Git_Changelog.md) 记录。

## 自动计算版本号

使用 [Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
后，工具能根据提交类型自动决定递增哪一位：

| 提交类型                          | 递增    |
| ----------------------------- | ----- |
| `fix:`                        | PATCH |
| `feat:`                       | MINOR |
| `feat!:` 或含 `BREAKING CHANGE` | MAJOR |

常用工具有 semantic-release、release-please、standard-version。

## 与 CalVer 的比较

有些项目使用日历版本（`2025.03.1`），适合按时间发布、不强调 API 兼容的产品（如 Ubuntu）。库和 API 类项目更适合
SemVer。

## Reference

  - [Semantic Versioning 2.0.0](https://semver.org/lang/zh-CN/)
  - [Pro Git -
    Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
