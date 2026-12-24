---
layout: default
title: "免责声明"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# 免责声明
{: .no_toc }

每位用户在使用应用前需接受一次的条款，并记录谁在何时接受了哪个版本
{: .fs-6 .fw-300 }

---

面向管理员：在 **设置 > 访问 > 免责声明** 中要求每位用户接受使用条款，需要 `showSettings` 或（从 7.13.0 起）`showAccessSettings` 角色选项。

---

## 工作原理

免责声明由标题、正文和复选框组成，以带编号的版本保存：

1. 您用自己的正文 [添加一个版本](disclaimer/versions.html#adding-a-version)。此时还没有人能看到它。
2. 您 [启用它](disclaimer/versions.html#enabling-a-version)。最多只有一个版本处于启用状态：即用户要接受的版本。
3. 每位用户在登录后 [接受一次](disclaimer/what-users-see.html)；在此之前，应用不会为他们执行其他任何操作。
4. 每次 [接受](disclaimer/acceptances.html) 都会被记录：谁、哪个版本、何时以及从何处。

没有启用任何版本时，不会询问任何人。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [用户看到的内容](disclaimer/what-users-see.html) | 对话框、它何时再次出现，以及在此之前 API 的响应 |
| [版本](disclaimer/versions.html) | 添加、启用、修改和删除版本 |
| [接受记录](disclaimer/acceptances.html) | 谁接受了，以及请部分用户再次接受 |
| [在 git 中](disclaimer/in-git.html) | 在仓库或种子中保存各个版本 |

从 7.3.0 起，该页面列出所有版本，每个版本都有自己的页面。在 7.2 及更早版本中，该页面改为三个选项卡（**常规**、**版本** 和 **接受记录**）；升级会保留所有版本。
