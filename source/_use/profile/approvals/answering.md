---
layout: default
title: Answering an approval
parent: Approvals
nav_order: 1
---

# Answering an approval
{: .no_toc }

Approve or reject a job in the app, in Slack, or from a message in Teams, Telegram or your mail
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For everyone who approves jobs: where the requests reach you, how to answer, and what your answer does.

---

## The jobs that wait for you

A form can have an [approval point](../../forms/approval.html): its job stops there, in status `approve`, until the people it names have answered. You find out in several places:

- **The bell** in the header counts the jobs waiting for an approval you may give (see [In the app](../../notifications/in-the-app.html)).
- **Jobs > Waiting for approval** lists them.
- **A desktop notification**, when you turned them on (see [Notifications](../notifications.html)).
- **A message** in Slack, Microsoft Teams, Telegram or your mail, when the form sends one there.

---

## Where you can answer

From 7.12.0 a message carries **Approve** and **Reject** too, so you can start from wherever you read it:

| Where | What Approve and Reject do |
|---|---|
| **The app** | Decide in the job's review, with a comment if you like |
| **Slack**, through a Slack app | Vote in Slack itself, after Slack asks you to confirm |
| **Slack**, through a webhook | Open the job's review in AnsibleForms, where you confirm |
| **Microsoft Teams** | Open the job's review in AnsibleForms, where you confirm |
| **Telegram** | Open the job's review in AnsibleForms, where you confirm; they are links in the text |
| **Mail** | Open the job's review in AnsibleForms, where you confirm |
| **A desktop notification**, in Chrome and Edge | Vote at once, without opening the app |

If you are not signed in, a link takes you through the sign-in first, then to the review. A link whose approval is already decided says so and changes nothing.

An admin chooses how Slack works when adding the channel (see [Voting from Slack](../../notification-channels/slack.html#voting-from-slack)). To vote in Slack, your Slack account needs the same email address as your AnsibleForms user. If you sign in through a directory or single sign-on, you must have signed in to AnsibleForms before. What each message looks like is on [Approval requests](../../notifications/approvals.html).

---

## Approve or reject

**Review approval**, on the job's page or in its row menu, shows what is asked, the form, who launched the job and when. It also shows how many approvals it has so far and when it expires, if the form sets those or, from 7.14.0, the instance has a [time limit](../../forms/approval.html#a-time-limit).

| Answer | What happens |
|---|---|
| **Approve** | The job goes on, or waits for the other approvers or for its next stage |
| **Reject** | The job ends as `rejected`, whatever the other approvers said. In a [workflow](../../workflows/running.html#approvals) only the approval fails, and the workflow goes on along its *on failure* links |

From 7.12.0 you can add a **Comment**, such as a ticket number or the reason for a reject. It is kept with your vote. A vote from Slack or from a desktop notification has no comment.

You vote once on an approval, and cannot change your vote afterwards.

---

## What you cannot approve

An approver may be refused in two cases, so that more than one person looks at a job:

- **A job you launched yourself**, unless its form sets `allowSelf`. If you are one of its approvers, you can still reject it, to withdraw it.
- **A second stage of the same job** (from 7.12.0), when you approved an earlier one, unless its form sets `allowSameApprover`.

Neither applies to an admin, who may approve any job.

---

## Several approvers, stages and time limits

From 7.12.0 a form can ask for more than one answer, or for an answer in time:

- **Several approvers**: the job waits until enough different people approved, such as 2 of 3. One reject is enough to refuse it.
- **Stages**: one group approves after another, such as a team lead, then the DBAs. You are asked when your stage starts.
- **A time limit**: when nobody decides in time, the job is rejected or approved by itself, as the form says.

While you are away, someone else can answer for you: see [Delegating your approvals](delegating.html). How a form sets the rest is on [Approval points](../../forms/approval.html#approvers-and-stages).

---

## Who voted

From 7.12.0 the job's page lists the **Votes**: who approved or rejected, when, for whom if they were a delegate, and their comment. With stages, it shows each stage and where it stands.

The job's output says it as well, such as `approved by maria, 1 of 2`, and `in Slack` for a vote given there. Telegram, and Slack when it works through its app, edit their message on every vote; Teams and a Slack webhook get one short message when a stage is decided.

The votes outlive the job: they are kept when it is cleaned up. An admin, or anyone who may see the audit log, reads them all in the API with `GET /api/v2/approval-votes`.
