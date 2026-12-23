---
layout: default
title: "角色"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# 角色
{: .no_toc }

用户能看到哪些表单，以及他们可以在应用中做什么
{: .fs-6 .fw-300 }

---

面向管理员：角色决定谁可以登录、每个用户能看到和运行哪些表单，以及还能在应用中做什么。

---

## 角色的工作方式

角色指定用户和组，被指定的每个人都会获得该角色授予的权限。表单在其 `roles` 中列出可以运行它的角色。

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # 谁获得该角色
    options:
      allowJobRelaunch: true     # 它允许他们做什么
```

| 问题 | 答案在哪里 |
|---|---|
| 用户能看到哪些表单？ | 列出了其任一角色的表单，参见 [表单](../forms/) |
| 他们在应用中还可以做什么？ | 角色的 `options`：[角色选项](role-options.html) |
| 如果用户有多个角色呢？ | 他们能看到所有这些角色的表单；其中一个角色关闭的选项保持关闭：[多个角色如何组合](role-options.html#how-several-roles-combine) |
| 如果没有角色指定某个用户呢？ | 与每位已登录用户一样，他们仍然拥有 [`default` 角色](roles/admin-and-default.html#the-default-role) |

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [谁获得角色](roles/members.html) | 在角色中指定本地或外部的用户和组 |
| [admin 和 default 角色](roles/admin-and-default.html) | 始终存在的两个角色 |
| [角色字段](roles/fields.html) | 角色可以包含的所有内容 |
| [角色选项](role-options.html) | 角色允许其成员做什么，以及多个角色如何组合 |
| [在应用中编辑角色](roles/editing.html) | 角色页面、其向导，以及谁可以修改角色 |
| [角色的存放位置](roles/files.html) | 在 git 仓库中，或在本地文件夹中 |
