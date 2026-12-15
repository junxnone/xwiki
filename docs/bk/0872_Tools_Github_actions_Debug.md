-----

| Title     | Tools Github actions Debug                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:58:47Z`                               |
| Updated @ | `2026-12-15T10:02:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/872) |

-----

# Actions 调试与排错

工作流失败或行为不符合预期时，需要系统地查看日志、复现环境、缩小范围。下面是常用的手段。

## 先读日志

  - 在 Actions 页面点开失败的 job，**展开失败的 step**，从第一个错误读起，而不是最后一个。
  - 页面右上角 `Download log archive` 可下载全部日志。
  - 重新运行：`Re-run failed jobs` 只重跑失败的作业；`Re-run all jobs` 全部重跑。

<!-- end list -->

``` bash
gh run list --workflow=ci.yml --limit 5
gh run view <run-id> --log-failed
gh run rerun <run-id> --failed
gh run watch <run-id>
```

## 开启调试日志

在仓库的 Secrets 或 Variables 中设置：

| 名称                     | 值      | 作用                  |
| ---------------------- | ------ | ------------------- |
| `ACTIONS_STEP_DEBUG`   | `true` | 输出每个 Action 的详细调试信息 |
| `ACTIONS_RUNNER_DEBUG` | `true` | 输出 Runner 的诊断信息     |

或者在重新运行时勾选 **Enable debug logging**。

## 在日志里输出上下文

``` yaml
- name: Dump context
  run: |
    echo "event: ${{ github.event_name }}  ref: ${{ github.ref }}"
    env | sort
  env:
    EVENT_JSON: ${{ toJSON(github.event) }}
```

注意不要把 Secrets 打印出来（见 [Secrets
与环境](0871_Tools_Github_actions_Secrets.md)）。

使用工作流命令分组、标注：

``` bash
echo "::group::Install"
npm ci
echo "::endgroup::"
echo "::warning file=app.js,line=10::Something odd"
echo "::error::Build failed"
```

## 常见错误与处理

| 现象                                       | 原因                                          | 处理                                                                     |
| ---------------------------------------- | ------------------------------------------- | ---------------------------------------------------------------------- |
| 工作流没有出现在列表 / 没有触发                        | 文件不在 `.github/workflows/`、YAML 语法错误、触发条件不匹配 | 检查路径、缩进、`on:` 过滤，见 [触发条件与事件](0869_Tools_Github_actions_Triggers.md)    |
| `Invalid workflow file`                  | YAML 错误                                     | 用 `actionlint` 或编辑器扩展校验                                                |
| `Resource not accessible by integration` | `GITHUB_TOKEN` 权限不足                         | 在 job 中声明 `permissions`                                                |
| `Permission denied` 执行脚本                 | 文件没有可执行位                                    | `git update-index --chmod=+x`，见 [filemode](0797_Tools_Git_filemode.md) |
| `command not found`                      | Runner 没有该工具                                | 使用 setup 类 Action 安装，或换镜像                                              |
| 路径找不到                                    | 忘了 `actions/checkout`                       | 添加检出步骤                                                                 |
| Windows 与 Linux 行为不同                     | 路径分隔符、换行符                                   | 指定 `shell: bash`，统一换行符，见 [CRLF 与 LF](0145_X_CRLF.md)                   |
| 缓存没生效                                    | key 变化频繁 / 路径错                              | 见 [缓存依赖](0485_Tools_Github_actions_Cache.md)                           |
| 表达式结果意外                                  | 字符串与布尔比较                                    | 注意 `'true'` 是字符串，使用 `== 'true'`                                        |
| `Secrets` 为空                             | fork 的 PR、环境未配置                             | 检查作用域                                                                  |

## 本地运行

[act](https://github.com/nektos/act) 可以在本地用 Docker 运行工作流，加快调试：

``` bash
act pull_request -j build
act -s MY_SECRET=value --container-architecture linux/amd64
```

与真实环境有差异（镜像、预装软件），适合调试逻辑，不能完全替代线上结果。

## 登录到 Runner 排查

使用 tmate 在运行中的 job 里打开 SSH 会话（只在需要时临时加入，用完删除）：

``` yaml
- name: Debug with tmate
  if: ${{ failure() }}
  uses: mxschmidt/action-tmate@v3
  timeout-minutes: 15
```

注意限制可连接的用户（`limit-access-to-actor: true`），避免泄露 Secrets。使用自托管 Runner
时可以直接登录机器，见 [自托管
Runner](0487_Tools_Github_actions_SelfHosted.md)。

## 使用条件步骤收集信息

``` yaml
- name: Upload logs on failure
  if: failure()
  uses: actions/upload-artifact@v4
  with:
    name: debug-logs
    path: |
      build/**/*.log
      /tmp/*.log
```

产物管理见 [构建产物 artifacts](0486_Tools_Github_actions_Artifacts.md)。

## 缩小范围的方法

1.  把问题工作流**最小化**，只保留失败的步骤。
2.  使用 `workflow_dispatch` 手动触发，反复试验。
3.  临时用 `git bisect` 定位引起 CI 失败的提交，见 [bisect](0471_Tools_Git_bisect.md)。
4.  对比最近一次成功与失败的运行：版本、环境、依赖是否变化。
5.  检查 GitHub 状态页（<https://www.githubstatus.com/）确认是否平台故障。>

## Reference

  - [GitHub Docs - Troubleshooting
    workflows](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows)
  - [actionlint](https://github.com/rhysd/actionlint)
