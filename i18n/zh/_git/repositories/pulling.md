---
layout: default
title: "拉取更改"
parent: "Git 仓库"
nav_order: 3
translated_from: 469902fad0e3bc2ac8813228079223ea338db544
---

# 拉取更改
{: .no_toc }

定时、手动和 API 拉取，以及本地更改
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 拉取更改

仓库可以按计划拉取、在启动时拉取、从页面拉取，或者通过 API 拉取；没有 Webhook 端点。自 7.9.0 起，已关闭的仓库不会被其中任何一种方式拉取（参见[停用仓库](adding.html#turning-a-repository-off)）。

| 触发方式 | 方法 |
|---|---|
| 计划 | **启用定时拉取**并设置**拉取计划**，例如 `0 * * * *` 表示每小时一次 |
| 启动 | **应用启动时拉取**会克隆仓库，如果已经克隆则拉取它 |
| 设置页面 | 行菜单中的**拉取**，或列表上方的**全部拉取**（从 7.7.0 起，旁边的**全部推送**会推送每个有尚未推送更改的仓库） |
| 设计器 | **加载（仓库）**，即表单、类别和常量的重新加载按钮，它会拉取表单仓库并重新加载设计器；获取设计器锁时也会先拉取所有表单仓库 |
| API | `POST /api/v2/repository/<name>/pull` （ `showSettings` 或 `showConnectionsSettings` ）或 `POST /api/v2/forms-repos/pull/<name>` （见下文） |

从 7.11.0 起，最近一次拉取失败的仓库会计入页眉中的[铃铛](../notifications/in-the-app.html#the-bell)，直到某次拉取成功。

### 从流水线或 Webhook 拉取

AnsibleForms 没有专门的 Webhook 接收端，但 CI 作业或 git 服务器的 Webhook 可以调用拉取端点。

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/repository/forms/pull
```

按照 [API 令牌](../profile/api-token.html)中的说明创建令牌，用户的角色需要拥有 `showSettings` 或 `showConnectionsSettings` 。 `/api/v2/forms-repos/pull/<name>` 则需要 `showDesigner` 和 `allowFormDesign` ，并且设计器已开启（ [`SHOW_DESIGNER`](../customization/features.html#env_SHOW_DESIGNER) ）。 `GET /api/v2/repository/<name>` 会返回 `head` 、 `pull_status` 和 `pull_output` ，因此流水线可以在拉取后检查实例运行的是哪个提交。

### 本地更改

拉取绝不会覆盖尚未推送的工作：每次拉取都会先检查工作树中是否有未提交的更改和未推送的提交。

| 拉取 | 存在尚未推送的更改时 |
|---|---|
| 按计划 | 跳过；有人持有设计器锁时同样跳过 |
| **全部拉取** | 跳过，并在消息中指出该仓库；其他仓库照常拉取 |
| **拉取**，或 API | 拒绝（API 中为 `409`），并显示以下消息 |

```
Repository '<name>' has changes not pushed yet: push them first (Push), or reset the repository to discard them
```

请推送这些更改，或者用行菜单中的**重置**丢弃它们，这会删除工作树并重新克隆。
