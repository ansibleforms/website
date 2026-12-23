---
layout: default
title: What is sent
nav_order: 1
permalink: /notifications/
---

# What is sent
{: .no_toc }

Every message AnsibleForms sends, when, and to whom
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Messages about jobs

A form can tell people how its jobs go. Its notifications send updates by mail, Slack, Microsoft Teams, Telegram or a webhook: when a job ends with a given status, or when something happens to it, such as its launch or its approval. A failed nightly patch run can mail the operations team and post in their Teams channel, while a successful one stays quiet. See [Job notifications](jobs.html).

---

## Approval requests

A job that needs an approval asks for it. The form's `approval` names the mail addresses and channels to ask, for each stage when the approval has several, and each stage is asked as it starts. From 7.12.0 the message carries **Approve** and **Reject**, which open the job's review in AnsibleForms with that choice ready, so an approver decides in two clicks from a mail or a chat; with a Slack app they vote in Slack itself. Once the stage is decided, Slack and Teams get a short follow-up saying who decided it and when; the message of Telegram or a Slack app is edited to say so. See [Approval requests](approvals.html).

---

## In the app

Some notices never leave AnsibleForms. The bell in the header counts what waits for you, such as a job waiting for your approval, a paused job or a failed repository pull; it follows your roles and needs no setting. Desktop notifications pop up in your browser when a job you launched ends or a job waits for your approval; you turn them on under **Profile > Notifications**. See [In the app](in-the-app.html).

---

## Where it is sent

Mails and chat messages go through the [notification channels](../notification-channels.html) an admin adds under **Connections > Notifications**: mail servers, Microsoft 365, Slack, Microsoft Teams, Telegram and webhooks. A form names a channel by its name, so a channel's webhook or password changes in one place. Channels can also be kept in a repository or in the config seed, described in [As code](as-code.html).

A message that cannot be sent is written to the log. It never fails a job or an approval. The mails about jobs and approvals need the **Public root URL** (**System > General**, **Server** tab): while it is empty, none is sent.
