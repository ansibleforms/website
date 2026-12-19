---
layout: default
title: Microsoft Teams
parent: 通知通道
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

通过 Workflows Webhook 发到 Teams 频道的卡片
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 创建 Webhook

Teams 通过频道的 Workflows Webhook 发布：

1. 在 Teams 的频道上打开 **...** > **Workflows**。
2. 选择 **Post to a channel when a webhook request is received**，命名并确认团队和频道。
3. 复制工作流创建后显示的 URL。

---

## 通道

在 **连接 > 通知** 下，用 **添加通知通道** 选择类型 **Microsoft Teams**。它的 **Webhook** 步骤有一个字段：

| 字段 | 含义 |
|---|---|
| Webhook | Workflows Webhook 的 URL。 |

该地址是让任何人都能向频道发布的机密：它加密存储，保存后不再显示。

在仓库或 config seed 中，通道为 `type: teams`，带 `webhook_url: ${TEAMS_WEBHOOK}`；见[作为代码](../notifications/as-code.html)。

---

## 发布的内容

一张 Adaptive Card，标题加粗，带正文和按钮：

| 内容 | 按钮 |
|---|---|
| [作业通知](../notifications/jobs.html) | 一个指向作业的按钮 |
| [审批请求](../notifications/approvals.html) | **批准**、**拒绝** 和 **打开作业**（自 7.12.0 起） |
| 已决定的阶段 | 一条简短的后续消息“Job 42: approved by maria at 10:42”，带指向作业的按钮（自 7.12.0 起） |

**批准** 和 **拒绝** 会在 AnsibleForms 中打开作业的审核对话框并选好该选项；投票仍需在那里点击。没有 **公共根 URL** 时，消息不带按钮。

已发布的卡片无法再更改：审批的结果以后续消息送达。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会向频道发布一条测试消息：见[测试通道](testing.html)。
