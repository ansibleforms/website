---
layout: default
title: Approvals
nav_order: 5
has_children: true
has_toc: false
---

# Approvals
{: .no_toc }

Approve or reject the jobs that wait for you, and hand your approvals on while you are away
{: .fs-6 .fw-300 }

---

For everyone who approves jobs: what waits for you, and who answers while you are away.

---

## How approvals work

A form can ask for an approval before it runs, or between two of its steps. Its job then waits until the people the form names have answered, and goes on or ends with their answer.

You can answer in the app, or start from a message: from 7.12.0 a request in Slack, Microsoft Teams, Telegram or your mail has **Approve** and **Reject**. With a [Slack app](../notification-channels/slack.html#voting-from-slack) you vote in Slack itself; the others open the job in AnsibleForms, where you confirm (see [Where you can answer](approvals/answering.html#where-you-can-answer)).

While you are away, a delegation lets someone else answer for you. How a form asks for an approval is on [Approval points](../forms/approval.html), for whoever builds the forms.

---

## What an approval can do

Release 7.12.0 brought all of these. The form sets the approvers, the stages and the time limit; the rest is there for every approval:

| What | What it means for you | Read more |
|---|---|---|
| **Several approvers (quorum)** | The job waits until enough different people approved, such as 2 of 3 | [Several approvers](../forms/approval.html#several-approvers) |
| **Stages** | One group approves after another, each stage with its own approvers and quorum | [Approvers and stages](../forms/approval.html#approvers-and-stages) |
| **Groups and users** | Approvers are named by group or by user, besides by role | [Approvers and stages](../forms/approval.html#approvers-and-stages) |
| **Time limit** | When nobody decides in time, the job is rejected, or approved, by itself | [A time limit](../forms/approval.html#a-time-limit) |
| **Delegation** | A user, a group or a role answers for you while you are away | [Delegating your approvals](approvals/delegating.html) |
| **Answering from a message** | Slack, Teams, Telegram and mail carry **Approve** and **Reject** | [Where you can answer](approvals/answering.html#where-you-can-answer) |
| **Comments and votes** | You say why, and the job shows who voted, when and for whom | [Who voted](approvals/answering.html#who-voted) |

Two rules make sure a second person looks: from 7.3.0 you do not approve a job you launched, and from 7.12.0 you do not approve two stages of the same job. A form can lift either one.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Answering an approval](approvals/answering.html) | Approve or reject a job in the app, in Slack, or from a message in Teams, Telegram or your mail |
| [Delegating your approvals](approvals/delegating.html) | Let someone else approve for you while you are away |
| [Managing delegations](approvals/managing.html) | Who may delegate, and the delegations of every user |
