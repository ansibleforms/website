---
layout: default
title: "通道"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# 通知通道
{: .no_toc }

邮件和聊天消息的去处：邮件、Slack、Teams、Telegram、Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 什么是通道

通知通道是 AnsibleForms 可以发送消息的一个去处：一台邮件服务器、一个 Slack 频道、一个 Microsoft Teams 频道、一个 Telegram 聊天，或任何接收 JSON 的网址。管理员添加一次通道，表单随后在其 `notifications` 和 `approval` 中用 `channels:` 引用它们。夜间补丁表单可以引用 `ops-teams`，当 Teams Webhook 变化时，您只需在这一个通道上修改，而不必修改每个表单。

无法发送的消息会写入日志。它从不导致相关的作业或审批失败。

---

## 类型

每个通道有一种类型，在创建时选择。每种类型在这里都有自己的页面：

- [邮件](notification-channels/mail.html)：通过 SMTP 服务器发送的邮件，是审批请求最常用的选择。
- [Microsoft 365](notification-channels/microsoft-365.html)：从 7.6.0 起，通过 Microsoft 365 用应用注册代替密码发送的邮件。
- [Slack](notification-channels/slack.html)：通过传入 Webhook 或（从 7.12.0 起）Slack 应用发到 Slack 频道的消息。
- [Microsoft Teams](notification-channels/teams.html)：通过 Workflows Webhook 发到 Teams 频道的卡片。
- [Telegram](notification-channels/telegram.html)：机器人在 Telegram 聊天中发送的消息。
- [Webhook](notification-channels/webhook.html)：根据模板构建、发往任意 HTTP 端点（例如工单工具）的 JSON 请求。

从 7.12.0 起，发到 Slack、Teams、Telegram 或通过邮件发送的审批请求，除作业链接外还带有 **批准** 和 **拒绝**。见[审批请求](notifications/approvals.html)。

---

## 添加通道

通道位于 **连接 > 通知** 下。列表显示每个通道是否已启用，以及其名称、类型和描述；默认邮件服务器的类型后有一个 **默认** 标记。

**添加通知通道** 会打开一个分步对话框。首先是 **通道**：其名称，即表单在 `channels:` 中写的名称，以及可选的描述。然后是 **类型**，之后不可更改。后续步骤取决于类型，并在该类型的页面上说明：邮件通道需要凭据和发件人，Slack 通道需要投递方式，然后是 Webhook 或 Slack 应用，Teams 通道需要 Webhook，Telegram 通道需要机器人，Webhook 需要端点和内容。

创建后，点击某一行会打开通道自己的页面，在 **详情** 之后以选项卡形式显示其他步骤，右上角有 **发送测试**、**删除** 和 **保存**。在 **详情** 上，**已启用** 开关用于开启或关闭通道；已关闭的通道会被跳过，日志会记录这一点。邮件通道在那里还有 **默认** 开关；只有将另一个通道设为默认，才能将其关闭。两者都由 **保存** 写入。行菜单提供相同的操作：**编辑**、**启用** 或 **禁用**、**设为默认**（邮件）、**发送测试** 和 **删除**。

---

## 谁可以修改通道

管理员，以及拥有 `showConnectionsSettings` 角色选项的用户。这样的用户无法选择只有管理员才能引用的凭据（见[谁可以修改凭据](credentials.html#who-may-change-a-credential)）。当他们修改通道的发送目标时，例如 Webhook 的地址或 Telegram Bot API 地址，通道会去掉它引用的凭据，除非他们在同一次修改中选择一个，因此令牌永远不会在无人选择的情况下被发往新的地方。对于通过 Microsoft 365 发送的邮件通道，只有管理员可以修改 **发件人** 和 **发送方式**。

在[配置种子](seed/)中声明的通道在此页面上为只读，但仍然可以测试。通道也可以保存在仓库中，见[作为代码](notifications/as-code.html)。
