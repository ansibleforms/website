---
layout: default
title: "admin 和 default 角色"
parent: "角色"
nav_order: 2
translated_from: 4883dd859e8747ec73cb9744254e9de5de555c0a
---

# admin 和 default 角色
{: .no_toc }

始终存在的两个角色
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：谁拥有全部权限，以及每个人都会获得什么。

每组角色都有一个 `admin` 和一个 `default` 角色，角色页面将两者都显示为 **必填**：缺少其中任何一个的保存都会被拒绝。

---

## admin 角色

`admin` 的成员是管理员：所有表单、设计器、设置和用户。其他名称的角色通过 [`admin` 选项](../role-options.html) 也能让其成员成为管理员，因此团队可以保留自己的命名（`platformAdmins`、`infra_admins`）。当角色完全无法读取时，`local/admins` 的成员仍会获得 `admin` 角色，以便登录并修复它们。

---

## default 角色

每个已登录的用户都拥有 `default` 角色，因此 `roles: [default]` 的表单对所有能够登录的人开放。不存在匿名访问：不登录就无法获得该角色。它不引用任何组和用户，因为它已经适用于所有人，也不能设置 `admin` 选项，或限制凭据、密钥库或运行器。它的 `options` 是所有人的默认值，详见 [角色选项](../role-options.html)。

---

## 它的旧名称 public

在 7.0.0 之前，`default` 叫作 `public`，旧名称仍然有效：

- **在表单中**，`roles: [public]` 仍然匹配所有用户，因此仓库中的表单无需修改。
- **在基础配置中**，名为 `public` 的角色会在加载时被重命名为 `default`，之前会先备份。
- **在角色文件中**，本地文件夹里的 public 角色会直接在文件中重命名。仓库里的则作为 `default` 提供，并在日志中记录一条警告，直到您在 git 中将其重命名。
- **在 ytt 模板中**，只在它生成的内容中重命名该角色，并给出警告；8.0 将拒绝其中的 `public`。

同时包含 `default` 和 `public` 角色的一组角色会被拒绝，因为它们是同一个角色。
