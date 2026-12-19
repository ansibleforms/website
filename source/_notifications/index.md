---
layout: default
title: Notifications
nav_order: 1
permalink: /notifications/
---

# Notifications
{: .no_toc }

What AnsibleForms tells whom, when, and where it sends it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What is sent

AnsibleForms tells people about jobs in three ways: a mail or a channel message a form asks for, an approval request, and what shows in the app itself.

| What | When | To whom | Set in |
|---|---|---|---|
| [Job notifications](notifications/jobs.html) | A job ends, or something happens to it (launched, approved, deleted...) | The form's `recipients` and `channels` | The form's `notifications` |
| [Approval requests](notifications/approvals.html) | A job waits for an approval, at each stage; a short follow-up once the stage is decided | The approval's `notifications` and `channels` | The form's `approval` |
| [The bell](notifications/in-the-app.html#the-bell) | Something waits for you: a paused job, an approval, a runner, a failed pull | You, in the header | Nothing: it follows your roles |
| [Desktop notifications](notifications/in-the-app.html#desktop-notifications) | A job you launched ends, a job waits for your approval | You, in this browser | **Profile > Preferences** |

---

## Where it is sent

Mails and channel messages go through the [notification channels](notification-channels.html) an admin adds under **Connections > Notifications**: mail servers, Microsoft 365, Slack, Microsoft Teams, Telegram and webhooks. A form names them by their name. They can also be kept in a repository or in the config seed: see [As code](notifications/as-code.html).

A notification that cannot be sent is written to the log; it never fails a job or an approval.

---

## In this section

| Page | What it covers |
|---|---|
| [Notification channels](notification-channels.html) | The mail servers and chat channels, one page per type |
| [Job notifications](notifications/jobs.html) | A form's `notifications`: who hears about its jobs, and when |
| [Approval requests](notifications/approvals.html) | Asking for an approval, Approve and Reject from the message, the follow-up |
| [In the app](notifications/in-the-app.html) | The bell and desktop notifications |
| [As code](notifications/as-code.html) | The channels in a repository or in the config seed |
