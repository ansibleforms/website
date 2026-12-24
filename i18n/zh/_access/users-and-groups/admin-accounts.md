---
layout: default
title: "授予管理员权限的账户"
parent: "用户和组"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# 授予管理员权限的账户
{: .no_toc }

只有管理员才能修改的用户和组
{: .fs-6 .fw-300 }

---

面向将 `showSettings` 或（从 7.13.0 起）`showAccessSettings` 授予没有 admin 角色的用户的管理员。

[admin 角色](../repositories/roles/admin-and-default.html#the-admin-role) 引用本地组和用户，因此只有管理员才能修改它所引用的账户和组。从 7.6.0 起，其他所有带有 [`admin` 选项](../repositories/role-options.html) 的角色也是如此：下文中的 admin 角色代表所有这些角色。拥有 `showSettings` 但没有 admin 角色的用户，不能修改、阻止、重新分组、设置密码、撤销 API 令牌或删除 admin 角色所引用的本地账户（无论是直接引用还是通过其所属的某个组引用）。他们也不能创建、重命名或删除 admin 角色所引用的组，或将用户加入这样的组。映射到 admin 角色的 LDAP 或 SSO 用户也是如此：阻止该用户、结束其会话、忘记该用户以及撤销其 API 令牌都只能由管理员进行。服务器会对这类请求返回 `403`。

拥有 `showAccessSettings` 但没有 `showSettings` 的用户受到更多限制：他们只能修改权限不超过自己的账户和组，无论这些账户和组是否属于管理员。
