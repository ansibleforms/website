---
layout: default
title: Slack
parent: Notification channels
nav_order: 2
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

## Making the webhook

Slack posts through an incoming webhook of a Slack app:

1. At [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) in your workspace.
2. Under **Incoming Webhooks**, turn **Activate Incoming Webhooks** on.
3. **Add New Webhook to Workspace**, pick the channel and allow it.
4. Copy the webhook URL, `https://hooks.slack.com/services/...`.

---

## The channel

Under **Connections > Notifications**, **Add notification channel** with the type **Slack**. Its **Webhook** step holds one field:

| Field | Meaning |
|---|---|
| Webhook | The incoming webhook's URL. |

The address is the secret that lets anyone post to the channel: it is stored encrypted and never shown again once saved.

In a repository or in the config seed, the channel is `type: slack` with `webhook_url: ${SLACK_WEBHOOK}`; see [As code](../notifications/as-code.html).

---

## What it posts

A message with the title in bold, the text, and buttons:

| What | Buttons |
|---|---|
| A [job notification](../notifications/jobs.html) | One to the job |
| An [approval request](../notifications/approvals.html) | **Approve**, **Reject** and **Open the job** (from 7.12.0) |
| A stage decided | One short follow-up, "Job 42: approved by maria at 10:42", with a button to the job (from 7.12.0) |

**Approve** and **Reject** open the job's review dialog in AnsibleForms with that choice; the vote is still a click there. Without a **Public root URL** the messages carry no buttons.

A message posted through an incoming webhook cannot be changed either: what became of an approval comes as the follow-up.

---

## Testing

**Send test**, on the channel's page or in its row menu, posts a test message to the channel: see [Testing a channel](testing.html).
