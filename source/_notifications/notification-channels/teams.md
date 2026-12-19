---
layout: default
title: Microsoft Teams
parent: Notification channels
nav_order: 2.5
---

# Microsoft Teams
{: .no_toc }

A card in a Teams channel, through a Workflows webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Making the webhook

Teams posts through a Workflows webhook of the channel:

1. In Teams, on the channel, open **...** > **Workflows**.
2. Choose **Post to a channel when a webhook request is received**, name it, and confirm the team and the channel.
3. Copy the URL the workflow shows once it is made.

---

## The channel

Under **Connections > Notifications**, **Add notification channel** with the type **Microsoft Teams**. Its **Webhook** step holds one field:

| Field | Meaning |
|---|---|
| Webhook | The Workflows webhook's URL. |

The address is the secret that lets anyone post to the channel: it is stored encrypted and never shown again once saved.

In a repository or in the config seed, the channel is `type: teams` with `webhook_url: ${TEAMS_WEBHOOK}`; see [As code](../notifications/as-code.html).

---

## What it posts

An Adaptive Card with the title in bold, the text, and buttons:

| What | Buttons |
|---|---|
| A [job notification](../notifications/jobs.html) | One to the job |
| An [approval request](../notifications/approvals.html) | **Approve**, **Reject** and **Open the job** (from 7.12.0) |
| A stage decided | One short follow-up, "Job 42: approved by maria at 10:42", with a button to the job (from 7.12.0) |

**Approve** and **Reject** open the job's review dialog in AnsibleForms with that choice; the vote is still a click there. Without a **Public root URL** the messages carry no buttons.

A card cannot be changed once it is posted: what became of an approval comes as the follow-up.

---

## Testing

**Send test**, on the channel's page or in its row menu, posts a test message to the channel: see [Testing a channel](testing.html).
