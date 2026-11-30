-----

| Title     | Tools Git TrunkBased                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T19:25:12Z`                               |
| Updated @ | `2026-11-30T19:25:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/468) |

-----

# Trunk Based

**Trunk Based
Development（主干开发，TBD）**是一种分支策略：所有开发者**向同一条主干（`main`/trunk）频繁集成**——每天至少一次——分支寿命极短（小时到一两天），**未完成的功能用特性开关（feature
flag）隐藏**，而不是留在长期分支里。它是持续集成/持续交付（CI/CD）的核心实践，被 Google、Meta 等大型团队采用。与重分支的
[Git Flow](0467_Tools_Git_Flow.md) 形成对比。

## 核心思想

``` mermaid
flowchart LR
    A["开发者 A 小提交"] --> T["main 主干 始终可发布"]
    B["开发者 B 短命分支 小于 1 天"] --> T
    C["开发者 C 小提交"] --> T
    T --> CI["CI 自动构建 测试"]
    CI --> D["持续部署 功能开关控制可见性"]
```

图中：所有人的改动都**小步、快速**汇入主干；CI 对每次合入自动构建测试；主干**随时可以发布**，没做完的功能被开关关闭，对用户不可见。

| 原则        | 说明                                                         |
| --------- | ---------------------------------------------------------- |
| 主干始终可发布   | 合入前必须通过测试；坏提交要立即修复或回退，见 [revert](0461_Tools_Git_revert.md) |
| 分支寿命短     | 小于 1–2 天；或直接提交到主干（结对/小团队）                                  |
| 小批量提交     | 每次合入只有几十到几百行，易评审，冲突少                                       |
| 功能开关      | 未完成功能用配置/开关隐藏，代码已合入但不生效                                    |
| 自动化测试与 CI | 没有可靠的自动化测试，TBD 不可持续                                        |
| 发布与部署解耦   | 部署=代码上线，发布=打开开关，可灰度、可回滚                                    |

## 两种形态

| 形态              | 说明                                                 | 适合       |
| --------------- | -------------------------------------------------- | -------- |
| **直接提交主干**      | 开发者本地 `pull --rebase` 后直接 `push main`，配合结对编程与预提交检查 | 小团队、高度信任 |
| **短命功能分支 + PR** | 从主干拉出分支，**一天内**合回，PR 评审轻量快速（常见于 GitHub 团队）         | 大多数团队    |

``` bash
git switch main && git pull --rebase
git switch -c feat/small-change
# 做一点小改动，提交
git push -u origin feat/small-change      # 开 PR，CI 通过后合并
git switch main && git pull --rebase       # 合并后同步，删除分支
git branch -d feat/small-change
```

同步用 rebase 保持线性历史，见 [rebase](0274_Tools_Git_Rebase.md)；PR 流程见 [Pull
Requests](0301_Tools_Github_PullRequests.md)；常配合 **Squash merge** 让主干每个
PR 对应一个提交。

## 特性开关示例

``` python
# 代码已合入主干，但对用户不可见
if flags.is_enabled("new_checkout", user_id=user.id):
    return new_checkout_flow(cart)
return old_checkout_flow(cart)
```

| 开关类型 | 用途                      |
| ---- | ----------------------- |
| 发布开关 | 隐藏未完成功能，完成后打开           |
| 实验开关 | A/B 测试，按用户比例开放          |
| 运维开关 | 紧急关闭有问题的功能（kill switch） |
| 权限开关 | 按用户/套餐开放                |

开关要**定期清理**，否则代码里积累大量死分支；开关配置应来自配置服务/平台，可动态修改。

## 发布方式

  - **持续部署**：每次合入主干，自动部署（再用开关控制可见性）。
  - **发布分支**：需要版本化发布时，从主干在**某个提交**切出 `release/x.y`，**只接收 cherry-pick
    的修复**，主干继续前进，见
    [cherry-pick](0465_Tools_Git_CherryPick.md)、[tag](0116_Tools_Git_tag.md)。
  - 发布分支**不合回主干**（修复先在主干完成，再摘取到发布分支）。

## 与其他模型对比

|       | Trunk Based | GitHub Flow | Git Flow       |
| ----- | ----------- | ----------- | -------------- |
| 长期分支  | 只有主干        | 主干          | main + develop |
| 分支寿命  | 小时到 1–2 天   | 数天          | 数天到数周          |
| 发布节奏  | 持续          | 持续          | 按版本            |
| 对测试要求 | **很高**      | 高           | 中              |
| 合并冲突  | 少（小批量）      | 中           | 多              |
| 适合    | CI/CD 成熟团队  | Web 服务      | 版本化产品          |

## 落地条件与风险

| 条件       | 说明                                                                |
| -------- | ----------------------------------------------------------------- |
| 快速可靠的 CI | 每次合入几分钟内给出结果；**测试不稳定是头号杀手**                                       |
| 评审快      | PR 小、响应及时（目标数小时内），见 [代码评审清单](0553_Programing_Review_Checklist.md) |
| 分支保护     | 主干禁止直接推送破坏性改动，需 CI 通过                                             |
| 特性开关体系   | 否则未完成功能会阻塞发布                                                      |
| 监控与快速回滚  | 出问题能在分钟级回退或关开关                                                    |

## 常见问题

1.  **大功能怎么拆**：按垂直切片逐步合入，用开关隐藏；先合入基础设施、再接入界面。
2.  **多人改同一块代码**：小批量+频繁同步使冲突很小，比长分支更容易。
3.  **没有测试能用吗**：风险很大，先补自动化测试。
4.  **需要维护旧版本**：使用发布分支，只摘取修复。
5.  **CI/CD 配置**：见 [GitHub Actions](0122_Tools_Github_actions.md)。

## 相关文章

  - [Git Flow](0467_Tools_Git_Flow.md)
  - [提交信息规范 Conventional Commits](0469_Tools_Git_ConventionalCommits.md)
  - [代码评审清单](0553_Programing_Review_Checklist.md)
  - [GitHub Actions](0122_Tools_Github_actions.md)
