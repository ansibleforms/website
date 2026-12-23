---
layout: default
title: Approval requests
nav_order: 3
---

# Approval requests
{: .no_toc }

Ask for an approval by mail or in a chat, and decide from the message
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## How it works

When a job reaches an [approval point](../forms/approval.html), it stops and waits for a decision. AnsibleForms then sends an approval request to the people who can decide, by mail, in a chat, or both. They read what the job wants to do and answer from the message itself.

A production database change, for example:

1. Ann launches the form; the job stops at its approval.
2. The DBA team gets a mail and a message in their Teams channel.
3. Maria taps **Approve** on her phone, confirms, and the job runs.
4. The Teams channel gets a short note: "Job 42: approved by maria at 10:42".

---

## Who is asked

The approval names where its request goes, in two lists:

- `notifications`: mail addresses that get the approval mail.
- `channels`: [notification channels](../notification-channels.html) that get it as a message.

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

A few details:

- A mail channel in `channels` sends the approval mail through that server.
- Who may decide comes from `roles`, `groups` and `users`, not from these lists.
- Sending a request to someone does not make them an approver.

### With stages

When the approval has [stages](../forms/approval.html), each stage asks as it starts:

- Its title says which stage it is: "Production database change: DBAs (stage 2 of 2)".
- A stage may name its own `notifications` and `channels`.
- A stage that names none uses the approval's.

So the team lead can be asked by mail, and the DBAs later in their own channel.

---

## Deciding from the message

From 7.12.0 every request carries three buttons:

- **Approve**: opens the job's review with Approve ready.
- **Reject**: opens the job's review with Reject ready.
- **Open the job**: opens the job's page.

Where they appear:

- **Mail, Microsoft Teams and Slack**: as buttons.
- **Telegram**: as links in the text.
- **Webhook**: as {% raw %}`{{approveLink}}`{% endraw %} and {% raw %}`{{rejectLink}}`{% endraw %}, for its payload.

Approve and Reject lead to AnsibleForms, where the approver confirms with one click. Someone not signed in signs in first, single sign-on included, and lands on the same dialog. With a [Slack app](../notification-channels/slack.html#voting-from-slack), approvers vote in Slack itself instead.

### Why a link is safe

- The link decides nothing on its own: the approver still confirms.
- The vote is checked like any other, so only an approver of that stage can give it.
- A mail scanner or chat preview that opens the link changes nothing.
- A link from a stage that is over says the approval is already decided.

A link looks like `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### What the links need

The links are built from the app's own address, the **Public root URL** under **System > General**, on the **Server** tab (see [Behind a reverse proxy](../production/reverse-proxy.html)). Without it, no approval mail is sent, and the requests in Teams, Telegram and Slack carry no links. Only a [Slack app](../notification-channels/slack.html#voting-from-slack) keeps its Approve and Reject, which vote in Slack.

---

## Once a stage is decided

From 7.12.0 the channels also hear how each stage ended, so nobody opens a request someone else already answered.

- **Microsoft Teams and Slack**: one short follow-up when the stage ends.
- **Telegram**: its message is edited on every vote, and loses its links at the end.
- **Slack app**: its message is edited on every vote, and loses its buttons at the end.
- **Mail and webhooks**: nothing more after the request.

A follow-up says how the stage ended and who decided:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- the same for a stage that timed out, was aborted, or whose job was deleted.

It comes once per stage, however many people vote, so a stage that needs three approvals does not fill the channel. Times are in the app's time zone (**Settings > Appearance > Defaults**). A delegate's vote says for whom: "approved by john, for ldap/maria" (see [Delegation](../forms/approval.html)).
