-----

| Title     | Tools Git Changelog                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:15Z`                               |
| Updated @ | `2026-12-15T10:00:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/815) |

-----

# 变更日志 CHANGELOG 生成

CHANGELOG 记录每个版本**对使用者有意义的变化**，帮助用户决定是否升级、如何迁移。它应该写给人看，而不是 `git log`
的原样转储。

## 推荐格式：Keep a Changelog

``` markdown
# Changelog

## [Unreleased]

## [1.2.0] - 2025-03-01
### Added
- 新增导出 CSV 功能 (#123)
### Changed
- 默认超时时间由 30s 调整为 60s
### Fixed
- 修复大文件上传时内存暴涨 (#130)
### Deprecated
### Removed
### Security
- 升级 openssl 修复 CVE-2025-xxxx

[Unreleased]: https://github.com/org/repo/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/org/repo/compare/v1.1.0...v1.2.0
```

要点：

  - 最新版本放最前，每个版本有日期。
  - 按 Added / Changed / Fixed / Removed 等类别分组。
  - 保留 `Unreleased` 小节，开发中随时追加。
  - 版本链接指向 compare 页面。

## 方式一：手写

在每个 PR 中同时更新 `CHANGELOG.md`，评审时一并检查。优点是质量高，缺点是容易遗漏、产生合并冲突。

## 方式二：从提交自动生成

配合 [Conventional
Commits](0469_Tools_Git_ConventionalCommits.md)，提交类型直接对应变更类别：

| 工具                       | 说明                 |
| ------------------------ | ------------------ |
| `git-cliff`              | 基于模板的高度可配置生成器      |
| `conventional-changelog` | Node 生态的经典工具       |
| `release-please`         | Google 出品，自动开发布 PR |
| `semantic-release`       | 完全自动化版本、日志、发布      |

``` bash
git cliff --tag v1.2.0 -o CHANGELOG.md
```

最简单的原始版本：

``` bash
git log v1.1.0..v1.2.0 --pretty=format:"- %s (%h)" --no-merges
```

## 方式三：GitHub 自动生成 Release Notes

创建 Release 时点击 “Generate release notes”，会基于合并的 PR 标题和标签分类。通过
`.github/release.yml` 配置分类：

``` yaml
changelog:
  categories:
    - title: 新功能
      labels: [enhancement]
    - title: 缺陷修复
      labels: [bug]
```

见 [Releases 与 Assets](0481_Tools_Github_Releases.md)。

## 实践建议

1.  选择一种方式并保持一致；提交信息规范是自动化的前提。
2.  面向用户写，避免内部术语，破坏性变更要显眼地标出迁移方法。
3.  与 [语义化版本](0814_Tools_Git_SemVer.md) 结合，版本号反映变更类型。

## Reference

  - [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)
  - [git-cliff](https://git-cliff.org/)
