-----

| Title     | Tools Git hooks                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:24Z`                               |
| Updated @ | `2026-11-30T19:25:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/470) |

-----

# hooks

**Git
hooks（钩子）**是在特定事件（提交前、提交信息写完、推送前、合并后…）自动触发的**脚本**。常用来在提交时做**格式检查、静态分析、测试、提交信息校验**，把问题挡在本地。钩子位于
`.git/hooks/`，是可执行文件。框架化的使用见 [pre-commit](0117_Tools_Git_precommit.md)。

## 钩子目录

``` bash
ls .git/hooks/
# applypatch-msg.sample  commit-msg.sample  pre-commit.sample  pre-push.sample  ...
mv .git/hooks/pre-commit.sample .git/hooks/pre-commit    # 去掉 .sample 即启用（需可执行权限）
chmod +x .git/hooks/pre-commit
```

钩子可以用任何语言写（shell、Python、Node），只要有 shebang 且可执行。**钩子返回非 0
退出码会中止相应操作**（`pre-commit` 失败则不提交）。`git commit
--no-verify`（`-n`）可跳过 `pre-commit` 与 `commit-msg`，`git push --no-verify`
跳过 `pre-push`。

## 常用钩子

``` mermaid
flowchart LR
    A["git commit"] --> B["pre-commit 检查暂存内容"]
    B --> C["prepare-commit-msg 生成默认信息"]
    C --> D["commit-msg 校验提交信息"]
    D --> E["post-commit 通知"]
    F["git push"] --> G["pre-push 推送前测试"]
    H["git merge 或 pull"] --> I["post-merge 例如重装依赖"]
```

图中：左侧是一次提交经过的钩子顺序，**越早的钩子越能拦住问题**；`pre-push` 在推送前最后把关；`post-*`
钩子只做通知/后续动作，不能中止操作。

| 钩子                                                | 触发时机           | 常见用途                                                                         |
| ------------------------------------------------- | -------------- | ---------------------------------------------------------------------------- |
| `pre-commit`                                      | 输入提交信息之前       | 代码格式、lint、检查密钥、拒绝大文件                                                         |
| `prepare-commit-msg`                              | 生成默认信息后、编辑器打开前 | 自动加分支名/ticket 号                                                              |
| `commit-msg`                                      | 写完信息后          | 校验格式（Conventional Commits，见 [提交信息规范](0469_Tools_Git_ConventionalCommits.md)） |
| `post-commit`                                     | 提交完成后          | 通知、统计                                                                        |
| `pre-rebase`                                      | rebase 前       | 阻止对已发布分支 rebase                                                              |
| `post-checkout` / `post-merge`                    | 切换分支/合并后       | 依赖变化时自动 `npm install`、`pip install`                                          |
| `pre-push`                                        | 推送前            | 运行测试，阻止推送到受保护分支                                                              |
| **服务端**：`pre-receive` / `update` / `post-receive` | 服务器接收推送        | 强制策略（拒绝非快进、检查提交信息）、触发部署/CI                                                   |

## 示例

`pre-commit`：拒绝提交含调试语句或密钥模式的改动，并运行格式检查：

``` bash
#!/bin/sh
# .git/hooks/pre-commit
files=$(git diff --cached --name-only --diff-filter=ACM)
[ -z "$files" ] && exit 0

# 1. 禁止 console.log / debugger
if git diff --cached -U0 | grep -E '^\+.*(console\.log|debugger)' >/dev/null; then
    echo "pre-commit: 发现 console.log 或 debugger，请移除"; exit 1
fi
# 2. 简单密钥检测
if git diff --cached -U0 | grep -E '^\+.*(AKIA[0-9A-Z]{16}|BEGIN (RSA|EC) PRIVATE KEY)' >/dev/null; then
    echo "pre-commit: 疑似提交了密钥"; exit 1
fi
# 3. 格式化检查（仅对暂存文件）
echo "$files" | grep -E '\.py$' | xargs -r black --check || exit 1
exit 0
```

`commit-msg`：要求提交信息以类型开头：

``` bash
#!/bin/sh
# $1 是存放提交信息的临时文件
if ! grep -qE '^(feat|fix|docs|style|refactor|perf|test|build|ci|chore|revert)(\(.+\))?!?: .+' "$1"; then
    echo "提交信息需符合 Conventional Commits，例如: feat(auth): add login"; exit 1
fi
```

`pre-push`：推送前运行测试：

``` bash
#!/bin/sh
echo "Running tests before push..."
make test || { echo "测试失败，取消推送"; exit 1; }
```

## 让钩子可共享

`.git/hooks/` **不会被克隆/提交**，团队需要统一配置：

``` bash
# 方法一：把钩子放进仓库目录，指定 hooksPath（Git 2.9+）
mkdir .githooks && cp pre-commit .githooks/
git config core.hooksPath .githooks        # 每个克隆需执行一次（可写在 README 或 Makefile 的 setup 目标）

# 方法二：使用钩子管理框架（推荐）
pip install pre-commit                      # Python 生态，配置 .pre-commit-config.yaml，见 pre-commit 文章
npm install -D husky lint-staged            # Node 生态：husky 管理钩子，lint-staged 只检查暂存文件
npx husky init
echo "npx lint-staged" > .husky/pre-commit
```

`lint-staged` 配置示例：

``` json
{ "lint-staged": { "*.{js,ts}": ["eslint --fix", "prettier --write"], "*.py": ["ruff check --fix", "black"] } }
```

框架的优势：**只检查改动的文件（速度快）**、版本化的钩子配置、自动安装、跨平台，见
[pre-commit](0117_Tools_Git_precommit.md)、[clang-format](0551_Programing_Format_clangformat.md)、[ruff](0550_Programing_Lint_ruff.md)。

## 服务端钩子与 CI

自托管 Git（GitLab、Gitea、Gerrit）可配置服务端钩子：

``` bash
# pre-receive：拒绝强制推送到 main，或检查所有提交信息
while read old new ref; do
    if [ "$ref" = "refs/heads/main" ] && ! git merge-base --is-ancestor "$old" "$new"; then
        echo "禁止强推 main"; exit 1
    fi
done
```

GitHub/GitLab 托管服务通常用**分支保护规则 + CI** 代替：钩子只能提示，**无法强制**（用户可
`--no-verify`），真正的强制检查必须放在 CI 里，见 [GitHub
Actions](0122_Tools_Github_actions.md)。

## 常见问题

1.  **钩子没执行**：文件没有可执行权限；名字多了 `.sample`；`core.hooksPath` 指向别处；Windows 下需
    Git Bash。
2.  **钩子太慢影响提交**：只检查暂存文件，把耗时检查放到 `pre-push` 或 CI。
3.  **被 `--no-verify` 绕过**：钩子是便利而非安全边界，强制策略放 CI/服务端。
4.  **Windows 换行符导致脚本报 `^M`**：脚本保存为 LF，见 [CRLF 与 LF](0145_X_CRLF.md)。
5.  **想在克隆时自动启用**：Git 出于安全不允许仓库自带自动执行的钩子；通过 setup 脚本或框架安装。

## 相关文章

  - [pre-commit](0117_Tools_Git_precommit.md)
  - [提交信息规范 Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
  - [clang-format](0551_Programing_Format_clangformat.md)
