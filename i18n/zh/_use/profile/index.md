---
layout: default
title: "个人资料"
nav_order: 7
has_children: true
has_toc: false
description: "您的账户、偏好设置、通知、密码、权限、审批和 API 令牌"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# 个人资料
{: .no_toc }

您的账户、偏好设置、通知、密码、权限、审批和 API 令牌
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向所有用户：您自己的账户、偏好设置、通知、密码、权限、审批和 API 令牌。

从右上角的头像打开您的个人资料：**个人资料**。

---

## 打开视图

左侧菜单按字母顺序列出个人资料的各个视图。每个视图都有自己的地址，因此您可以直接链接到它：

| 视图 | 地址 |
|---|---|
| 账户 | `/profile/account` |
| API 令牌 | `/profile/token` |
| 审批 | `/profile/approvals` |
| 通知 | `/profile/notifications` |
| 密码 | `/profile/password` |
| 权限 | `/profile/permissions` |
| 偏好设置 | `/profile/preferences` |

只写 `/profile` 会打开菜单中的第一个视图。您的角色不允许的视图会被隐藏；其地址会改为打开第一个视图。只有当您的某个角色拥有 `allowApiTokens` 角色选项时，才会显示 **API 令牌**；只有当某个角色拥有 `showJobs` 时，才会显示 **通知**。

**审批** 和 **通知** 是 7.12.0 中新增的。**审批** 可在您不在时将您的审批交给他人：参见[委托您的审批](approvals/delegating.html)。

---

## 本节内容

每个主题都在单独的页面中介绍：

| 页面 | 涵盖内容 |
|---|---|
| [账户和密码](account.html) | 您以哪个用户身份登录，以及如何修改本地账户的密码 |
| [偏好设置](preferences.html) | 语言、主题、日期和菜单宽度 |
| [通知](notifications.html) | 关于您的作业的桌面通知，以及哪些作业会触发通知 |
| [权限](permissions.html) | 您的角色允许您做什么 |
| [审批](approvals.html) | 审批作业，并在您不在时将审批交给他人 |
| [API 令牌](api-token.html) | 为脚本和 AI 代理创建令牌 |
