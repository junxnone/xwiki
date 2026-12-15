-----

| Title     | Tools Git Monorepo                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:10Z`                               |
| Updated @ | `2026-12-15T10:01:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/823) |

-----

# monorepo 与 polyrepo

代码如何组织到仓库中，是影响协作、构建和发布的长期决策：把多个项目放进**一个仓库（monorepo）**，还是每个项目**独立仓库（polyrepo
/ multi-repo）**。

## 两种模型

    monorepo                       polyrepo
    repo/                          web-app/    (仓库 1)
    ├── apps/web                   api-server/ (仓库 2)
    ├── apps/api                   shared-lib/ (仓库 3)
    ├── libs/shared                infra/      (仓库 4)
    └── infra/

## 对比

| 维度      | monorepo             | polyrepo      |
| ------- | -------------------- | ------------- |
| 跨项目改动   | 一个提交、一个 PR 即可原子修改    | 需要多个仓库协调，分别发布 |
| 依赖管理    | 内部依赖始终是同一版本，无版本漂移    | 需要发布并升级版本号    |
| 代码复用与发现 | 容易，全仓库可搜索            | 需要跨仓库搜索       |
| 权限与隔离   | 粗粒度，需 CODEOWNERS 等补充 | 天然按仓库隔离       |
| 构建与 CI  | 需要增量构建、影响分析，否则越来越慢   | 每个仓库独立，简单     |
| 仓库体积与性能 | 变大后 Git 操作变慢，需要专门优化  | 各自较小          |
| 发布节奏    | 可统一，也可独立（需要工具）       | 天然独立          |

## 选择建议

选 **monorepo** 的情形：

  - 多个项目强耦合，经常一起修改，如前后端共享类型。
  - 希望统一工具链、代码规范和依赖版本。
  - 团队有能力投入构建工具与 CI 优化。

选 **polyrepo** 的情形：

  - 项目之间松耦合，由不同团队独立发布。
  - 需要严格的访问控制或对外开源其中一部分。
  - 技术栈差异巨大，没有共享的构建基础设施。

很多团队处于中间态：核心服务放一个 monorepo，独立的开源库单独成库。

## monorepo 的工程实践

  - **构建工具**：Bazel、Nx、Turborepo、Pants、Gradle、Lerna 等，提供增量构建、依赖图和缓存。
  - **CI 只跑受影响的部分**：根据变更路径或依赖图触发。
  - **代码所有权**：用 [CODEOWNERS](0813_Tools_Git_Codeowners.md) 分配目录责任。
  - **Git
    层面的优化**：[部分克隆](0822_Tools_Git_PartialClone.md)、[稀疏检出](0474_Tools_Git_SparseCheckout.md)、fsmonitor，见
    [大仓库性能优化](0850_Tools_Git_Performance.md)。
  - **统一版本策略**：全仓库同一版本，或每个包独立版本（changesets、release-please）。

## 在 polyrepo 中共享代码

  - 把公共代码发布为包，通过包管理器引入。
  - 用 [submodule](0114_Tools_Git_submodule.md) 或
    [subtree](0821_Tools_Git_subtree.md) 引用其他仓库。
  - 用 CI 的跨仓库触发联动测试。

## 迁移

从 polyrepo 合并为 monorepo，或反向拆分，都需要保留历史：见
[filter-repo](0807_Tools_Git_FilterRepo.md) 与
[迁移仓库与保留历史](0841_Tools_Git_Migrate.md)。

## Reference

  - [Monorepo.tools](https://monorepo.tools/)
  - [Google - Why Google stores billions of lines of code in a single
    repository](https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/)
