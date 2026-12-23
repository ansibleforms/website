---
layout: default
title: Channels
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
---

# Notification channels
{: .no_toc }

Where mails and chat messages go: mail, Slack, Teams, Telegram, webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What a channel is

A notification channel is one place AnsibleForms can send a message to: a mail server, a Slack channel, a Microsoft Teams channel, a Telegram chat or any web address that takes JSON. An admin adds the channels once, and forms then name them in their `notifications` and their `approval` with `channels:`. A nightly patch form can name `ops-teams`, and when the Teams webhook changes, you change it on that one channel, not in every form.

A message that cannot be sent is written to the log. It never fails the job or the approval it was about.

---

## The types

Each channel has one type, chosen when you make it. It has a page of its own here:

- [Mail](notification-channels/mail.html): mail through an SMTP server, the most common choice for approval requests.
- [Microsoft 365](notification-channels/microsoft-365.html): mail through Microsoft 365 with an app registration instead of a password, from 7.6.0.
- [Slack](notification-channels/slack.html): a message in a Slack channel, through an incoming webhook or, from 7.12.0, a Slack app.
- [Microsoft Teams](notification-channels/teams.html): a card in a Teams channel, through a Workflows webhook.
- [Telegram](notification-channels/telegram.html): a message from a bot in a Telegram chat.
- [Webhook](notification-channels/webhook.html): a JSON request to any HTTP endpoint, such as a ticketing tool, built from a template.

From 7.12.0, an approval request sent to Slack, Teams, Telegram or by mail carries **Approve** and **Reject** besides the link to the job. See [Approval requests](notifications/approvals.html).

---

## Adding a channel

Channels live under **Connections > Notifications**. The list shows whether each channel is enabled, its name, its type and its description; the default mail server has a **Default** pill after its type.

**Add notification channel** opens a dialog in steps. First the **Channel**: its name, which is what forms write in `channels:`, and an optional description. Then the **Type**, which cannot be changed later. The next steps depend on the type and are explained on its page: a mail channel asks for its credential and its sender, a Slack channel for its delivery, then its webhook or its Slack app, a Teams channel for its webhook, a Telegram channel for its bot, a webhook for its endpoint and its payload.

Once made, a row opens the channel's own page, with the other steps as tabs after **Details**, and **Send test**, **Delete** and **Save** at the top right. On **Details**, the **Enabled** switch turns the channel on or off; a channel turned off is skipped and the log says so. A mail channel also has the **Default** switch there; it is turned off only by making another channel the default. Both are written by **Save**. The row menu offers the same actions: **Edit**, **Enable** or **Disable**, **Make default** for mail, **Send test** and **Delete**.

---

## Who may change channels

Admins, and users with the `showConnectionsSettings` role option. Such a user cannot pick a credential that only an admin may name (see [Who may change a credential](credentials.html#who-may-change-a-credential)). When they change where a channel sends, such as a webhook's address or a Telegram Bot API address, the channel drops the credential it named unless they pick one in the same change, so a token is never sent somewhere new without someone choosing it. On a mail channel that sends through Microsoft 365, only an admin may change **Mail from** and **Send through**.

A channel declared in the [config seed](seed/) is read only on this page, and can still be tested. Channels can also be kept in a repository; see [As code](notifications/as-code.html).
