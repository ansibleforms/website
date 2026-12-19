---
layout: default
title: 审批请求
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# 审批请求
{: .no_toc }

通过邮件或频道请求审批，并从消息中决定
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 询问谁

当作业到达[审批点](../forms/approval.html)时，它会等待，审批请求随之发出：

- `notifications`：接收审批邮件的电子邮件地址；
- `channels`：接收审批消息的[通知频道](../notification-channels.html)，Slack、Microsoft Teams、Telegram 或 Webhook。列表中的邮件频道通过该服务器而不是默认服务器发送审批邮件。

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

使用[阶段](../forms/approval.html#approvers-and-stages)时，每个阶段开始时发送自己的请求，标题带有阶段（“标题: DBAs (stage 2 of 2)”）。阶段可以指定自己的 `notifications` 和 `channels`；没有时使用审批的。

---

## 批准和拒绝链接

自 7.12.0 起，请求有三个按钮：**批准**、**拒绝** 和 **打开作业**，出现在 Teams 卡片、Slack 消息和邮件中，在 Telegram 中是文本里的链接。Webhook 以 `{{approveLink}}` 和 `{{rejectLink}}` 获得前两个。

**批准** 和 **拒绝** 会打开作业的审核对话框并预先选好该选项，需要时先登录（单点登录也可以）：

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

链接本身不决定任何事：审批人仍需在对话框中点击该选项，并像其他投票一样被检查，因此邮件扫描器打开它不会改变任何东西。已结束阶段的链接会说明审批已决定，无权决定的人也会被告知。没有 **公共根 URL**（**系统 > 常规** 的 **服务器** 选项卡，见[反向代理](../production/reverse-proxy.html)）时，消息不带链接。

---

## 阶段决定后

自 7.12.0 起，频道会得知结果：

| 频道 | 收到什么 |
|---|---|
| Microsoft Teams、Slack | 阶段结束时一条简短的后续消息：“Job 42: approved by maria at 10:42”，或拒绝、超时、中止、删除 |
| Telegram | 每次投票时编辑其消息，写明谁在何时投票，阶段结束后去掉批准和拒绝链接 |
| 邮件、Webhook | 没有更多 |

时间采用应用的时区（**设置 > 外观 > 默认值**）。无论多少人投票，每个阶段只发一次后续消息。代理人的投票会写明代谁投票：“approved by john, for ldap/maria”（见[委托](../forms/approval.html#delegation)）。
