---
layout: default
title: Slack
parent: 通知通道
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

通过传入 Webhook 发到 Slack 频道的消息
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 创建 Webhook

Slack 通过 Slack 应用的传入 Webhook 发布：

1. 在 [api.slack.com/apps](https://api.slack.com/apps)，在你的工作区中 **Create New App**（from scratch）。
2. 在 **Incoming Webhooks** 下打开 **Activate Incoming Webhooks**。
3. **Add New Webhook to Workspace**，选择频道并允许。
4. 复制 Webhook URL，`https://hooks.slack.com/services/...`。

---

## 通道

在 **连接 > 通知** 下，用 **添加通知通道** 选择类型 **Slack**。它的 **Webhook** 步骤有一个字段：

| 字段 | 含义 |
|---|---|
| Webhook | 传入 Webhook 的 URL。 |

该地址是让任何人都能向频道发布的机密：它加密存储，保存后不再显示。

在仓库或 config seed 中，通道为 `type: slack`，带 `webhook_url: ${SLACK_WEBHOOK}`；见[作为代码](../notifications/as-code.html)。

---

## 发布的内容

一条消息，标题加粗，带正文和按钮：

| 内容 | 按钮 |
|---|---|
| [作业通知](../notifications/jobs.html) | 一个指向作业的按钮 |
| [审批请求](../notifications/approvals.html) | **批准**、**拒绝** 和 **打开作业**（自 7.12.0 起） |
| 已决定的阶段 | 一条简短的后续消息“Job 42: approved by maria at 10:42”，带指向作业的按钮（自 7.12.0 起） |

**批准** 和 **拒绝** 会在 AnsibleForms 中打开作业的审核对话框并选好该选项；投票仍需在那里点击。没有 **公共根 URL** 时，消息不带按钮。

通过传入 Webhook 发布的消息同样无法更改：审批的结果以后续消息送达。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会向频道发布一条测试消息：见[测试通道](testing.html)。
