---
layout: default
title: 通知
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# 通知
{: .no_toc }

AnsibleForms 告诉谁什么、何时，以及发往哪里
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 发送什么

AnsibleForms 通过三种方式告知作业情况：表单要求的邮件或频道消息、审批请求，以及应用本身显示的内容。

| 内容 | 何时 | 发给谁 | 设置位置 |
|---|---|---|---|
| [作业通知](notifications/jobs.html) | 作业结束，或发生某事（启动、批准、删除...） | 表单的 `recipients` 和 `channels` | 表单的 `notifications` |
| [审批请求](notifications/approvals.html) | 作业在每个阶段等待审批；阶段决定后有一条简短的后续消息 | 审批的 `notifications` 和 `channels` | 表单的 `approval` |
| [铃铛](notifications/in-the-app.html#the-bell) | 有事等你处理：暂停的作业、审批、Runner、失败的拉取 | 你，在页头 | 无：跟随你的角色 |
| [桌面通知](notifications/in-the-app.html#desktop-notifications) | 你启动的作业结束，作业等待你的审批 | 你，在此浏览器中 | **个人资料 > 偏好设置** |

---

## 发往哪里

邮件和频道消息通过管理员在 **连接 > 通知** 下添加的[通知频道](notification-channels.html)发送：邮件服务器、Microsoft 365、Slack、Microsoft Teams、Telegram 和 Webhook。表单按名称引用它们。它们也可以保存在仓库或 config seed 中：见[作为代码](notifications/as-code.html)。

无法发送的通知会写入日志；它从不导致作业或审批失败。

---

## 本部分内容

| 页面 | 涵盖内容 |
|---|---|
| [通知频道](notification-channels.html) | 邮件服务器和聊天频道，每种类型一页 |
| [作业通知](notifications/jobs.html) | 表单的 `notifications`：谁、何时得知其作业 |
| [审批请求](notifications/approvals.html) | 请求审批，从消息中批准和拒绝，后续消息 |
| [应用内](notifications/in-the-app.html) | 铃铛和桌面通知 |
| [作为代码](notifications/as-code.html) | 仓库或 config seed 中的频道 |
