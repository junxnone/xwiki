-----

| Title     | Tools Git CICost                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:55Z`                               |
| Updated @ | `2026-12-15T10:02:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/876) |

-----

# 监控与 CI 成本

随着项目与团队成长，CI 的**时间、金钱和排队等待**会逐渐成为负担。需要像监控服务一样监控流水线，并有针对性地优化。

## 应该监控什么

| 指标               | 含义               | 关注点                |
| ---------------- | ---------------- | ------------------ |
| 流水线时长（p50 / p95） | 开发者等待的时间         | 超过 10\~15 分钟就影响效率  |
| 成功率              | 通过的运行占比          | 低说明有不稳定测试或环境问题     |
| 排队时间             | 作业等待 Runner 的时间  | 自托管 Runner 容量不足的信号 |
| 重试率              | 失败后重新运行的比例       | 反映 flaky 测试        |
| 运行分钟数 / 成本       | 按平台和 Runner 类型计费 | 费用预算               |
| 缓存命中率            | 依赖缓存的有效性         | 命中率低则安装时间长         |

## 获取数据

``` bash
# 近期运行的耗时与结果
gh run list --workflow=ci.yml --limit 50 \
  --json conclusion,createdAt,updatedAt,name,event \
  -q '.[] | [.name, .conclusion, .createdAt, .updatedAt] | @tsv'

# 某次运行各 job 的耗时
gh run view <run-id> --json jobs -q '.jobs[] | [.name, .startedAt, .completedAt] | @tsv'
```

GitHub 提供的页面：

  - 仓库 `Actions → Usage metrics`（组织级别有汇总）：按工作流、Runner 类型统计分钟数。
  - `Settings → Billing` 查看额度与费用。
  - Performance metrics：作业的平均运行时间与失败率。

更完整的可以把数据导出到仪表盘（Grafana、Datadog），或使用第三方 CI 分析工具。

## 计费概念（GitHub Actions）

  - **公共仓库**：使用托管 Runner 免费。
  - **私有仓库**：每个套餐含一定免费分钟，超出按分钟计费；不同 OS 倍率不同（Linux 1×，Windows 约 2×，macOS
    约 10×），更大规格的 Runner 单价更高。
  - 存储（artifacts、缓存、包）也有额度，超出计费。
  - 自托管 Runner 不收 Actions 分钟费，但需要自己承担服务器成本，见 [自托管
    Runner](0487_Tools_Github_actions_SelfHosted.md)。

具体额度与倍率以官方文档为准，会随时间调整。

## 降低成本的手段

### 减少运行次数

  - 用路径过滤，文档改动不触发构建，见 [触发条件与事件](0869_Tools_Github_actions_Triggers.md)。
  - 对同一分支的过期运行使用 `concurrency` 自动取消。
  - 草稿 PR 跳过重型作业。
  - 把重型测试放到合并后或定时（夜间），而不是每个 PR。

### 减少每次运行的时间

  - 缓存依赖与构建产物：[缓存依赖](0485_Tools_Github_actions_Cache.md)。
  - 浅克隆、稀疏检出：[浅克隆与稀疏检出加速 CI](0852_Tools_Git_CIClone.md)。
  - 并行与矩阵拆分，见
    [矩阵构建](0484_Tools_Github_actions_Matrix.md)；但注意并行会增加总分钟数，权衡**墙钟时间**与**计费时间**。
  - 失败尽早退出（`fail-fast`），把快的检查放前面。
  - 使用更合适的 Runner 规格：不是越大越划算，要测量。

### 减少存储

  - 设置 artifact 保留天数：`retention-days: 7`。
  - 清理旧缓存、旧的包版本与 Release 附件。
  - 不要把大型构建产物当成 artifact 反复上传。

<!-- end list -->

``` yaml
- uses: actions/upload-artifact@v4
  with:
    name: report
    path: report/
    retention-days: 3
```

### 选择合适的运行位置

  - 构建量大、对安全与环境有特殊要求时，使用自托管 Runner（弹性伸缩、使用 Spot 实例）。
  - macOS 作业最贵，只在必须时使用，并尽量缩短。

## 治理

1.  给组织和仓库设置**支出上限与告警**。
2.  每月回顾“最耗时 / 最耗钱的工作流 Top 10”。
3.  为每条流水线指定负责人。
4.  新增工作流评审时，估算其触发频率与耗时，设计原则见 [CI 流水线设计原则](0873_Tools_Git_CIDesign.md)。

## 常见的浪费

| 现象                 | 原因                           |
| ------------------ | ---------------------------- |
| 同一 PR 反复推送都完整跑一遍   | 没有 `concurrency` 取消旧运行       |
| 每次构建都重新下载依赖        | 没有缓存或 key 设计不佳               |
| 定时任务跑在无人使用的仓库      | 忘了停用                         |
| 失败后自动重试 3 次        | 掩盖了 flaky，成本翻倍，应修复           |
| 矩阵规模过大（OS × 版本全组合） | 用 `include` / `exclude` 精简组合 |

## Reference

  - [GitHub Docs - About billing for GitHub
    Actions](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions)
  - [GitHub Docs - Viewing job execution
    time](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows)
