---
layout: default
title: "Slack"
parent: "通道"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: bfe1e7a09fb89a8eabaa7c04bcea1c40e961a4b7
---

# Slack
{: .no_toc }

通过传入 Webhook 发到 Slack 频道的消息
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 用途

Slack 通道在您的 Slack 工作区的一个频道中发布消息，例如 `#ops`：夜间补丁运行失败，或团队可以在手机上处理的审批请求。AnsibleForms 通过传入 Webhook 发布，这是 Slack 为该频道提供的一个机密地址，因此 Slack 从不需要访问 AnsibleForms。

它有两种发布方式，即其 **投递方式**。**传入 Webhook** 最简单：其批准和拒绝按钮会打开 AnsibleForms，由审批人在那里确认。从 7.12.0 起，**Slack 应用** 让审批人直接在 Slack 中投票，如[在 Slack 中投票](#voting-from-slack)所述。

---

## 在 Slack 中创建 Webhook

传入 Webhook 属于一个 Slack 应用，您只需为工作区创建一次：

1. 在 [api.slack.com/apps](https://api.slack.com/apps) 选择 **Create New App**，然后选择 **From scratch**，并选择您的工作区。
2. 在 **Incoming Webhooks** 下打开 **Activate Incoming Webhooks**。
3. 选择 **Add New Webhook to Workspace**，选择频道，例如 `#ops`，并允许。
4. 复制 Webhook URL。它以 `https://hooks.slack.com/services/` 开头。

每个 Slack 频道都需要自己的 Webhook：对于 `#ops` 和 `#dba-approvals`，请添加两个 Webhook，并在 AnsibleForms 中添加两个通道。

---

## 添加

在 **连接 > 通知** 下，点击 **添加通知通道**，为它取一个名称，例如 `ops-slack`，并选择类型 **Slack**。在 **投递方式** 步骤（从 7.12.0 起）保留 **传入 Webhook**。**Webhook** 步骤只要求一项，即 **Webhook**：粘贴您复制的 URL。

任何拥有该地址的人都能在您的频道中发帖，因此 AnsibleForms 将其视为机密：它加密存储，保存后不再显示。要更改它，请粘贴一个新的。

---

## 发布的内容

每条消息的标题加粗，带有正文，下方有按钮：

- [作业通知](../notifications/jobs.html)有一个指向作业的按钮。
- 从 7.12.0 起，[审批请求](../notifications/approvals.html)带有 **批准**、**拒绝** 和 **打开作业**。批准和拒绝会在 AnsibleForms 中打开作业的审核并选好该选项；审批人仍需在那里确认，必要时先登录。
- 审批阶段决定后，会收到一条简短的后续消息，例如 "Job 42: approved by maria at 10:42"，带有指向作业的按钮（从 7.12.0 起）。通过 Webhook 发布的消息之后无法更改，因此频道通过后续消息得知结果。

没有 **公共根 URL**（**系统 > 常规** 的 **服务器** 选项卡）时，消息不带按钮，因为没有可链接的地址。只有 Slack 应用的批准和拒绝按钮会保留，因为它们直接在 Slack 中投票。

---

## 作为代码

在仓库或配置种子中，Webhook 来自环境变量，因此它从不出现在 git 中：

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

见[作为代码](../notifications/as-code.html)。

---

## 测试

通道页面或其行菜单中的 **发送测试** 会在 Slack 频道中发布一条测试消息。测试使用已保存的通道，因此请先保存您的更改；它对已关闭的通道也有效。失败时，对话框会说明原因。

---

## 在 Slack 中投票

从 7.12.0 起，Slack 通道可以通过 Slack 应用而不是 Webhook 发布。这样，其审批请求带有的 **批准** 和 **拒绝** 按钮会在 Slack 中直接投票，Slack 会先请审批人确认。消息会在每次投票时被编辑，例如 "Approved by maria at 10:42. 1 of 2 approvals."，并在阶段决定后去掉按钮。

互联网上的任何东西都不需要访问 AnsibleForms。AnsibleForms 自己打开一条到 Slack 的连接（Slack 称之为 Socket Mode），点击通过这条连接传回。

### 创建 Slack 应用

1. 在 [api.slack.com/apps](https://api.slack.com/apps) 选择 **Create New App**，然后选择 **From an app manifest**，并选择您的工作区。
2. 粘贴下面的清单并创建应用。
3. 在 **Basic Information** 下，创建一个范围为 `connections:write` 的 **App-Level Token**。它以 `xapp-` 开头。
4. 在 **Install App** 下，将应用安装到您的工作区，并复制 **Bot User OAuth Token**。它以 `xoxb-` 开头。
5. 在 Slack 频道中，用 `/invite @AnsibleForms` 邀请机器人，然后从频道详情底部复制频道 ID，例如 `C0123456789`。

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

每个 AnsibleForms 实例创建一个 Slack 应用。Slack 只把每次点击交给应用的一条连接，因此共用一个应用的测试实例和生产实例都会漏掉点击。

### 在 AnsibleForms 中添加

先在 **连接 > 凭据** 下，将每个令牌保存在类型为 **API** 的凭据中，令牌作为其密码：一个用于机器人令牌，一个用于应用级令牌。然后添加类型为 **Slack**、投递方式为 **Slack 应用** 的通道。它要求选择 **机器人令牌** 凭据和 **应用级令牌** 凭据，然后填写 **频道 ID**。

保存后，通道页面会显示其 **连接**：已连接，或未连接的原因。**发送测试** 会检查两个令牌并发布一条测试消息，因此未被邀请到频道的机器人会立即显现。

### 谁投票

点击的人是与其 Slack 账户电子邮件地址相同的 AnsibleForms 用户：本地用户，或之前登录过 AnsibleForms 的目录用户或单点登录用户。他们的投票与在应用中投出的一样计数：审批的审批人、委托、所需的批准数量，以及申请人不能批准自己作业的规则都适用。作业的输出会写明这一点，例如 "approved by maria, in Slack"。

当某次点击无法计数时，只有点击的人会在 Slack 中看到原因：其电子邮件不匹配任何用户、有多个用户使用该电子邮件、他们不是此阶段的审批人，或阶段已经决定。

### 作为代码

使用 Slack 应用的通道会引用它的两个凭据，这里将它们声明在通道旁边，令牌放在环境变量中：

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Slack 应用通道调用 `https://slack.com/api`。对于其他 Slack，例如 GovSlack，请在通道上将 `api_url` 设为其 Web API 的地址：应用中没有对应的字段。
