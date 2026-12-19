---
layout: default
title: Approval requests
nav_order: 4
---

# Approval requests
{: .no_toc }

Ask for an approval by mail or in a chat, and decide from the message
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Who is asked

When a job reaches an [approval point](../forms/approval.html), it stops and waits, and the request goes out to the people who can decide. The approval names them in two lists: `notifications`, the mail addresses that get the approval mail, and `channels`, the [notification channels](../notification-channels.html) that get the request as a message. A production database change, for instance, can mail the DBA team and post in their Teams and Slack channels:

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

A mail channel named in `channels` sends the approval mail through that server instead of the default one.

When the approval has [stages](../forms/approval.html#approvers-and-stages), each stage sends its own request as it starts, its title saying which stage it is ("Production database change: DBAs (stage 2 of 2)"). A stage may name its own `notifications` and `channels`, so the team lead and the DBAs can be asked in different places; a stage that names none uses the approval's.

---

## Deciding from the message

From 7.12.0 the request carries three buttons: **Approve**, **Reject** and **Open the job**. They are on the Teams card, on the Slack message and in the mail; Telegram has them as links in its text, and a webhook gets the first two as {% raw %}`{{approveLink}}`{% endraw %} and {% raw %}`{{rejectLink}}`{% endraw %} for its payload.

**Approve** and **Reject** open the job in AnsibleForms, on its review dialog, with that choice already picked. An approver who is not signed in signs in first, single sign-on included, and lands on the same dialog. The link looks like this:

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

The link itself decides nothing: the approver still confirms in the dialog, and the vote is checked like any other. A mail scanner or a chat preview that opens the link therefore changes nothing. A link from a stage that is already over says the approval is already decided, and someone who may not decide that stage is told so.

The links need the app's own address, the **Public root URL** on the **Server** tab of **System > General** (see [Behind a reverse proxy](../production/reverse-proxy.html)). Without it, the messages carry no buttons.

---

## Once a stage is decided

From 7.12.0 the channels also hear how each stage ended, so nobody opens a request someone else already answered.

Microsoft Teams and Slack get one short follow-up when the stage ends, for example "Job 42: approved by maria at 10:42". It also says when a stage was rejected, timed out, aborted or deleted. It comes once per stage, however many people vote, so a stage that needs three approvals does not fill the channel.

Telegram's message is edited instead, on every vote: it adds who voted and when, and once the stage ends it loses its Approve and Reject links.

Mail and webhooks get nothing more after the request.

The times are in the app's time zone (**Settings > Appearance > Defaults**). A vote a delegate gave says for whom, "approved by john, for ldap/maria" (see [Delegation](../forms/approval.html#delegation)).
