-----

| Title     | Tools Git ConventionalCommits                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:18Z`                               |
| Updated @ | `2026-11-30T19:25:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/469) |

-----

# 提交信息规范 Conventional Commits

提交信息是仓库的"**说明书**"：几个月后你（和同事）靠它理解为什么这样改。统一的格式还能让工具**自动生成变更日志、自动计算版本号**。**Conventional
Commits** 是目前最流行的约定，格式简单，与语义化版本（SemVer）直接对应。基本提交见 [init clone add
commit](0457_Tools_Git_Basic.md)。

## 格式

``` text
<type>[(scope)][!]: <description>

[body]

[footer(s)]
```

``` text
feat(auth): add OAuth login

Support GitHub and Google providers. Tokens are stored encrypted.

Closes #123
```

| 部分                       | 说明                                                           |
| ------------------------ | ------------------------------------------------------------ |
| `type`                   | 改动类型（见下表），小写                                                 |
| `scope`（可选）              | 影响范围/模块，如 `auth`、`api`、`ui`                                  |
| `!` 或 `BREAKING CHANGE:` | 标记**破坏性变更**（不兼容的 API 改动）                                     |
| `description`            | 一行简述，祈使句，不加句号，≤ 50\~72 字符                                    |
| `body`（可选）               | 说明**为什么**这么改、对比旧行为，与标题空一行                                    |
| `footer`（可选）             | 关联 issue（`Closes #123`）、`BREAKING CHANGE:`、`Co-authored-by:` |

## 常用类型

| type                        | 含义                                        | 对应版本号变化（SemVer）          |
| --------------------------- | ----------------------------------------- | ------------------------ |
| `feat`                      | 新功能                                       | **MINOR**（1.2.0 → 1.3.0） |
| `fix`                       | 修复 bug                                    | **PATCH**（1.2.0 → 1.2.1） |
| `feat!` / `BREAKING CHANGE` | 破坏性变更                                     | **MAJOR**（1.2.0 → 2.0.0） |
| `docs`                      | 文档                                        | 无                        |
| `style`                     | 格式（空白、分号），不影响逻辑                           | 无                        |
| `refactor`                  | 重构，既不是新功能也不是修复                            | 无                        |
| `perf`                      | 性能优化                                      | PATCH                    |
| `test`                      | 添加/修改测试                                   | 无                        |
| `build`                     | 构建系统、依赖变更                                 | 无                        |
| `ci`                        | CI 配置                                     | 无                        |
| `chore`                     | 杂项（不改源码与测试）                               | 无                        |
| `revert`                    | 回退提交，见 [revert](0461_Tools_Git_revert.md) | 视情况                      |

表中右列展示了为什么规范有用：**工具只看提交类型就能决定下一个版本号**。

## 示例

``` text
fix(parser): handle empty input without crashing

Previously an empty string raised IndexError. Return an empty list instead.

Fixes #482
```

``` text
feat(api)!: rename /users to /accounts

BREAKING CHANGE: clients must update the endpoint path. The old path
returns 410 Gone.
```

``` text
docs: update README install steps
ci: cache pip dependencies
refactor(db): extract connection pool
```

## 好提交信息的通用要点

1.  **标题**：祈使句（"add"、"fix"），说明做了什么；不要写"fixed"、"updating"。
2.  **正文**：回答**为什么**与**影响**，而不是复述代码（代码本身已说明做了什么）。
3.  **一次提交一件事**，便于类型标注与回退，见 [交互式
    rebase](0466_Tools_Git_InteractiveRebase.md)。
4.  引用 issue/PR：`Closes #123`（合并时自动关闭）。
5.  不写无意义信息："fix"、"update"、"wip"、"."。

## 工具支持

``` bash
# 提交模板
git config --global commit.template ~/.gitmessage

# commitlint：校验提交信息（常配合 husky 的 commit-msg 钩子，见 hooks）
npm install -D @commitlint/cli @commitlint/config-conventional
echo "export default { extends: ['@commitlint/config-conventional'] }" > commitlint.config.mjs
echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg

# commitizen：交互式引导写提交信息
npm install -g commitizen cz-conventional-changelog
git cz

# 自动生成变更日志与版本号
npx standard-version                # 或 release-please / semantic-release（CI 中自动发布）
git-cliff -o CHANGELOG.md           # 另一种生成工具
```

``` mermaid
flowchart LR
    A["规范提交 feat fix"] --> B["commitlint 钩子校验"]
    B --> C["合入主干 CI"]
    C --> D["release-please 或 semantic-release"]
    D --> E["自动决定版本号 生成 CHANGELOG 创建 Release 和 tag"]
```

图中：规范的提交信息是整条自动化发布链的**输入**：校验阶段防止不合格信息进入，发布阶段据 `feat`/`fix`/`BREAKING
CHANGE` 自动升版本号、写变更日志、打标签，见
[tag](0116_Tools_Git_tag.md)、[hooks](0470_Tools_Git_hooks.md)、[GitHub
Actions](0122_Tools_Github_actions.md)。

## 与 Squash merge 配合

团队使用 **Squash merge**（PR 合并为一个提交）时，**PR 标题**就是主干上的提交标题，应符合规范；可在平台设置"使用
PR 标题作为 squash 提交信息"，并用 CI 检查 PR 标题格式。

## 常见问题

1.  **类型太多记不住**：团队选常用的 5\~6 个（feat、fix、docs、refactor、test、chore）即可。
2.  **一个提交涉及多种类型**：说明提交太大，拆分。
3.  **已提交的信息写错了**：未推送用 `git commit --amend`；多条用 [交互式
    rebase](0466_Tools_Git_InteractiveRebase.md) 的 `reword`。
4.  **要不要用 scope**：模块清晰的项目有用；小项目可省略。
5.  **中文提交信息**：可以，类型关键字仍用英文，团队统一即可。

## 相关文章

  - [init clone add commit](0457_Tools_Git_Basic.md)
  - [hooks](0470_Tools_Git_hooks.md)
  - [revert](0461_Tools_Git_revert.md)
  - [tag](0116_Tools_Git_tag.md)
