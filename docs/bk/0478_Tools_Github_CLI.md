-----

| Title     | Tools Github CLI                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:33Z`                               |
| Updated @ | `2026-11-30T19:31:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/478) |

-----

# gh CLI

**`gh`** 是 GitHub 官方命令行工具：不离开终端就能创建 PR、查看 issue、检查 CI、管理 Release、调用
API。适合脚本化与自动化。基础认证见 [SSH Key](0123_Tools_Github_SSHKey.md)、[Personal
Access Token](0307_Tools_Github_Token.md)，多账号见
[多账号切换](0329_Tools_Github_多账号切换.md)。

## 安装与登录

``` bash
sudo apt install gh               # Debian/Ubuntu（官方源更新）；brew install gh；winget install GitHub.cli
gh --version
gh auth login                     # 交互式：选择 GitHub.com / Enterprise，HTTPS 或 SSH，浏览器授权或粘贴 token
gh auth status                    # 查看当前登录账号与 token 权限范围
gh auth refresh -s workflow,read:org       # 补充权限范围
gh auth switch                    # 多账号切换
gh config set git_protocol ssh    # 默认克隆协议
gh auth setup-git                 # 让 git 使用 gh 作为凭据助手
```

在 CI（GitHub Actions）中使用时只需环境变量 `GH_TOKEN: ${{ github.token
}}`，不用登录；Intel 等内网需代理时设置 `HTTPS_PROXY`，见 [Git
代理](0113_Tools_Git_config_proxy.md)。

## 命令结构

``` mermaid
flowchart TD
    G["gh"] --> R["repo 仓库 clone create fork view"]
    G --> PR["pr 拉取请求 create list checkout merge"]
    G --> I["issue 问题 create list view close"]
    G --> W["run 与 workflow 查看与触发 Actions"]
    G --> RL["release 发布 create upload"]
    G --> A["api 直接调用 REST 与 GraphQL"]
    G --> O["gist secret label project codespace ssh-key"]
```

图中：`gh <对象> <动作>` 的统一结构，覆盖 GitHub 的主要资源；`gh api` 是通用出口，可以调用任何尚未封装的接口。

## 仓库

``` bash
gh repo clone owner/repo          # 克隆（自动设置 upstream，fork 时尤其方便）
gh repo create myproj --public --clone --add-readme --license mit
gh repo fork owner/repo --clone   # fork 并克隆，见 fork 别人的 fork
gh repo view --web                # 浏览器打开当前仓库
gh repo list myorg --limit 50
gh repo sync                      # 同步 fork 与上游
gh repo edit --visibility private --accept-visibility-change-consequences
gh repo delete owner/repo --yes
```

## Pull Request

``` bash
gh pr create --fill                                   # 用提交信息自动填标题与正文
gh pr create --title "feat: login" --body "说明" --reviewer alice --label enhancement --draft
gh pr list --state open --author @me
gh pr view 123 --comments                             # 查看 PR 与评论
gh pr checkout 123                                    # 本地检出 PR 分支（fork 的也行）
gh pr diff 123
gh pr checks 123 --watch                              # 实时查看 CI 状态
gh pr review 123 --approve -b "LGTM"                  # 评审：--approve / --request-changes / --comment
gh pr merge 123 --squash --delete-branch --auto       # 合并（CI 通过后自动）
gh pr ready 123                                       # 草稿转正式
gh pr close 123
```

详见 [Pull Requests](0301_Tools_Github_PullRequests.md)、[Code
Review](0480_Tools_Github_CodeReview.md)。

## Issue 与标签

``` bash
gh issue create --title "Bug: crash" --body-file bug.md --label bug --assignee @me
gh issue list --label bug --state open
gh issue view 42 --comments
gh issue comment 42 --body "已修复"
gh issue close 42 --reason completed
gh issue edit 42 --add-label p1 --body-file new.md    # 本 wiki 的内容编辑流程就是这条
gh label list ; gh label create docs --color 0075ca
```

Issue 管理与看板见 [Issues 与 Projects](0479_Tools_Github_Issues.md)。

## Actions、Release、Gist

``` bash
gh run list --workflow ci.yml --limit 5               # 最近运行
gh run view <run-id> --log-failed                     # 只看失败步骤日志，排错利器
gh run watch <run-id>                                 # 实时跟踪
gh run rerun <run-id> --failed                        # 只重跑失败的 job
gh workflow list ; gh workflow run deploy.yml -f env=prod      # 手动触发 workflow_dispatch
gh release create v1.2.0 dist/*.zip --title "v1.2.0" --notes-file CHANGELOG.md --generate-notes
gh release download v1.2.0 --pattern "*.tar.gz"
gh release list
gh gist create notes.md --public ; gh gist list
```

见 [GitHub
Actions](0122_Tools_Github_actions.md)、[Releases](0481_Tools_Github_Releases.md)、[自托管
Runner](0487_Tools_Github_actions_SelfHosted.md)。

## gh api：调用任何接口

``` bash
gh api repos/owner/repo                               # GET，自动带认证
gh api repos/owner/repo/issues -f title="T" -f body="B"      # POST（-f 字符串字段）
gh api repos/owner/repo/issues/42 -X PATCH -f state=closed
gh api repos/{owner}/{repo}/pulls --paginate          # {owner}/{repo} 取自当前仓库；--paginate 自动翻页
gh api graphql -f query='{ viewer { login repositories(first:3){ nodes{ name } } } }'
gh api repos/owner/repo/pulls --jq '.[] | {number, title}'   # 内置 jq 过滤
gh api -H "Accept: application/vnd.github+json" /rate_limit
```

`--jq` 使用 jq 语法；配合 `--template` 输出格式化文本；常用于批量统计、导出数据、检查权限。

## 脚本化技巧

``` bash
# 批量关闭陈旧 issue
gh issue list --label stale --json number -q '.[].number' | xargs -I{} gh issue close {}
# 输出 JSON 并过滤
gh pr list --json number,title,author,statusCheckRollup --jq '.[] | select(.author.login=="alice")'
# 别名
gh alias set co 'pr checkout'
gh alias set bugs 'issue list --label bug'
# 扩展
gh extension search copilot ; gh extension install dlvhdr/gh-dash     # 终端看板
```

## 常见问题

1.  **`gh: command not found`**：安装后重开终端；Windows 在 `C:\Program
    Files\GitHub CLI`。
2.  **`HTTP 401/403`**：token 权限不足，`gh auth refresh -s <scope>`；组织启用了 SSO
    需授权 token。
3.  **TLS/超时**：公司网络需设置代理 `HTTPS_PROXY`。
4.  **在 Actions 里报 `gh: To use GitHub CLI in a GitHub Actions workflow,
    set the GH_TOKEN`**：给 step 加 `env: GH_TOKEN: ${{
    secrets.GITHUB_TOKEN }}`。
5.  **创建 PR 找不到分支**：先 `git push -u origin 分支`；`gh pr create` 也会提示推送。
6.  **输出太多**：使用 `--limit`、`--json` 与 `--jq`。

## 相关文章

  - [Pull Requests](0301_Tools_Github_PullRequests.md)
  - [Issues 与 Projects](0479_Tools_Github_Issues.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
  - [Releases](0481_Tools_Github_Releases.md)
