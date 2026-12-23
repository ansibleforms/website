---
layout: default
title: "谁获得角色"
parent: "角色"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# 谁获得角色
{: .no_toc }

在角色中指定本地或外部的用户和组
{: .fs-6 .fw-300 }

---

面向管理员：角色如何按来源和名称找到其成员。

角色按来源和名称引用其成员，用户获得引用其本人或其某个组的每个角色。

| 前缀 | 引用 | 映射 |
|---|---|---|
| `local/` | 本地用户或组 | [本地账户](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | LDAP 用户按用户名，组按 CN，均区分大小写 | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Microsoft Entra ID 用户按 UPN，组按对象 ID（推荐）或显示名称 | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | OIDC 用户按 `preferred_username`，组按提供商的 groups 声明给出的形式 | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/` 是 7.3 之前的 Entra ID 前缀，仍与 `entraid/` 作用相同，已弃用，将在 8.0 中移除；应用写入的是 `entraid/`。[JWT](../../authentication/jwt.html) 持有者令牌按 OIDC 登录进行匹配。登录如何找到用户的组见 [从用户到角色](../../authentication/#from-user-to-roles)，个人资料的 [账户](../../profile/account.html) 和 [权限](../../profile/permissions.html) 视图会向每个用户显示其获得的内容。
