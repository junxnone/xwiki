-----

| Title     | Programing Review Checklist                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-01T01:22:43Z`                               |
| Updated @ | `2026-12-01T01:22:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/553) |

-----

# 代码评审清单

**代码评审（Code
Review）**的价值取决于评审者**看什么**。没有清单时，评审容易沦为"挑格式、看有没有明显错误"；有清单时，能系统覆盖**正确性、设计、可读性、测试、安全、性能、兼容性**，并让评审质量**不依赖于评审者的经验**。本文是一份可直接用于
[Pull Request](0301_Tools_Github_PullRequests.md) 评审的清单。流程见 [Code
Review](0480_Tools_Github_CodeReview.md)。

## 原则：人看人擅长的

``` mermaid
flowchart LR
    A["自动化 CI 与 钩子 格式化 lint 静态分析 测试 覆盖率"] --> B["人工评审 聚焦 设计 逻辑 可维护 业务正确性 安全"]
    B --> C["合并"]
```

图中：**机器能检查的交给机器**（格式见
[clang-format](0551_Programing_Format_clangformat.md)、[ruff](0550_Programing_Lint_ruff.md)，静态分析见
[clang-tidy](0548_Programing_Lint_clangtidy.md)、[cppcheck](0549_Programing_Lint_cppcheck.md)，测试见
[CTest](0547_Programing_test_CTest.md)、[pytest](0543_Programing_test_pytest.md)），人工评审时间用在机器看不见的事上：设计是否合理、逻辑是否正确、是否容易维护。

## 评审前：确认 PR 本身

| 项                 | 问题                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| ✅ **目的清晰**        | PR 描述说明了**做什么、为什么**，关联 issue（`Closes #123`），见 [Issues 与 Projects](0479_Tools_Github_Issues.md) |
| ✅ **大小合理**        | 一次只做一件事；建议 \< 400 行（超大改动要求拆分），见 [交互式 rebase](0466_Tools_Git_InteractiveRebase.md)              |
| ✅ **CI 通过**       | 构建、测试、lint 全绿，不要评审失败中的 PR                                                                      |
| ✅ **提交整洁**        | 每个提交自洽、说明清楚，遵循 [提交信息规范](0469_Tools_Git_ConventionalCommits.md)                                 |
| ✅ **有测试/有说明如何验证** | 见下"测试"                                                                                         |
| ✅ **无无关改动**       | 不夹带格式化、顺手重构                                                                                    |

## 正确性与逻辑

  - 代码是否**真的实现了需求**？有没有误解需求？
  - **边界条件**：空输入、零、负数、最大值、重复、Unicode、时区、浮点精度；
  - **错误处理**：每个可能失败的调用是否检查？错误是否被吞掉？失败后状态是否一致（回滚/清理）？
  - **资源管理**：内存、文件、锁、连接、线程是否在所有路径（含异常）上释放？
  - **并发**：共享数据是否有同步？锁顺序？竞态？见
    [ThreadSanitizer](0540_Programing_Debug_TSan.md)、[多线程调试](0531_Programing_Debug_GDB_Thread.md)；
  - **类型与转换**：整数溢出、符号混用、窄化；见
    [UndefinedBehaviorSanitizer](0539_Programing_Debug_UBSan.md)；
  - 条件判断是否**写反**、`==`/`=`、短路求值副作用、循环终止条件；
  - C/C++：**内存安全**（越界、释放后使用、未初始化），见
    [AddressSanitizer](0538_Programing_Debug_ASan.md)、[Valgrind](0541_Programing_Debug_Valgrind.md)；
  - 时间/随机/外部状态：是否可测试（可注入）。

## 设计与架构

| 问题                   | 关注点                                                                           |
| -------------------- | ----------------------------------------------------------------------------- |
| 放在**正确的位置**吗？        | 职责是否属于该模块/层；是否破坏分层与依赖方向                                                       |
| 是否**过度设计**或**设计不足**？ | 现在需要的最简方案 vs 过早抽象                                                             |
| 与现有风格/模式一致？          | 复用已有工具，而非另造轮子                                                                 |
| 公共接口（API/ABI）        | 是否**稳定**、命名清晰、参数最少；破坏性变更有迁移计划                                                 |
| **耦合**               | 新依赖是否合理（引入大库的代价）、循环依赖，见 [target 与现代 CMake](0509_Build_Cmake_Target.md) 的依赖可见性 |
| 可扩展性/配置              | 硬编码常量应否成为配置                                                                   |
| 向后兼容                 | 数据格式、配置、协议、数据库迁移                                                              |

## 可读性与可维护性

  - 命名**表达意图**（变量、函数、类），见 [变量命名](0278_X_Var.md)；
  - 函数**短小**、只做一件事；嵌套不超过 3 层；
  - **注释说明"为什么"**，而不是复述代码；过时/误导的注释要删；
  - 无死代码、被注释掉的代码、`TODO` 无人跟进、调试 `print`；
  - 魔法数字、重复代码（DRY，但不盲目抽象）；
  - 一致的错误处理与日志风格，见 [日志调试](0527_Programing_Debug_Logging.md)。

## 测试

