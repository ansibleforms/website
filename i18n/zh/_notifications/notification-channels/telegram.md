---
layout: default
title: "Telegram"
parent: "通道"
nav_order: 5
translated_from: e89c713cb55a6ed8a869dd7283de08d53f42a9a5
---

# Telegram
{: .no_toc }

机器人在 Telegram 聊天、群组或频道中发送的消息
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Telegram 通道让您的机器人在 Telegram 聊天、群组或频道中发帖，例如值班群组：夜间补丁运行失败，或带有链接的审批请求。AnsibleForms 调用 Telegram 的 Bot API；Telegram 从不需要访问 AnsibleForms。

---

## 事先需要什么

一个机器人，以及它发帖所在聊天的 ID：

1. 在 Telegram 中与 **@BotFather** 对话，发送 `/newbot` 并回答它的问题。它会回复机器人的令牌，例如 `123456789:AAE...`。
2. 将机器人添加到它应发帖的群组或频道。在频道中，将它设为可以发布消息的管理员。
3. 找到聊天的 ID：在群组中发送一条消息，然后在浏览器中打开 `https://api.telegram.org/bot<token>/getUpdates`，读取回复中的 `chat.id`。群组或频道的 ID 是负数，例如 `-1001234567890`。

在 AnsibleForms 中，将令牌保存在凭据中：在 [连接 > 凭据](../credentials.html) 下，创建一个密码为机器人令牌的 **api** 凭据。

---

## 添加

在 **连接 > 通知** 下，点击 **添加通知通道**，为它取一个名称，例如 `oncall-telegram`，并选择类型 **Telegram**。接着有两个步骤：

- **凭据**：**机器人令牌**，即您创建的 api 凭据。
- **机器人**：机器人发帖所在的 **聊天 ID**，以及 **Bot API 地址**，除非您运行自己的 Bot API 服务器，否则留空；留空即为 `api.telegram.org`。

---

## 发布的内容

每条消息的标题加粗，带有正文，下方有链接：

- [作业通知](../notifications/jobs.html)有一个指向作业的链接。
- 从 7.12.0 起，[审批请求](../notifications/approvals.html)在正文中以链接形式带有 **批准**、**拒绝** 和 **打开作业**。批准和拒绝会在 AnsibleForms 中打开作业的审核并选好该选项；审批人仍需在那里确认。它们是链接而不是按钮，因为 Telegram 会拒绝指向它认为无效的地址（例如内网名称）的按钮，并丢弃整条消息。
- 与 Slack 和 Teams 不同，Telegram 消息可以编辑：从 7.12.0 起，审批请求本身会在每次投票时更新，例如 "Approved by maria at 10:42. 1 of 2 approvals."，并在阶段决定后去掉批准和拒绝链接。

没有 **公共根 URL**（**系统 > 常规** 的 **服务器** 选项卡）时，消息不带链接。

---

## 作为代码

在仓库或配置种子中，通道引用其凭据：

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

见[作为代码](../notifications/as-code.html)。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会让机器人在聊天中发布一条测试消息。测试使用已保存的通道，因此请先保存您的更改；它对已关闭的通道也有效。失败时，对话框会说明原因。
