-----

| Title     | Tools Git SmallCommits                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:22Z`                               |
| Updated @ | `2026-12-15T10:01:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/819) |

-----

# 小步提交与大型变更拆分

小而聚焦的提交与 PR 更容易评审、回滚、二分定位和
cherry-pick。面对大型改动，核心思路是**把它拆成一系列每步都可独立合入且保持系统可用的小改动**。

## 为什么要小

| 方面   | 小提交 / 小 PR    | 大提交 / 大 PR   |
| ---- | ------------- | ------------ |
| 评审质量 | 容易看懂，能发现问题    | 评审者疲劳，倾向直接批准 |
| 回滚   | 精确撤销一件事       | 要么全撤销，要么手工拆  |
| 定位问题 | `bisect` 结果精确 | 定位到一大堆改动     |
| 合并冲突 | 少而小           | 多而难          |

## 原子提交

每个提交应当：

  - 只做**一件事**，能用一句话描述。
  - 编译、测试通过（不要让历史里出现坏状态，会破坏 `bisect`）。
  - 可以独立回滚。

编辑时用 `git add -p` 按块选择暂存，把工作区里混杂的改动拆成多个提交：

``` bash
git add -p
git commit -m "Refactor: extract parse_header"
git add -p
git commit -m "Add support for chunked encoding"
```

已经写成一个大提交的，参见 [拆分 合并 重排提交](0806_Tools_Git_RewriteCommits.md)。

## 拆分大型变更的策略

1.  **先重构，后改行为**：纯重构（不改行为）单独一个 PR，评审只需确认“行为不变”。
2.  **先加后换后删**：先新增新实现并行存在，再逐步迁移调用方，最后删除旧实现。
3.  **特性开关**：未完成的功能藏在开关后面，每个小 PR 都可以合入主干。
4.  **自底向上分层**：数据模型 → 服务层 → 接口 → UI，每层一个 PR。
5.  **机械改动单独处理**：大规模重命名、格式化独立成 PR，并写入 `.git-blame-ignore-revs`，见 [git
    blame](0789_Tools_Git_blame.md)。

## 堆叠 PR（stacked PRs）

当后一个改动依赖前一个，且前一个还在评审时：

    main ── PR1 (feature/step1) ── PR2 (feature/step2, base=step1) ── PR3 (base=step2)

PR2 以 `step1` 为目标分支；PR1 合并后，把 PR2 的目标改为 `main`。在父分支被 squash 合并后需要变基：

``` bash
git rebase --onto main <旧step1> step2
```

`git-branchless`、Graphite、`spr` 等工具可以简化堆叠 PR 的管理。

## 建议的量化参考

  - 单个提交：几十行，涉及少量文件。
  - 单个 PR：200\~400 行以内，评审时间不超过一小时。
  - 无法避免的大改动：事先与评审者沟通设计，并分阶段合入。

## Reference

  - [Google - Small
    CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
  - [Pro Git - Interactive
    Staging](https://git-scm.com/book/en/v2/Git-Tools-Interactive-Staging)