| 检查                  | 说明                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| 有**新增/修改的测试**覆盖新行为？ | bug 修复必须有**回归测试**，见 [集成测试与回归测试](0546_Programing_test_Integration.md)                            |
| 测试**真的会失败**吗？       | 断言有效（不是总通过），见 [pytest](0543_Programing_test_pytest.md)、[Catch2](0542_Programing_test_Catch2.md) |
| 覆盖**边界与错误路径**？      | 而不仅是"快乐路径"，见 [测试覆盖率](0545_Programing_test_Coverage.md)                                          |
| 测试**稳定、独立、快速**？     | 无睡眠等待、无顺序依赖、无外部网络                                                                               |
| mock 使用恰当？          | 不过度 mock 内部实现，见 [mock](0544_Programing_test_mock.md)                                            |
| 手工验证步骤/截图           | UI 或难自动化的改动                                                                                     |

## 安全

  - **输入校验与输出转义**：注入（SQL/命令/路径遍历/XSS）；
  - **认证与授权**：每个新入口是否检查权限；
  - **密钥与凭据**：无硬编码密码/令牌，不写入日志，见 [Git 配置](0112_Tools_Git_config.md) 与
    [.gitignore](0458_Tools_Git_ignore.md)；
  - **依赖**：新增依赖的来源、许可证（见 [开源协议](0147_X_OpenSourceLicense.md)）、已知漏洞；
  - 加密：使用成熟库，不自造；随机数用安全随机源；
  - 日志/错误信息不泄露敏感数据；
  - C/C++：缓冲区、格式化字符串、整数溢出、`unsafe` 块（Rust）。

## 性能与资源

  - 热点路径的**算法复杂度**（嵌套循环、N+1 查询）；
  - 不必要的**拷贝/分配**；大对象按值传递（`performance-*`，见
    [clang-tidy](0548_Programing_Lint_clangtidy.md)）；
  - I/O 与锁持有时间；缓存是否合理、失效策略；
  - 内存增长/泄漏；
  - 有性能要求时是否有**基准**（避免凭感觉），优化选项见
    [优化选项](0499_Programing_Compiler_GCC_Optimize.md)。

## 兼容性与运维

| 项           | 问题                                                                                                                |
| ----------- | ----------------------------------------------------------------------------------------------------------------- |
| 平台/编译器/语言版本 | 是否在支持矩阵内，见 [矩阵构建](0484_Tools_Github_actions_Matrix.md)                                                            |
| 构建系统        | 依赖声明是否完整，见 [find\_package 与 Config 文件](0510_Build_Cmake_FindPackage.md)、[vcpkg](0518_Programing_Package_vcpkg.md) |
| 配置与迁移       | 新配置项有默认值与文档；数据库迁移可回滚                                                                                              |
| 可观测性        | 关键路径有日志/指标，错误可定位                                                                                                  |
| 发布与回滚       | 是否可通过功能开关灰度，见 [Trunk Based](0468_Tools_Git_TrunkBased.md)                                                         |
| 文档          | README、API 文档、变更日志，见 [Releases](0481_Tools_Github_Releases.md)                                                    |

## 评审者的行为准则

1.  **对代码不对人**；用"我们"、提问代替命令（"这里是否考虑……？"）；
2.  **区分级别**：`blocking`（必须改）、`suggestion`（建议）、`nit`（小问题）、`question`（疑问）、`praise`（赞赏）；
3.  说明**原因**与可行的替代方案（GitHub 的 *suggested change*），见 [Code
    Review](0480_Tools_Github_CodeReview.md)；
4.  **及时**（目标 24 小时内），大 PR 先给整体反馈，再看细节；
5.  不纠结个人偏好；有团队规范时以规范为准；
6.  评审也是学习：不理解就问；发现好设计要肯定；
7.  **批准的含义**：我认为这段代码**可以合入并由我们共同负责**。

## 作者的响应

  - 逐条回应：同意就改并标记 resolved；不同意礼貌解释理由；
  - 修改用**新提交**（便于评审者看增量），最后再整理，见 [交互式
    rebase](0466_Tools_Git_InteractiveRebase.md)；
  - 不要把评审意见当成个人批评；
  - 评审中发现大问题，**先沟通设计**，不要在 PR 里反复推翻。

## 可复制的 PR 模板

``` markdown
## 变更说明
<!-- 做了什么、为什么 -->

## 关联
Closes #

## 如何验证
- [ ] 单元测试已添加/更新
- [ ] 手工验证步骤：

## 检查清单
- [ ] 通过 CI（构建/测试/lint）
- [ ] 无破坏性变更（或已在说明中标注）
- [ ] 文档/变更日志已更新
- [ ] 无敏感信息、无调试代码
```

放在 `.github/pull_request_template.md`，见 [Issues 与
Projects](0479_Tools_Github_Issues.md) 的模板机制。

## 常见问题

1.  **清单太长没人用**：精简成团队认可的 8\~10 条，放入 PR 模板，并持续迭代。
2.  **评审总是流于形式**：让评审关注设计与测试，机器检查格式；限制 PR 大小。
3.  **评审等待时间长**：设置 CODEOWNERS 自动指派、轮值制度、目标响应时限。
4.  **对资深同事的代码不好意思提意见**：用清单客观化，提问语气。
5.  **紧急修复也要评审吗**：可先合入再补评审，但必须有事后评审与回归测试。

## 相关文章

  - [Code Review](0480_Tools_Github_CodeReview.md)
  - [提交信息规范 Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
  - [clang-format](0551_Programing_Format_clangformat.md)
  - [集成测试与回归测试](0546_Programing_test_Integration.md)
