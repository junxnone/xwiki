-----

| Title     | Tools Github CodeReview                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:31:43Z`                               |
| Updated @ | `2026-11-30T19:31:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/480) |

-----

# Code Review

**代码评审（Code Review）**是在代码合入主干**之前**，由他人阅读并提出意见的过程。它既是**质量防线**（发现
bug、设计问题、安全隐患），也是**知识传递**（让团队熟悉代码、统一风格）。GitHub 的评审基于 [Pull
Request](0301_Tools_Github_PullRequests.md)：行内评论、建议修改、批准/请求修改、分支保护强制评审。

## 评审流程

``` mermaid
flowchart TD
    A["作者创建 PR 草稿或正式"] --> B["CI 自动检查 构建 测试 lint"]
    B --> C["指派评审者 或 CODEOWNERS 自动请求"]
    C --> D["评审者阅读 diff 行内评论 建议"]
    D --> E{"结论"}
    E -->|"Approve"| F["满足分支保护规则 可合并"]
    E -->|"Request changes"| G["作者修改 推送新提交"]
    G --> D
    E -->|"Comment"| G
    F --> H["合并 Squash 或 Merge 或 Rebase"]
```

图中：评审是**循环**：评审者提意见 → 作者修改 → 再评审，直到批准；CI 与分支保护让流程自动化——CI
不通过或缺少批准则**无法合并**。

## 在 GitHub 上评审

| 操作                         | 位置                      | 说明                                                                 |
| -------------------------- | ----------------------- | ------------------------------------------------------------------ |
| 行内评论                       | Files changed → 行号旁 `+` | 针对具体行提问或建议；可多行选择                                                   |
| **Suggested change（建议修改）** | 评论框里的"建议"按钮             | 评论内写 ` ```suggestion ` 代码块，作者一键 **Commit suggestion** 采纳           |
| 提交评审                       | **Review changes**      | 选 **Comment**（普通）/ **Approve**（批准）/ **Request changes**（请求修改，阻塞合并） |
| Resolve conversation       | 评论线程                    | 作者处理后标记已解决                                                         |
| 请求评审                       | 右侧 Reviewers            | 指定人或团队；**CODEOWNERS** 自动请求                                         |
| 草稿 PR（Draft）               | 创建时选择                   | 未完成时先征求意见，不触发正式评审                                                  |
| 比较视图                       | `Files changed` → 分提交查看 | 大 PR 逐提交阅读，见 [比较 branch 与 commit](0236_Tools_Github_Compare.md)    |

```` text
```suggestion
if (user == null) {
    throw new IllegalArgumentException("user required");
}
```
````

建议修改让评审者**直接给出改法**，沟通成本最低；适合小的、明确的修改。

## 分支保护与 CODEOWNERS

``` text
# .github/CODEOWNERS：路径 → 负责人/团队
*                  @org/maintainers
/docs/             @alice
/src/payment/      @org/payments-team @bob
*.sql              @org/dba
```

仓库设置 → **Branch protection rules / Rulesets**（对 `main`）：

| 选项                                      | 作用                |
| --------------------------------------- | ----------------- |
| Require a pull request before merging   | 禁止直接推送            |
| Require approvals（N 人）                  | 需要 N 个批准          |
| Require review from Code Owners         | 修改了某路径必须 owner 批准 |
| Dismiss stale approvals                 | 有新提交时旧批准失效        |
| Require status checks                   | CI 必须通过           |
| Require conversation resolution         | 所有评论线程需已解决        |
| Require signed commits / linear history | 签名提交 / 线性历史       |
| Restrict who can push                   | 限制推送者             |

这些让"评审"从约定变成**强制**，见 [GitHub
概览](0259_Tools_Github.md)、[提交信息规范](0469_Tools_Git_ConventionalCommits.md)。

## 作者：让 PR 容易被评审

1.  **小**：一次 PR 只做一件事，建议 \< 400 行变更；大改动拆成多个有序 PR，见 [交互式
    rebase](0466_Tools_Git_InteractiveRebase.md)。
2.  **描述充分**：做了什么、**为什么**、怎么测试、截图/日志、关联 issue（`Closes #123`）。
3.  **自查**：先自己通读一遍 diff，删除调试代码；跑通 CI 再请求评审。
4.  **提交整洁**：每个提交自洽，说明清晰。
5.  **回应所有意见**：同意就改并 resolve；不同意礼貌说明理由。
6.  **不要在评审中途大改**：新的大改动另开 PR；修改以新提交追加，便于看增量（最后再 squash）。

## 评审者：看什么

| 维度  | 关注点                                             |
| --- | ----------------------------------------------- |
| 正确性 | 逻辑是否正确、边界条件、错误处理、并发                             |
| 设计  | 是否合适抽象、是否过度设计、与现有架构一致                           |
| 可读性 | 命名、注释、函数长度，见 [变量命名](0278_X_Var.md)              |
| 测试  | 有无覆盖新行为与回归的测试，见 [测试概览](0231_Programing_test.md) |
| 安全  | 输入校验、密钥泄露、权限、注入                                 |
| 性能  | 明显的 O(n²)、不必要的 IO/拷贝                            |
| 兼容性 | API/数据格式的破坏性变更、迁移                               |
| 文档  | README、变更日志、注释更新                                |

评语技巧：**对事不对人**；区分**必须修改**与**建议（nit:）**；先肯定好的地方；提问代替命令（"这里是否可以……？"）；及时响应（目标
24 小时内）。完整清单见 [代码评审清单](0553_Programing_Review_Checklist.md)。

## 命令行评审

``` bash
gh pr checkout 123                  # 本地检出 PR 编译运行，见 gh CLI
gh pr diff 123 | less
gh pr review 123 --approve -b "LGTM, 小问题已评论"
gh pr review 123 --request-changes -b "见行内评论"
git fetch origin pull/123/head:pr-123 && git switch pr-123     # 不用 gh 的方式
git diff main...pr-123              # 三点 diff：PR 引入的改动
```

## 合并方式

| 方式                   | 历史              | 适合                  |
| -------------------- | --------------- | ------------------- |
| **Merge commit**     | 保留所有提交 + 一个合并提交 | 重视完整历史              |
| **Squash and merge** | 整个 PR 压成一个提交    | 主干干净、一个 PR 一个提交（常用） |
| **Rebase and merge** | 提交逐个重放，线性       | 提交本身已整洁             |

## 常见问题

1.  **评审迟迟没人看**：设置 CODEOWNERS 自动请求，保持 PR 小，在团队约定响应时限。
2.  **意见分歧**：先确认目标，必要时线下沟通，再把结论记录到 PR；有规范的以规范为准。
3.  **机器能做的别让人做**：格式化、lint、类型检查交给 CI 与钩子，见
    [hooks](0470_Tools_Git_hooks.md)、[clang-format](0551_Programing_Format_clangformat.md)。
4.  **评审者批准后又有新提交**：启用 dismiss stale approvals。
5.  **想评审但没有写权限**：fork 仓库的 PR 也可评论与建议。

## 相关文章

  - [Pull Requests](0301_Tools_Github_PullRequests.md)
  - [代码评审清单](0553_Programing_Review_Checklist.md)
  - [gh CLI](0478_Tools_Github_CLI.md)
  - [Issues 与 Projects](0479_Tools_Github_Issues.md)
