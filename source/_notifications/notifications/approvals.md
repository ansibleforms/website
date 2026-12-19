---
layout: default
title: Approval requests
nav_order: 4
---

# Approval requests
{: .no_toc }

Ask for an approval by mail or in a channel, and decide from the message
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Who is asked

When a job reaches an [approval point](../forms/approval.html), it waits and the approval's request goes out:

- `notifications`: the email addresses that get the approval mail;
- `channels`: the [notification channels](../notification-channels.html) that get the approval message, Slack, Microsoft Teams, Telegram or a webhook. A mail channel in the list sends the approval mail through that server instead of the default one.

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

With [stages](../forms/approval.html#approvers-and-stages), each stage sends its own request when it starts, titled with the stage ("Title: DBAs (stage 2 of 2)"). A stage may name its own `notifications` and `channels`; without them it uses the approval's.

---

## Approve and reject links

From 7.12.0 the request has three buttons, **Approve**, **Reject** and **Open the job**: on the Teams card, on the Slack message, in the mail, and as links in Telegram's text. A webhook gets the first two as `{{approveLink}}` and `{{rejectLink}}`.

**Approve** and **Reject** open the job's review dialog with that choice filled in, after a sign-in when needed (single sign-on too):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

A link decides nothing by itself: the approver still clicks the choice in the dialog, checked as any other vote, so a mail scanner opening it changes nothing. A link of a stage that is over says the approval is already decided, and someone who may not decide is told so. Without a **Public root URL** (**System > General**, **Server** tab, see [Behind a reverse proxy](../production/reverse-proxy.html)), the messages carry no links.

---

## Once a stage is decided

From 7.12.0 the channels hear how it ended:

| Channel | What it gets |
|---|---|
| Microsoft Teams, Slack | One short follow-up when the stage ends: "Job 42: approved by maria at 10:42", or rejected, timed out, aborted, deleted |
| Telegram | Its message edited on every vote, with who voted and when, and without its Approve and Reject links once the stage ends |
| Mail, webhook | Nothing more |

The times are in the app's time zone (**Settings > Appearance > Defaults**). A follow-up comes once per stage, however many people vote. A delegate's vote says for whom: "approved by john, for ldap/maria" (see [Delegation](../forms/approval.html#delegation)).
