-----

| Title     | Tools Git Signing                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:43:16Z`                               |
| Updated @ | `2026-12-15T10:00:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/816) |

-----

# 签名提交 GPG SSH

提交里的作者和邮箱可以随意伪造，任何人都能写成别人的名字。**签名提交**用密钥对提交进行数字签名，让他人验证“这个提交确实出自持有该密钥的人”。GitHub
上验证通过的提交会显示绿色 **Verified** 标记。

## 三种签名方式

| 方式     | 要求                 | 特点                   |
| ------ | ------------------ | -------------------- |
| GPG    | gpg 与密钥对           | 历史最久，生态完整，配置较繁琐      |
| SSH    | Git 2.34+ 与 SSH 密钥 | **最简单**，复用已有的 SSH 密钥 |
| S/MIME | X.509 证书           | 企业 PKI 场景            |

## 使用 SSH 密钥签名（推荐）

``` bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true       # 默认所有提交签名
git config --global tag.gpgsign true
```

然后在 GitHub 的 `Settings → SSH and GPG keys` 中**再添加一次同一个公钥**，类型选择 “Signing
Key”。

本地验证需要一个允许列表：

``` bash
echo "you@example.com $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

## 使用 GPG 签名

``` bash
gpg --full-generate-key                      # 生成密钥（建议 ed25519 / RSA 4096）
gpg --list-secret-keys --keyid-format=long   # 取得密钥 ID
git config --global user.signingkey <KEYID>
git config --global commit.gpgsign true
gpg --armor --export <KEYID>                 # 导出公钥并添加到 GitHub
```

邮箱必须与密钥中的 UID 以及 GitHub 账号已验证的邮箱一致。

## 创建与验证

``` bash
git commit -S -m "Signed commit"      # 指定签名（已设 gpgsign 则可省略 -S）
git tag -s v1.0.0 -m "Release"        # 签名标签
git log --show-signature              # 查看签名信息
git verify-commit <sha>
git verify-tag v1.0.0
```

## 常见问题

| 现象                            | 处理                                                                                 |
| ----------------------------- | ---------------------------------------------------------------------------------- |
| `gpg failed to sign the data` | 终端无法弹出口令输入：`export GPG_TTY=$(tty)`                                                 |
| GitHub 显示 Unverified          | 邮箱与密钥或账号不一致；公钥未添加为 Signing Key                                                     |
| 变基后签名丢失                       | rebase / amend 会生成新提交，需要重新签名：`git rebase --exec 'git commit --amend --no-edit -S'` |

## 与分支保护结合

在 [分支保护](0813_Tools_Git_Codeowners.md) 中启用 “Require signed
commits”，可强制要求所有提交均已验证。通过网页或 GitHub 机器人产生的提交由 GitHub
自己签名，同样显示 Verified。

## Reference

  - [GitHub - About commit signature
    verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
  - [Pro Git - Signing Your
    Work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
