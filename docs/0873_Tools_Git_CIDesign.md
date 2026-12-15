---
Title | Tools Git CIDesign
-- | --
Created @ | `2026-12-15T09:58:49Z`
Updated @| `2026-12-15T10:02:43Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/xwiki/issues/873)

---
# CI 流水线设计原则

持续集成（CI）的目标是：**尽早、可靠、低成本地告诉开发者“这次改动是否安全”**。流水线设计得好，开发者信任它；设计得差，大家学会无视红灯、重试直到变绿。

## 核心原则

### 1. 快速反馈

- 提交到 CI 结果最好在 **10 分钟内**，PR 的核心检查更短。
- 分层执行：先跑快的（Lint、单元测试），失败即停；再跑慢的（集成测试、端到端）。

```
提交 ─> Lint/编译（1~2 分钟）─> 单元测试（3~5 分钟）─> 集成测试 ─> 端到端/部署（夜间或合并后）
```

### 2. 可靠、可重复

- 构建环境固定：容器镜像、锁定依赖版本（锁文件）。
- 避免依赖外部不稳定服务；测试里使用 mock 或本地容器。
- **消除不稳定测试（flaky tests）**：有则隔离、修复，而不是用重试掩盖。

### 3. 单一事实来源

- 流水线配置放在仓库里（Pipeline as code），与代码一起评审、版本化。
- 本地与 CI 运行**同一份脚本**（`make test`、`npm test`），CI 配置只调用它们，便于本地复现。

### 4. 构建一次，到处部署

- 构建一次产生制品（镜像、包），后续的测试环境、预发、生产都使用**同一个制品**，不要在每个环境重新构建。
- 制品带有可追溯的版本（提交 SHA），参见 [构建产物 artifacts](0486_Tools_Github_actions_Artifacts.md)。

### 5. 失败要明确、可行动

- 错误信息告诉人“哪里错了、怎么修”。
- 测试报告、覆盖率、日志作为产物保存。
- 失败时通知提交者，而不是全员刷屏。

### 6. 主干永远保持绿色

- 红色主干优先修复或回退（revert），而不是继续叠加提交。
- 用分支保护要求 CI 通过才能合并，见 [分支保护](0813_Tools_Git_Codeowners.md)。

## 结构化设计

### 流水线阶段

| 阶段 | 内容 | 触发 |
|---|---|---|
| 提交阶段 | 编译、Lint、单元测试 | 每次 push / PR |
| 验证阶段 | 集成、契约、安全扫描 | 每次 PR 或合并后 |
| 发布阶段 | 打包、签名、发布制品 | 打标签、合并主干 |
| 部署阶段 | 预发 → 生产（含审批） | 手动审批或自动 |

### 并行与依赖

- 无依赖的作业并行运行（矩阵、拆分测试），见 [矩阵构建](0484_Tools_Github_actions_Matrix.md)。
- 把大型测试集拆分到多个 Runner，按历史耗时均衡。
- 只构建**受影响**的部分（路径过滤、依赖图），尤其在 [monorepo](0823_Tools_Git_Monorepo.md) 中。

### 缓存与加速

- 缓存依赖与构建中间产物，见 [缓存依赖](0485_Tools_Github_actions_Cache.md)。
- 减少代码检出时间，见 [浅克隆与稀疏检出加速 CI](0852_Tools_Git_CIClone.md)。
- 用轻量基础镜像，预装常用工具。

## 安全

- Secrets 只授予需要的作业与环境，见 [Secrets 与环境](0871_Tools_Github_actions_Secrets.md)。
- 第三方 Action / 镜像固定到哈希，定期更新，见 [Dependabot 与密钥扫描](0858_Tools_Github_Dependabot.md)。
- 不要让不可信的 PR 代码在带有 Secrets 的环境中运行。
- 自托管 Runner 使用临时（ephemeral）实例，见 [自托管 Runner](0487_Tools_Github_actions_SelfHosted.md)。

## 反模式

| 反模式 | 问题 | 改进 |
|---|---|---|
| 一个巨大的、串行的脚本 | 慢、难定位失败 | 拆分阶段、并行 |
| 总是重试直到通过 | 掩盖 flaky 测试 | 修复或隔离 |
| 业务逻辑堆在 CI 的 YAML 里 | 难本地调试、强绑定平台 | 逻辑放到脚本，YAML 只编排 |
| 每个环境重新构建 | 测试与生产不一致 | 构建一次，晋升制品 |
| 无人维护的流水线 | 越来越慢、越来越脆弱 | 指定负责人，监控耗时与成功率，见 [监控与 CI 成本](0876_Tools_Git_CICost.md) |

## 度量

关注几个指标：**流水线时长**、**成功率**、**平均恢复时间**、**不稳定测试数量**、**排队等待时间**。它们对应 DORA 指标中的交付效率与稳定性。

## Reference

- [Martin Fowler - Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [Google SRE / DORA - Capabilities: Continuous integration](https://dora.dev/capabilities/continuous-integration/)

