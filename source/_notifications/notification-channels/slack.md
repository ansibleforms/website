---
layout: default
title: Slack
parent: Channels
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
---

# Slack
{: .no_toc }

A message in a Slack channel, through an incoming webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A Slack channel posts messages in one channel of your Slack workspace, for example `#ops`: a failed nightly patch run, or an approval request the team can act on from their phones. AnsibleForms posts through an incoming webhook, a secret address Slack gives you for that channel, so Slack never needs to reach AnsibleForms.

It posts in one of two ways, its **Delivery**. An **Incoming webhook** is the simplest: its Approve and Reject buttons open AnsibleForms, where the approver confirms. A **Slack app**, from 7.12.0, lets approvers vote in Slack itself, as [Voting from Slack](#voting-from-slack) explains.

---

## Making the webhook in Slack

An incoming webhook belongs to a Slack app, which you make once for your workspace:

1. At [api.slack.com/apps](https://api.slack.com/apps), choose **Create New App**, then **From scratch**, and pick your workspace.
2. Under **Incoming Webhooks**, turn **Activate Incoming Webhooks** on.
3. Choose **Add New Webhook to Workspace**, pick the channel, such as `#ops`, and allow it.
4. Copy the webhook URL. It starts with `https://hooks.slack.com/services/`.

Each Slack channel needs its own webhook: for `#ops` and `#dba-approvals`, add two webhooks and two channels in AnsibleForms.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `ops-slack`, and choose the type **Slack**. On the **Delivery** step (from 7.12.0), keep **Incoming webhook**. The **Webhook** step asks for one thing, the **Webhook**: paste the URL you copied.

Anyone who has that address can post in your channel, so AnsibleForms treats it as a secret: it is stored encrypted and never shown again once saved. To change it, paste a new one.

---

## What it posts

Each message has its title in bold, its text, and buttons under it:

- A [job notification](../notifications/jobs.html) has one button, to the job.
- An [approval request](../notifications/approvals.html) has, from 7.12.0, **Approve**, **Reject** and **Open the job**. Approve and Reject open the job's review in AnsibleForms with that choice ready; the approver still confirms there, after signing in if needed.
- When an approval stage is decided, a short follow-up arrives, such as "Job 42: approved by maria at 10:42", with a button to the job (from 7.12.0). A message posted through a webhook cannot be changed afterwards, so the follow-up is how the channel learns the outcome.

Without a **Public root URL** (**System > General**, **Server** tab) the messages carry no buttons, since there is no address to link to. Only the Approve and Reject of a Slack app stay, as they vote in Slack.

---

## As code

In a repository or the config seed, the webhook comes from an environment variable, so it never sits in git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

See [As code](../notifications/as-code.html).

---

## Testing

**Send test**, on the channel's page or in its row menu, posts a test message in the Slack channel. The test uses the channel as saved, so save your changes first, and it works on a channel that is turned off. If it fails, the dialog says why.

---

## Voting from Slack

From 7.12.0 a Slack channel can post through a Slack app instead of a webhook. Its approval requests then carry **Approve** and **Reject** buttons that vote in Slack itself, after Slack asks the approver to confirm. The message is edited on every vote, such as "Approved by maria at 10:42. 1 of 2 approvals.", and loses its buttons once the stage is decided.

Nothing on the internet needs to reach AnsibleForms. AnsibleForms opens a connection to Slack itself (Slack calls it Socket Mode), and the clicks come back over it.

### Making the Slack app

1. At [api.slack.com/apps](https://api.slack.com/apps), choose **Create New App**, then **From an app manifest**, and pick your workspace.
2. Paste the manifest below and create the app.
3. Under **Basic Information**, make an **App-Level Token** with the scope `connections:write`. It starts with `xapp-`.
4. Under **Install App**, install it to your workspace and copy the **Bot User OAuth Token**. It starts with `xoxb-`.
5. In the Slack channel, invite the bot with `/invite @AnsibleForms`, then copy the channel's ID from the bottom of its details, such as `C0123456789`.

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

Make one Slack app for each AnsibleForms instance. Slack hands each click to only one connection of an app, so a test and a production instance sharing one app would each miss clicks.

### Adding it in AnsibleForms

First keep each token in a credential of type **api** under **Connections > Credentials**, the token as its password: one for the bot token, one for the app-level token. Then add the channel with the type **Slack** and the delivery **Slack app**. It asks for the **Bot token** credential and the **App-level token** credential, then for the **Channel ID**.

Once saved, the channel's page shows its **Connection**: connected, or why not. **Send test** checks both tokens and posts a test message, so a bot that was not invited to the channel shows at once.

### Who votes

The person who clicks is the AnsibleForms user with the same email address as their Slack account: a local user, or a user of a directory or single sign-on who signed in to AnsibleForms before. Their vote counts as one given in the app: the approval's approvers, delegations, the number of approvals needed and the rule that a requester does not approve their own job all apply. The job's output says so, such as "approved by maria, in Slack".

When a click cannot count, only the person who clicked sees why in Slack: their email matches no user, several users have it, they are not an approver of this stage, or the stage is already decided.

### As code

A Slack app channel names its two credentials, here declared next to it, with the tokens in environment variables:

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

A Slack app channel calls `https://slack.com/api`. For another Slack, such as GovSlack, set `api_url` on it to the address of its Web API: it has no field in the app.
