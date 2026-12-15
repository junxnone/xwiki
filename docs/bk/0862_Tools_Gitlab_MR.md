-----

| Title     | Tools Gitlab MR                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:20Z`                               |
| Updated @ | `2026-12-15T10:02:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/862) |

-----

# Merge Request 流程

Merge Request（MR）是 GitLab 对“请求把一个分支的改动合入另一个分支”的叫法，对应 GitHub 的 Pull
Request。它是 GitLab 上代码评审、CI 检查与合并的核心载体。

## 基本流程

    创建分支 ─> 推送提交 ─> 创建 MR ─> CI 流水线 ─> 评审与讨论 ─> 批准 ─> 合并 ─> 删除分支

``` bash
git switch -c feature/export
git commit -am "Add CSV export"
git push -u origin feature/export
```

GitLab 会在推送后的终端输出里给出创建 MR 的链接，还可以用推送选项直接创建：

``` bash
git push -o merge_request.create \
         -o merge_request.target=main \
         -o merge_request.title="Add CSV export" \
         -o merge_request.remove_source_branch \
         -o merge_request.draft
```

也可使用官方命令行 `glab`：

``` bash
glab mr create --fill --target-branch main
glab mr list
glab mr checkout 123
glab mr merge 123 --squash
```

## 与 GitHub PR 的术语对照

| GitLab                              | GitHub                              |
| ----------------------------------- | ----------------------------------- |
| Merge Request                       | Pull Request                        |
| Approvals / Approval rules          | Required reviewers / Code owners    |
| Draft MR（标题前缀 `Draft:`）             | Draft PR                            |
| Pipelines                           | Checks / Actions                    |
| Protected branch                    | Branch protection rule              |
| Squash commits / Fast-forward merge | Squash and merge / Rebase and merge |

## MR 页面的关键功能

| 功能                           | 说明                                                     |
| ---------------------------- | ------------------------------------------------------ |
| Draft                        | 标题以 `Draft:` 开头，禁止合并，提示尚未完成                            |
| Reviewers / Assignee         | 评审者负责评审，Assignee 负责推进合并                                |
| Threads（讨论）                  | 可对任意行评论，\*\*需要解决（resolve）\*\*后才能合并（可强制要求）              |
| Suggestions                  | 评审者提出可一键应用的改动                                          |
| Pipelines 标签                 | 查看 CI 运行结果，见 [GitLab CI/CD](0134_Tools_Gitlab_CICD.md) |
| Merge when pipeline succeeds | 流水线通过后自动合并                                             |
| Closes \#123                 | 描述中使用关键字，合并后自动关闭 issue                                 |

## 合并相关的项目设置

`Settings → Merge requests`：

  - **Merge method**：Merge commit / Merge commit with semi-linear
    history / Fast-forward merge，对应不同的历史形态，选择思路见 [Squash merge 与 Rebase
    merge](0820_Tools_Git_SquashMerge.md)。
  - **Squash commits**：合并时压缩为一个提交（可设为默认、允许选择或强制）。
  - **Merge checks**：要求流水线成功、所有讨论已解决。
  - **Merge trains**：多个 MR 排队，按顺序在“合入前一个 MR 之后的主干”上测试，避免合并后主干变红（付费版）。
  - **Delete source branch**：合并后默认删除分支。

## 评审规则

  - 设置 **Approval rules**：必须由指定用户或组批准；可以按分支、路径设置。
  - 使用 `CODEOWNERS` 文件，指定路径的所有者，类似 GitHub，见
    [分支保护与代码所有者](0813_Tools_Git_Codeowners.md)。
  - 保护分支：`Settings → Repository → Protected branches`，限制谁可以 push 与
    merge。

## 来自 fork 的 MR

没有写权限时，从 fork 的分支向上游项目发起 MR，流程与 [Fork 与 Pull Request
模型](0811_Tools_Git_ForkPR.md) 相同。

## 变更评审的建议

  - 范围小、描述清楚，见 [Pull Request 最佳实践](0817_Tools_Git_PRPractice.md)（对 MR
    同样适用）。
  - 使用 MR 模板（`.gitlab/merge_request_templates/Default.md`）统一描述格式。
  - 评审清单见 [代码评审流程与清单](0818_Tools_Git_ReviewChecklist.md)。

## Reference

  - [GitLab Docs - Merge
    requests](https://docs.gitlab.com/ee/user/project/merge_requests/)
  - [glab - GitLab CLI](https://gitlab.com/gitlab-org/cli)
