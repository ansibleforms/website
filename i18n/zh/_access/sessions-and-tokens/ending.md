---
layout: default
title: "提前结束"
parent: "会话和令牌"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# 提前结束
{: .no_toc }

让用户退出登录、撤销令牌，或一次结束所有会话
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：令牌通常在过期时结束。以下事件会在所有应用节点上立即结束它。

---

## 什么会提前结束它们

每个事件会结束一次登录、一个 API 令牌，或该用户的全部会话和令牌：

| 事件 | 失效的内容 |
|-------|-----------|
| **退出登录** | 仅该次登录：其访问令牌和刷新令牌。用户的其他浏览器和 API 令牌继续有效 |
| 用户或管理员修改密码 | 该用户在所有设备上的所有会话和 API 令牌 |
| 关闭用户的 **允许登录** 开关，或删除本地用户 | 该用户的所有会话和 API 令牌 |
| 在 [外部用户](../users-and-groups/external.html)（LDAP 或 SSO）的页面上点击 **结束会话** | 该用户的所有会话和 API 令牌；除非被阻止，否则他们可以再次登录 |
| 对某个 API 令牌使用 **撤销** | 仅该 API 令牌 |

[JWT 身份验证](../authentication/jwt.html) 提供商的令牌不属于 AnsibleForms：**结束会话** 和撤销都不能结束它。关闭该用户的 **允许登录** 会在 30 秒内拒绝它；否则它会持续有效，直到提供商自己设定的过期时间。

---

## 使用哪一种

选择能解决问题的最小操作：

| 情况 | 要做的事 |
|---|---|
| 用户在某处留下了未关闭的浏览器 | LDAP 或 SSO 用户：**结束会话**。本地用户：在其页面上设置新密码 |
| 用户离开公司 | 关闭 **允许登录**：参见 [阻止登录](../users-and-groups/blocking-a-sign-in.html) |
| API 令牌泄露 | 在该用户的 **API 令牌** 选项卡上 **撤销** 它，并创建新的令牌 |
| 您不知道泄露了什么 | [一次结束所有会话](#ending-every-session-at-once) |

对于 admin 角色所引用的账户，只有管理员才能这样做：参见 [授予管理员权限的账户](../users-and-groups/admin-accounts.html)。

---

## 通过脚本

脚本可以用自己的 API 令牌退出登录，从而结束该令牌，例如在流水线结束时：

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

管理员的脚本使用以下调用列出和撤销用户的令牌，或结束其会话：

| 调用 | 作用 |
|---|---|
| `GET /api/v2/user/<id>/tokens` | 列出本地用户的 API 令牌，每个令牌都带有其 `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | 撤销其中一个 |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | 外部用户的相同列表，来源为 `ldap`、`azuread` 或 `oidc` |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | 撤销其中一个 |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | 结束外部用户的所有会话和 API 令牌 |

---

## 一次结束所有会话

更改 [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) 会在下次启动时结束该实例的所有会话和所有 API 令牌。每个人都要重新登录，每个脚本都需要新的 API 令牌。参见 [签名密钥](signing-key.html)。
