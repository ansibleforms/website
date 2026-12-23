---
layout: default
title: "审批"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# 审批
{: .no_toc }

批准或拒绝等待您处理的作业，并在您不在时将审批交给他人
{: .fs-6 .fw-300 }

---

面向所有审批作业的人：哪些内容在等待您，以及您不在时由谁答复。

---

## 审批如何运作

表单可以在运行之前或在两个步骤之间请求审批。此时其作业会等待，直到表单指定的人员作出答复，然后根据其答复继续或结束。

您可以在应用中答复，也可以从消息开始：从 7.12.0 起，Slack、Microsoft Teams、Telegram 或邮件中的请求带有**批准**和**拒绝**。使用 [Slack 应用](../notification-channels/slack.html#voting-from-slack)时，您直接在 Slack 中投票；其他方式会在 AnsibleForms 中打开作业，由您在那里确认（参见[可以在哪里答复](approvals/answering.html#where-you-can-answer)）。

您不在时，委托可以让其他人代您答复。表单如何请求审批，参见面向表单制作者的[审批点](../forms/approval.html)。

---

## 审批能做什么

以下功能都是 7.12.0 版本带来的。审批人、阶段和时间限制由表单设置；其余功能适用于每个审批：

| 内容 | 对您意味着什么 | 了解更多 |
|---|---|---|
| **多个审批人（法定人数）** | 作业会等待，直到有足够多的不同人员批准，例如 3 人中的 2 人 | [多个审批人](../forms/approval.html#several-approvers) |
| **阶段** | 各组依次审批，每个阶段都有自己的审批人和法定人数 | [审批人和阶段](../forms/approval.html#approvers-and-stages) |
| **组和用户** | 除了按角色，还可以按组或按用户指定审批人 | [审批人和阶段](../forms/approval.html#approvers-and-stages) |
| **时间限制** | 如果无人及时作出决定，作业会自动被拒绝或批准 | [时间限制](../forms/approval.html#a-time-limit) |
| **委托** | 您不在时，由某个用户、组或角色代您答复 | [委托您的审批](approvals/delegating.html) |
| **从消息中答复** | Slack、Teams、Telegram 和邮件带有**批准**和**拒绝** | [可以在哪里答复](approvals/answering.html#where-you-can-answer) |
| **备注和投票** | 您可以说明原因，作业会显示谁投了票、何时投票以及代表谁投票 | [谁投了票](approvals/answering.html#who-voted) |

有两条规则确保由第二个人把关：从 7.3.0 起，您不能批准自己启动的作业；从 7.12.0 起，您不能批准同一作业的两个阶段。表单可以取消其中任何一条。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [答复审批](approvals/answering.html) | 在应用中、在 Slack 中，或从 Teams、Telegram 或邮件中的消息批准或拒绝作业 |
| [委托您的审批](approvals/delegating.html) | 您不在时，让其他人代您批准 |
| [管理委托](approvals/managing.html) | 谁可以委托，以及所有用户的委托 |
