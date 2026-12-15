-----

| Title     | Tools Git ReviewChecklist                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:20Z`                               |
| Updated @ | `2026-12-15T10:00:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/818) |

-----

# 代码评审流程与清单

代码评审（Code Review）既是发现缺陷的手段，也是知识共享和统一风格的过程。有流程、有清单，评审才不会流于形式。

## 评审流程

    作者自查 ──> 提交 PR ──> CI 通过 ──> 评审者评审 ──> 修改/讨论 ──> 批准 ──> 合并

1.  **作者**：自查、保证 CI 通过、写清描述，请求评审。
2.  **评审者**：先看描述理解目的，再看设计，最后看细节。
3.  **反馈**：使用评论、Suggested change，区分阻塞与非阻塞。
4.  **批准**：所有阻塞问题解决后批准，必要时请求二次评审。
5.  **合并**：由作者或维护者合并。

## 评审清单

### 设计

  - 改动解决的是正确的问题吗？有没有更简单的方案？
  - 与现有架构、模块边界是否一致？
  - 是否引入了不必要的复杂度或重复？

### 正确性

  - 是否处理了边界条件、空值、错误路径？
  - 并发、资源释放、事务与幂等性是否正确？
  - 与需求或 issue 描述是否一致？

### 测试

  - 新增与修改的行为有测试覆盖吗？
  - 测试是否真的验证了行为，而不只是追求覆盖率？
  - 失败场景有测试吗？

### 可读性与可维护性

  - 命名是否清晰，注释解释的是“为什么”？
  - 函数是否过长，职责是否单一？
  - 是否遵循项目的代码风格（最好由 Lint 自动检查）？

### 安全与性能

  - 输入是否校验，有无注入、越权、敏感信息泄露？
  - 日志中是否打印了密钥、个人信息？
  - 有无明显的性能陷阱（循环中的查询、无界的内存增长）？

### 其他

  - 文档、变更日志、迁移脚本是否同步更新？
  - 向后兼容性、配置变更、回滚方案？

## 评论的写法

  - 针对**代码**，而不是针对**人**。
  - 提问而非命令：“这里如果 `items` 为空会怎样？”
  - 标注优先级：`blocking:`、`nit:`（细节，可不改）、`question:`、`suggestion:`。
  - 肯定做得好的地方。

## 提高效率的做法

  - 能自动化的交给工具：格式化、Lint、类型检查、依赖扫描，见
    [提交时自动检查与格式化](0827_Tools_Git_PreCommitChecks.md)。
  - 约定响应时限，避免 PR 长期悬挂。
  - 使用 [CODEOWNERS](0813_Tools_Git_Codeowners.md) 自动分配评审者。
  - 超大 PR 先要求拆分，见 [小步提交与大型变更拆分](0819_Tools_Git_SmallCommits.md)。

作者一侧的做法见 [Pull Request 最佳实践](0817_Tools_Git_PRPractice.md)。

## Reference

  - [Google Engineering Practices - Code
    Review](https://google.github.io/eng-practices/review/)
  - [GitHub - Reviewing proposed changes in a pull
    request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests)
