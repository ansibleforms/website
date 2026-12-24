---
layout: default
title: "用户和组"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# 用户和组
{: .no_toc }

本地用户和组、与之并列的 LDAP 和单点登录用户和组，以及阻止登录
{: .fs-6 .fw-300 }

---

面向管理员：在 **设置 > 访问 > 用户** 和 **组** 下管理谁可以登录，需要 `showSettings` 角色选项。从 7.13.0 起，仅有 `showAccessSettings` [选项](repositories/role-options.html) 即可，但只限于权限不超过您自己的账户和组。

内置管理员、登录顺序以及本地账户的角色映射见 [本地账户](authentication/local.html)。

---

## 列表

**用户** 和 **组** 列表显示本地用户和组，以及与之并列的 LDAP 和单点登录用户和组。LDAP、Entra ID 或 OIDC 的用户或组在登录过（或在某次登录中出现过）之后，或者被某个角色引用之后，就会出现在列表中。**来源** 列说明每一项来自哪里：本地、LDAP、Microsoft Entra ID 或 OIDC。从 7.3.0 起，**用户** 列表还有一个 **上次登录** 列，说明每个用户上次登录的时间。

点击某一行会打开对应用户或组的页面。**添加用户** 和 **添加组** 创建本地用户或组。从 7.8.0 起，本地用户和组也可以保存在 git 仓库中，参见 [配置即代码](repositories/config-types.html#users-and-groups)。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [本地用户](users-and-groups/local-user.html) | 添加用户、用户的页面及其组 |
| [本地组](users-and-groups/local-group.html) | 添加组、组的用户及其角色 |
| [外部用户和组](users-and-groups/external.html) | LDAP、Entra ID 和 OIDC 的用户和组 |
| [阻止登录](users-and-groups/blocking-a-sign-in.html) | 在不删除任何内容的情况下将用户拒之门外 |
| [授予管理员权限的账户](users-and-groups/admin-accounts.html) | 只有管理员才能修改的用户和组 |
