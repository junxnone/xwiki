-----

| Title     | Tools Git Husky                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:46:16Z`                               |
| Updated @ | `2026-12-15T10:01:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/826) |

-----

# husky 与 lint-staged

[pre-commit](0117_Tools_Git_precommit.md) 框架偏向 Python 生态，而在 JavaScript /
TypeScript 项目里，更常用 **husky** 管理 Git 钩子，并配合 **lint-staged**
只检查**暂存的文件**，让提交前的检查又快又准。

## 为什么需要它们

原生钩子位于 `.git/hooks/`，**不会随仓库共享**。husky 把钩子脚本放进仓库（`.husky/`），并在安装依赖时自动配置
`core.hooksPath`，让整个团队用同一套钩子。钩子的基础原理见 [hooks](0470_Tools_Git_hooks.md)。

lint-staged 解决另一个问题：对整个项目跑 Lint 太慢，而且会报出与本次改动无关的旧问题。它**只对本次暂存的文件**执行命令。

## 安装与初始化

``` bash
npm install --save-dev husky lint-staged
npx husky init
```

`husky init` 会：

  - 在 `package.json` 的 `scripts` 中加入 `"prepare": "husky"`（`npm install`
    后自动启用钩子）。
  - 创建 `.husky/pre-commit` 示例文件。

## 配置 pre-commit

`.husky/pre-commit`：

``` sh
npx lint-staged
```

`package.json`：

``` json
{
  "lint-staged": {
    "*.{js,ts,tsx}": ["eslint --fix", "prettier --write"],
    "*.{json,md,css}": "prettier --write",
    "*.py": "ruff check --fix"
  }
}
```

提交时，lint-staged 会：

1.  找出已暂存的文件，按 glob 匹配执行命令。
2.  命令修改了文件（如自动格式化）后，自动把修改重新加入暂存区。
3.  任何一个命令失败（退出码非 0），提交被中止。

## 提交信息校验

配合 commitlint 检查提交信息是否符合 [Conventional
Commits](0469_Tools_Git_ConventionalCommits.md)：

``` bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
echo "export default { extends: ['@commitlint/config-conventional'] };" > commitlint.config.js
echo 'npx --no -- commitlint --edit "$1"' > .husky/commit-msg
```

## 常用钩子

| 钩子           | 时机      | 典型用途      |
| ------------ | ------- | --------- |
| `pre-commit` | 提交前     | Lint、格式化  |
| `commit-msg` | 提交信息编辑后 | 校验信息格式    |
| `pre-push`   | 推送前     | 运行测试、类型检查 |

## 注意事项

  - 钩子可以被 `git commit --no-verify` 跳过，所以**服务端 / CI 必须再检查一次**，见
    [提交前检查](0827_Tools_Git_PreCommitChecks.md)。
  - `pre-commit` 保持在**几秒内**完成，耗时的测试放到 `pre-push` 或 CI。
  - CI 环境不需要钩子，可设置 `HUSKY=0` 跳过安装。
  - 在 monorepo 中，lint-staged 按子目录配置多个规则文件。

## Reference

  - [husky](https://typicode.github.io/husky/)
  - [lint-staged](https://github.com/lint-staged/lint-staged)
