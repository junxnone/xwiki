-----

| Title     | Tools Git PRPractice                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:18Z`                               |
| Updated @ | `2026-12-15T10:00:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/817) |

-----

# Pull Request 最佳实践

Pull Request（PR）是代码合入前的沟通载体。一个好的 PR 让评审者**快速理解、轻松验证、放心批准**；一个糟糕的 PR
则会在队列里躺上几天。

## 作者的职责

### 1\. 控制范围

  - 一个 PR 解决**一个问题**，遵循单一职责。
  - 经验上变更控制在 **200\~400 行**以内，超过后评审质量明显下降。
  - 重构、格式化与功能改动分开提交，甚至分开 PR，见
    [小步提交与大型变更拆分](0819_Tools_Git_SmallCommits.md)。

### 2\. 写好标题与描述

标题简明说出**做了什么**；描述回答三个问题：

``` markdown
## 背景
为什么要做这个改动？关联 issue：Closes #123

## 改动
- 新增 CSV 导出接口
- 抽取 ExportService，复用 JSON 导出逻辑

## 测试
- [x] 单元测试覆盖空数据与大数据
- [x] 本地手动验证导出文件可在 Excel 打开

## 备注
大文件使用流式输出，未做进度条（后续 PR）。
```

界面改动附上截图或录屏。可在 `.github/pull_request_template.md` 里固化模板。

### 3\. 自查

提交前自己先通读一遍 diff：有没有调试代码、无关改动、遗留的 TODO。

### 4\. 尽早打开 Draft PR

未完成时用 Draft 获取早期反馈，准备好后点 “Ready for review”。

### 5\. 让 CI 变绿

提交评审前保证构建、测试、Lint 通过，不要让评审者做机器能做的事。

## 评审期间

  - 及时回复评论，说明修改或解释不修改的理由。
  - 不要在评审中混入新的无关改动。
  - 追加提交即可，评审结束再整理历史（squash 或 `rebase -i`），避免打断评审者的上下文。
  - 分歧无法通过评论解决时，当面或语音沟通，并把结论记录回 PR。

## 评审者的职责

评审清单见 [代码评审流程与清单](0818_Tools_Git_ReviewChecklist.md)。要点：快速响应（24
小时内）、评论具体且友善、区分“必须修改”与“建议”。

## 合并

按团队约定选择合并方式，见 [Squash merge 与 Rebase
merge](0820_Tools_Git_SquashMerge.md)。合并后删除分支，并确认 issue 已关闭。

## 常用 GitHub 功能

  - Draft PR、Reviewers、Assignees、Labels、Milestone。
  - `Closes #123` 关键字自动关闭 issue。
  - Suggested changes：评审者直接提出可一键采纳的修改，见 [Code Review
    与评论建议](0480_Tools_Github_CodeReview.md)。
  - 基础操作见 [Pull Requests](0301_Tools_Github_PullRequests.md)。

## Reference

  - [GitHub - Helping others review your
    changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)
  - [Google Engineering Practices - The CL author's
    guide](https://google.github.io/eng-practices/review/developer/)
