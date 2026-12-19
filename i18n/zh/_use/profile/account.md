---
layout: default
title: 账户
parent: 个人资料
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# 账户
{: .no_toc }

您当前以谁的身份登录
{: .fs-6 .fw-300 }

---

账户视图显示您以哪个用户身份登录，以及决定您访问权限的因素。从 7.12.0 起它分为三个选项卡，每个都是与 **设置 > 访问** 下对应列表相同的只读表格，只显示您自己：

- **用户**：用户列表中您的那一行，包括用户名、来源（本地账户、LDAP、Microsoft Entra ID 或 OpenID Connect）、电子邮件和上次登录。
- **组**：随您的登录而来的组，例如 `local/admins` 或 `ldap/Domain Admins`。
- **角色**：与这些组和您的用户匹配的[角色](../repositories/roles.html)。它们决定您能看到哪些表单以及拥有哪些选项。

每个选项卡都有自己的地址（`/profile/account/groups`、`/profile/account/roles`），并像任何列表一样有自己的搜索、列和导出。7.12.0 之前，该视图是一张由多行组成的卡片。
