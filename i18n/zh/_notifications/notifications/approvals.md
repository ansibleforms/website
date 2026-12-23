---
layout: default
title: "审批请求"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# 审批请求
{: .no_toc }

通过邮件或聊天请求审批，并从消息中决定
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 工作原理

当作业到达[审批点](../forms/approval.html)时，它会停下来等待决定。AnsibleForms 随后通过邮件、聊天或两者，向可以做出决定的人发送审批请求。他们阅读作业要做的事，并直接从消息中回复。

以一次生产数据库变更为例：

1. Ann 启动表单；作业在其审批处停下。
2. DBA 团队收到一封邮件，并在其 Teams 频道中收到一条消息。
3. Maria 在手机上点击 **批准** 并确认，作业开始运行。
4. Teams 频道收到一条简短的说明："Job 42: approved by maria at 10:42"。

---

## 询问谁

审批用两个列表指定其请求的去向：

- `notifications`：接收审批邮件的邮件地址。
- `channels`：以消息形式接收它的[通知通道](../notification-channels.html)。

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

几点细节：

- `channels` 中的邮件通道通过该服务器发送审批邮件。
- 谁可以决定取决于 `roles`、`groups` 和 `users`，而不是这些列表。
- 向某人发送请求并不会使其成为审批人。

### 使用阶段

审批有[阶段](../forms/approval.html)时，每个阶段在开始时发出请求：

- 其标题写明是哪个阶段："Production database change: DBAs (stage 2 of 2)"。
- 阶段可以指定自己的 `notifications` 和 `channels`。
- 未指定的阶段使用审批的设置。

这样，可以先通过邮件询问团队负责人，之后再在 DBA 自己的频道中询问他们。

---

## 从消息中决定

从 7.12.0 起，每个请求都带有三个按钮：

- **批准**：打开作业的审核，并选好批准。
- **拒绝**：打开作业的审核，并选好拒绝。
- **打开作业**：打开作业的页面。

它们出现的位置：

- **邮件、Microsoft Teams 和 Slack**：作为按钮。
- **Telegram**：作为正文中的链接。
- **Webhook**：作为 {% raw %}`{{approveLink}}`{% endraw %} 和 {% raw %}`{{rejectLink}}`{% endraw %}，供其内容使用。

批准和拒绝会进入 AnsibleForms，审批人在那里点击一次即可确认。未登录的人先登录（包括单点登录），然后进入同一个对话框。使用 [Slack 应用](../notification-channels/slack.html#voting-from-slack)时，审批人则直接在 Slack 中投票。

### 为什么链接是安全的

- 链接本身不决定任何事：审批人仍需确认。
- 投票像其他投票一样受到检查，因此只有该阶段的审批人才能投出。
- 打开链接的邮件扫描器或聊天预览不会改变任何东西。
- 来自已结束阶段的链接会说明审批已经决定。

链接形如 `https://af.example.com/jobs/42?decide=approve&round=89c3...`。

### 链接需要什么

链接由应用自己的地址构建，即 **系统 > 常规** 中 **服务器** 选项卡上的 **公共根 URL**（见[反向代理](../production/reverse-proxy.html)）。没有它时，不会发送审批邮件，Teams、Telegram 和 Slack 中的请求也不带链接。只有 [Slack 应用](../notification-channels/slack.html#voting-from-slack)会保留批准和拒绝按钮，它们直接在 Slack 中投票。

---

## 阶段决定后

从 7.12.0 起，通道还会得知每个阶段的结果，因此没有人会打开别人已经回复过的请求。

- **Microsoft Teams 和 Slack**：阶段结束时一条简短的后续消息。
- **Telegram**：每次投票时编辑其消息，最后去掉链接。
- **Slack 应用**：每次投票时编辑其消息，最后去掉按钮。
- **邮件和 Webhook**：请求之后不再发送任何内容。

后续消息说明阶段如何结束以及由谁决定：

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- 阶段超时、被中止或其作业被删除时也是如此。

无论多少人投票，每个阶段只发一次，因此需要三次批准的阶段不会刷屏。时间采用应用的时区（**设置 > 外观 > 默认值**）。代理人的投票会写明代谁投票："approved by john, for ldap/maria"（见[委托](../forms/approval.html)）。
