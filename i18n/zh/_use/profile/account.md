---
layout: default
title: "账户和密码"
parent: "个人资料"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# 账户和密码
{: .no_toc }

您以哪个用户身份登录，以及如何修改本地账户的密码
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向所有用户：您的[个人资料](./)中的**账户**和**密码**视图。

---

## 账户

账户视图显示您以哪个用户身份登录，以及决定您访问权限的因素。从 7.12.0 起它分为三个选项卡，每个都是与 **设置 > 访问** 下对应列表相同的表格，只显示您自己：

- **用户**：用户列表中您所在的行，包含您的用户名、来源（本地账户、LDAP、Microsoft Entra ID 或 OpenID Connect）、电子邮件和上次登录时间。点击它会打开您自己的页面，您可以在那里修改描述，本地账户还可以修改 AnsibleForms 向您发送邮件的电子邮件地址。LDAP、Entra ID 或 OpenID Connect 账户的电子邮件在每次登录时来自其目录。
- **组**：随您的登录而来的组，例如 `local/admins` 或 `ldap/Domain Admins`。
- **角色**：与这些组和您的用户匹配的[角色](../repositories/roles.html)。它们决定您能看到哪些表单以及拥有哪些选项。

每个选项卡都有自己的地址（`/profile/account/groups`、`/profile/account/roles`），并像任何列表一样有自己的搜索、列和导出。7.12.0 之前，该视图是一张由多行组成的卡片。

---

## 密码

输入您的当前密码，再输入两次新密码，然后点击**修改密码**。这会结束您的所有会话，因此您需要用新密码重新登录。

LDAP、Entra ID 和 OpenID Connect 账户则需要在相应的提供商处修改密码。
