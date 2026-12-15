-----

| Title     | Tools Git Gerrit                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:54:25Z`                               |
| Updated @ | `2026-12-15T10:02:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/865) |

-----

# Gerrit 代码评审

Gerrit 是 Google 开源的**基于 Git 的代码评审系统**，Android、Chromium、OpenStack、Eclipse
等项目使用它。它的核心理念是：**提交先进入评审队列，通过后才合入分支**，评审与历史管理一体化。

## 与 Pull Request 模型的差异

|        | GitHub / GitLab PR | Gerrit                                     |
| ------ | ------------------ | ------------------------------------------ |
| 评审单位   | 一个分支（含多个提交）        | **每一个提交（Change）** 单独评审                     |
| 提交方式   | `git push` 到自己的分支  | `git push origin HEAD:refs/for/main`       |
| 修改后的更新 | 追加提交               | **修改同一个提交**（amend），形成新的 Patch Set          |
| 历史     | 可含大量修复提交           | 强调线性、干净的历史                                 |
| 合并     | 点击合并按钮             | 评审通过并 Submit 后，自动 cherry-pick 或 rebase 到主干 |
| 投票     | 批准 / 请求修改          | Code-Review（-2\~+2）、Verified（-1\~+1）等标签    |

## 基本流程

    开发者 ──push refs/for/main──> Gerrit（生成 Change）
                ▲                     │
                │ amend 后再次 push    ├─ CI 验证（Verified +1）
                │ （新 Patch Set）     ├─ 评审者打分（Code-Review +2）
                └──────────────────────┘
                                       └─ Submit ──> 合入 main

## 日常使用

``` bash
# 克隆并安装 Change-Id 钩子
git clone ssh://user@gerrit.example.com:29418/project
scp -p -P 29418 user@gerrit.example.com:hooks/commit-msg project/.git/hooks/

# 创建提交，钩子会在提交信息末尾自动加上 Change-Id
git commit -m "Add CSV export"

# 推送到评审
git push origin HEAD:refs/for/main

# 根据评审意见修改，保持 Change-Id 不变
git commit --amend
git push origin HEAD:refs/for/main      # 同一个 Change 的新 Patch Set
```

`Change-Id` 是提交信息里的一行，Gerrit 靠它把多次推送识别为同一个 Change，**amend 时不要删掉它**。

常用推送选项：

``` bash
git push origin HEAD:refs/for/main%topic=csv-export,r=reviewer@example.com
git push origin HEAD:refs/for/main%wip        # 标记为进行中，不通知评审者
```

## 评审与提交

| 标签          | 范围        | 含义                         |
| ----------- | --------- | -------------------------- |
| Code-Review | \-2 \~ +2 | \-2 否决，+2 允许提交             |
| Verified    | \-1 \~ +1 | CI 验证结果                    |
| 自定义标签       | —         | 如 Static-Analysis、Security |

满足提交规则（如 Code-Review +2 且 Verified +1）后，点击 **Submit**。项目可配置提交方式：Fast
Forward Only、Merge If Necessary、Rebase Always、Cherry Pick 等。

## 关系链（Relation chain）

连续的多个提交会形成依赖链：每个提交各自评审，但按顺序合入，这就是“**堆叠式评审**”，和
[小步提交与大型变更拆分](0819_Tools_Git_SmallCommits.md) 里的堆叠
PR 理念一致。

## 适用与代价

适合：

  - 对代码质量、历史整洁度要求极高的大型项目。
  - 需要严格门禁（必须评审、必须验证）的组织。

代价：

  - 学习曲线陡，习惯 PR 流程的人需要适应。
  - 界面较老，社区协作体验不如 GitHub。
  - 需要自己部署和维护。

替代方案与对比见 [代码托管平台对比](0868_Tools_Git_Platforms.md)；评审实践见
[代码评审流程与清单](0818_Tools_Git_ReviewChecklist.md)。

## Reference

  - [Gerrit Code Review](https://www.gerritcodereview.com/)
  - [Gerrit
    Documentation](https://gerrit-review.googlesource.com/Documentation/)
