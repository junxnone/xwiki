-----

| Title     | Tools Github Permissions                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-15T09:52:13Z`                               |
| Updated @ | `2026-12-15T10:02:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/xwiki/issues/854) |

-----

# 仓库权限与团队

GitHub 通过**组织（Organization）→ 团队（Team）→
仓库**的结构管理权限。合理设计能够做到最小权限、易于审计、人员变动时少改动。

## 个人仓库与组织仓库

|         | 个人仓库                      | 组织仓库       |
| ------- | ------------------------- | ---------- |
| 拥有者     | 一个账号                      | 组织         |
| 协作者     | 逐个邀请（Collaborator），权限只有读写 | 团队 + 细粒度角色 |
| 权限粒度    | 粗                         | 细，支持自定义角色  |
| 审计与 SSO | 无                         | 有          |

多人协作的项目建议建立组织。

## 仓库角色

| 角色           | 能做什么                                   |
| ------------ | -------------------------------------- |
| **Read**     | 查看、克隆、评论 Issue/PR                      |
| **Triage**   | Read + 管理 Issue / PR（打标签、分配、关闭），不能推送代码 |
| **Write**    | Triage + 推送代码、合并 PR                    |
| **Maintain** | Write + 管理仓库（不含敏感设置）                   |
| **Admin**    | 全部权限，包括删除仓库、管理成员与 Secrets              |

组织的企业版可创建**自定义角色**。原则：**给每个人足够完成工作的最小角色**，大多数贡献者 Write 即可，Admin 只给少数负责人。

## 团队

    Organization
     ├─ Team: backend        ──> repo-api: Write, repo-infra: Read
     ├─ Team: frontend       ──> repo-web: Write
     └─ Team: platform       ──> 全部仓库: Maintain
          └─ 子团队（继承父团队权限）

  - 团队可嵌套，子团队继承父团队的仓库访问权。
  - 把权限授予**团队**而不是个人：人员入离职只调整成员关系。
  - 团队可以 `@org/team` 的方式在评论中提及，也能用于
    [CODEOWNERS](0813_Tools_Git_Codeowners.md)。

## 组织级的默认设置

`Organization settings → Member privileges`：

  - **Base permissions**：所有成员对组织仓库的默认权限（通常设为 No permission 或 Read）。
  - 谁能创建仓库、fork 私有仓库、邀请外部协作者。
  - 强制要求所有成员启用两步验证（2FA）。
  - 配置 SAML SSO（企业版），令牌与 SSH 密钥需授权给组织。

## 外部协作者

非组织成员但需要访问个别仓库的人（承包商、合作方）：作为 **Outside collaborator**
邀请到具体仓库，只拥有该仓库权限，看不到其他内容。

## 仓库级别的保护

权限控制了“谁能做”，规则控制了“怎么做”：

  - 分支保护 / Rulesets：禁止直接推送 main，要求评审与状态检查，见
    [分支保护](0813_Tools_Git_Codeowners.md)。
  - 环境（Environments）保护：生产部署需要审批人，见 [Secrets
    与环境](0871_Tools_Github_actions_Secrets.md)。
  - Actions 权限：限制工作流可使用的第三方 Action、`GITHUB_TOKEN` 默认权限设为只读。
  - Secret scanning、Dependabot 等安全设置，见 [Dependabot
    与密钥扫描](0858_Tools_Github_Dependabot.md)。

## 访问凭据

| 凭据                                                  | 权限范围                                                                 |
| --------------------------------------------------- | -------------------------------------------------------------------- |
| [SSH Key](0123_Tools_Github_SSHKey.md)              | 账号能访问的全部仓库；部署密钥（Deploy key）只限单个仓库                                    |
| [Personal Access Token](0307_Tools_Github_Token.md) | 经典令牌：按 scope；细粒度令牌：可限定仓库与权限                                          |
| GitHub App                                          | 安装时授权的仓库与权限，适合机器人，见 [GitHub Apps 与 OAuth](0857_Tools_Github_Apps.md) |

## 审计与离职处理

  - 定期审查成员、外部协作者、部署密钥与已授权的 OAuth 应用。
  - 查看 Audit log（企业版更完整）。
  - 成员离职：从组织移除，并检查其创建的令牌、部署密钥与自动化账号。

## Reference

  - [GitHub Docs - Repository roles for an
    organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
  - [GitHub Docs - About
    teams](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)
