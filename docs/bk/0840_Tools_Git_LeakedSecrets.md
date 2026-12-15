-----

| Title     | Tools Git LeakedSecrets                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:49:46Z`                               |
| Updated @ | `2026-12-15T10:01:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/840) |

-----

# 清理泄露的密钥

把密码、令牌、私钥等敏感信息提交到仓库（尤其是推送到公开仓库）时，要把它当成**已经泄露**处理。顺序非常重要：**先让密钥失效，再清理历史**。

## 第一步（立即）：让密钥失效

删除代码、重写历史**都不能撤回已经泄露的密钥**，因为：

  - 爬虫会在几秒到几分钟内扫描新推送的公开仓库。
  - 已有人 clone 或 fork，或者缓存了 PR 页面与提交页面。
  - GitHub 上的旧提交可能仍通过哈希访问。

所以必须：

1.  **立即吊销 / 轮换**：云账号密钥、API 令牌、数据库密码、SSH 私钥、签名证书等。
2.  检查该密钥在泄露期间的使用日志，确认是否被滥用。
3.  评估影响范围（可访问哪些资源），必要时通知相关方。

GitHub 的 Secret Scanning 会自动通知并（对合作伙伴服务）自动吊销常见令牌，但不要依赖它。

## 第二步：从代码中移除

``` bash
# 将密钥改为从环境变量或密钥管理系统读取
git rm --cached .env
echo ".env" >> .gitignore
git commit -m "Remove secrets from repository"
```

## 第三步：清理历史

### 使用 git filter-repo

``` bash
git clone --mirror git@github.com:org/repo.git
cd repo.git

# 删除整个文件
git filter-repo --path config/secrets.yml --invert-paths

# 或替换文本
echo 'AKIAIOSFODNN7EXAMPLE==>***REMOVED***' > replacements.txt
git filter-repo --replace-text replacements.txt
```

详见 [filter-repo 改写历史](0807_Tools_Git_FilterRepo.md)。BFG 也可完成同样的工作：

``` bash
java -jar bfg.jar --replace-text passwords.txt repo.git
java -jar bfg.jar --delete-files id_rsa repo.git
```

### 回收并强制推送

``` bash
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git push --force --all
git push --force --tags
```

## 第四步：处理残留

  - 通知协作者**重新克隆**，防止旧历史被推回。
  - 联系 GitHub Support，清除缓存的提交、PR 的 diff 视图，并清理 fork 网络中的悬空引用。
  - 关闭并重新创建引用旧提交的 PR。
  - 清理 CI 日志、构建缓存、Docker 镜像层中可能带出的密钥。

## 预防

| 措施              | 说明                                                                   |
| --------------- | -------------------------------------------------------------------- |
| `.gitignore`    | 提前排除 `.env`、`*.pem`、`credentials.json`                               |
| 提交前扫描           | gitleaks、detect-secrets，见 [提交前检查](0827_Tools_Git_PreCommitChecks.md) |
| Push Protection | GitHub 在推送时拦截已知格式的密钥                                                 |
| 密钥管理            | Vault、云厂商 Secrets Manager，应用运行时再读取                                   |
| CI 中使用 Secrets  | 见 [Actions Secrets 与环境](0871_Tools_Github_actions_Secrets.md)        |
| 最小权限            | 令牌只给必要的范围，并设置过期时间                                                    |

## 检查历史中是否有密钥

``` bash
gitleaks detect --source . --log-opts="--all"
trufflehog git file://. --only-verified
```

## Reference

  - [GitHub - Removing sensitive data from a
    repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository)
  - [GitHub - Secret
    scanning](https://docs.github.com/en/code-security/secret-scanning/introduction/about-secret-scanning)
