---
layout: default
title: 发送什么
nav_order: 1
permalink: /notifications/
translated_from: 967ee22691da03037f4922cfd4e1802f8f1ed961
---

# 发送什么
{: .no_toc }

AnsibleForms 发送的每条消息：何时发送，发给谁
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 关于作业的消息

表单可以告诉人们其作业的进展。它的通知通过邮件、Slack、Microsoft Teams、Telegram 或 Webhook 发送消息：在作业以某个状态结束时，或在作业发生某事时，例如启动或审批。夜间补丁运行失败时，可以给运维团队发邮件并在他们的 Teams 频道中发帖，而运行成功时则保持安静。见[作业通知](jobs.html)。

---

## 审批请求

需要审批的作业会请求审批。表单的 `approval` 指定要询问的邮件地址和通道，审批有多个阶段时按阶段分别指定，每个阶段在开始时发出请求。从 7.12.0 起，消息带有 **批准** 和 **拒绝**，它们会在 AnsibleForms 中打开作业的审核并选好该选项，因此审批人从邮件或聊天中点击两次即可决定。阶段决定后，Slack 和 Teams 会收到一条简短的后续消息，说明谁在何时做出了决定，Telegram 的消息则会被编辑以说明这一点。见[审批请求](approvals.html)。

---

## 应用内

有些提醒从不离开 AnsibleForms。页头的铃铛统计等待您处理的事项，例如等待您审批的作业、已暂停的作业或失败的仓库拉取；它跟随您的角色，无需任何设置。当您启动的作业结束或有作业等待您审批时，桌面通知会在浏览器中弹出；您可以在 **个人资料 > 偏好设置** 中开启它们。见[应用内](in-the-app.html)。

---

## 发往哪里

邮件和聊天消息通过管理员在 **连接 > 通知** 下添加的[通知通道](../notification-channels.html)发送：邮件服务器、Microsoft 365、Slack、Microsoft Teams、Telegram 和 Webhook。表单按名称引用通道，因此通道的 Webhook 或密码只需在一处修改。通道也可以保存在仓库或配置种子中，见[作为代码](as-code.html)。

无法发送的消息会写入日志。它从不导致作业或审批失败。
