---
layout: default
title: Microsoft Teams
parent: 通知通道
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

通过 Workflows Webhook 发到 Teams 频道的卡片
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Microsoft Teams 通道在某个团队的一个频道中发布卡片，例如运维团队的 General 频道：夜间补丁运行失败，或带按钮的审批请求。AnsibleForms 通过 Workflows Webhook 发布，这是 Teams 为该频道提供的一个机密地址，因此 Teams 从不需要访问 AnsibleForms。

---

## 在 Teams 中创建 Webhook

Webhook 是频道的一个工作流：

1. 在 Teams 中，在频道上打开 **...** 并选择 **Workflows**。
2. 选择 **Post to a channel when a webhook request is received**，为它命名，并确认团队和频道。
3. 复制工作流创建后显示的 URL。

每个 Teams 频道都需要自己的工作流：对于两个频道，请添加两个工作流，并在 AnsibleForms 中添加两个通道。

---

## 添加

在 **连接 > 通知** 下，点击 **添加通知通道**，为它取一个名称，例如 `ops-teams`，并选择类型 **Microsoft Teams**。**Webhook** 步骤只要求一项，即 **Webhook**：粘贴您复制的 URL。

任何拥有该地址的人都能在您的频道中发帖，因此 AnsibleForms 将其视为机密：它加密存储，保存后不再显示。要更改它，请粘贴一个新的。

---

## 发布的内容

每条消息是一张 Adaptive Card，标题加粗，带有正文，下方有按钮：

- [作业通知](../notifications/jobs.html)有一个指向作业的按钮。
- 从 7.12.0 起，[审批请求](../notifications/approvals.html)带有 **批准**、**拒绝** 和 **打开作业**。批准和拒绝会在 AnsibleForms 中打开作业的审核并选好该选项；审批人仍需在那里确认，必要时先登录。Teams 无法在卡片内部直接投票，除非有一个由 Microsoft 通过公网地址调用的机器人，而 AnsibleForms 不需要它。
- 审批阶段决定后，会收到一张简短的后续卡片，例如 "Job 42: approved by maria at 10:42"，带有指向作业的按钮（从 7.12.0 起）。已发布的卡片无法更改，因此频道通过后续卡片得知结果。

没有 **公共根 URL**（**系统 > 常规** 的 **服务器** 选项卡）时，卡片不带按钮，因为没有可链接的地址。

---

## 作为代码

在仓库或配置种子中，Webhook 来自环境变量，因此它从不出现在 git 中：

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

见[作为代码](../notifications/as-code.html)。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会在 Teams 频道中发布一张测试卡片。测试使用已保存的通道，因此请先保存您的更改；它对已关闭的通道也有效。失败时，对话框会说明原因。
