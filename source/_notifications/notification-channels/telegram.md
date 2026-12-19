---
layout: default
title: Telegram
parent: Notification channels
nav_order: 3
---

# Telegram
{: .no_toc }

A message from a bot in a Telegram chat, group or channel
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What it is for

A Telegram channel has a bot of yours post in a Telegram chat, group or channel, for example the on-call group: a failed nightly patch run, or an approval request with its links. AnsibleForms calls Telegram's Bot API; Telegram never needs to reach AnsibleForms.

---

## What you need first

A bot and the id of the chat it posts in:

1. In Telegram, talk to **@BotFather**, send `/newbot` and follow its questions. It answers with the bot's token, such as `123456789:AAE...`.
2. Add the bot to the group or channel it should post in. In a channel, make it an admin that may post messages.
3. Find the chat's id: send a message in the group, then open `https://api.telegram.org/bot<token>/getUpdates` in a browser and read `chat.id` in the answer. A group's or a channel's id is a negative number, such as `-1001234567890`.

In AnsibleForms, keep the token in a credential: under [Connections > Credentials](../credentials.html), make an **api** credential whose password is the bot token.

---

## Adding it

Under **Connections > Notifications**, **Add notification channel**, give it a name such as `oncall-telegram`, and choose the type **Telegram**. Two steps follow:

- **Credentials**: the **Bot token**, the api credential you made.
- **Bot**: the **Chat id** the bot posts in, and the **Bot API address**, which you leave empty unless you run a Bot API server of your own; empty means `api.telegram.org`.

---

## What it posts

Each message has its title in bold, its text, and links under it:

- A [job notification](../notifications/jobs.html) has a link to the job.
- An [approval request](../notifications/approvals.html) has, from 7.12.0, **Approve**, **Reject** and **Open the job** as links in the text. Approve and Reject open the job's review in AnsibleForms with that choice ready; the approver still confirms there. They are links rather than buttons because Telegram refuses buttons to addresses it deems invalid, such as an intranet name, and would drop the whole message.
- Unlike Slack and Teams, a Telegram message can be edited: from 7.12.0 the approval request itself is updated on every vote, such as "Approved by maria at 10:42. 1 of 2 approvals.", and loses its Approve and Reject links once the stage is decided.

Without a **Public root URL** (**System > General**, **Server** tab) the messages carry no links.

---

## As code

In a repository or the config seed, the channel names its credential:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

See [As code](../notifications/as-code.html).

---

## Testing

**Send test**, on the channel's page or in its row menu, has the bot post a test message in the chat. The test uses the channel as saved, so save your changes first, and it works on a channel that is turned off. If it fails, the dialog says why.
