---
layout: default
title: "角色字段"
parent: "角色"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# 角色字段
{: .no_toc }

角色可以包含的所有内容
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向手动编写角色，或想了解角色可以限制什么的管理员。

---

## 字段

`controller_roles:` 的每一项都有以下字段；除 `default` 角色外，角色至少引用一个组或一个用户。

| 字段 | 包含 |
|---|---|
| `name` | 角色的名称，在所有角色中唯一；表单在其 `roles` 中列出它 |
| `description` | 角色的用途，显示在角色列表中 |
| `groups` | 其成员获得该角色的组，每个都带前缀：`local/operators`、`ldap/Domain Admins` |
| `users` | 获得该角色的用户，每个都带前缀：`local/jane`、`ldap/jdoe`、`entraid/jane@example.com` |
| `options` | 角色的用户可以做什么，参见 [角色选项](../role-options.html) |
| `credentials` | 角色的用户可以使用的凭据，以匹配完整名称的正则表达式给出（从 7.0.0 起） |
| `secretStores` | 角色的用户可以内联读取的密钥库，按名称（从 7.0.0 起） |
| `runners` | 角色的作业可以运行在哪些运行器上，按名称（从 7.0.0 起） |

`default` 角色只接受 `name`、`description` 和 `options`，且不能带 `admin` 选项：其中的组、用户或限制会被拒绝。

---

## 对凭据、密钥库和运行器的限制

如果用户的所有角色都没有列出 `credentials`，该用户可以使用所有凭据。一旦其某个角色列出了凭据，用户就可以使用列出凭据的任一角色所允许的凭据，而 `admin` 角色从不受限；`__self__` 是 AnsibleForms 自己的数据库。需要角色不允许的凭据的启动会在作业创建之前被拒绝。当角色列出了 `credentials` 但没有列出 `secretStores` 时，内联读取的密钥也必须以其完整引用匹配 `credentials`，例如 `vault:secret/myapp/.*`。`secretStores` 和 `runners` 以同样的方式在角色之间合并：`runners` 限制表单的 `runner`，表单未指定时限制默认运行器。
