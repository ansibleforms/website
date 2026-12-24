---
layout: default
title: Notifications
parent: Your profile
nav_order: 3
---

# Notifications
{: .no_toc }

Desktop notifications about your jobs, and which jobs raise one
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For everyone who follows jobs: hear about them on your desktop while you work in another window.

From 7.12.0 this is a view of its own, **Profile > Notifications**. Before, it was a tab under **Profile > Preferences** (from 7.3.0). It shows only if your role lets you see jobs (`showJobs`).

---

## Turning them on

Turn on **Desktop notifications**, pick what raises one, then **Save**. The choices show under the switch once it is on.

- The browser asks for permission the first time; allow it.
- The choices are kept in this browser, so set them again in another one. A choice made before 7.12.0 carries over.
- If the browser blocks the site, the switch stays off and says so: allow notifications in the browser's settings for the site, then turn it on again.
- The site must be on `https`: plain `http` cannot show notifications.

---

## What raises one

Each event has a choice of its own, and is **Off**, for your jobs, or for anyone's:

| Event | When | Choices | At first |
|---|---|---|---|
| **Jobs end** | A job that no schedule or **Run later** launched ends, however it ended | **My jobs**, **Anyone's jobs** | **My jobs** |
| **Jobs fail** | A job, a scheduled one too, fails, is aborted, rejected or abandoned, or ends with a warning | **My jobs**, **Anyone's jobs** | **Off** |
| **Scheduled jobs start** | A schedule or **Run later** launches a job | **My schedules**, **Anyone's schedules** | **Off** |
| **Scheduled jobs end** | A job that a schedule or **Run later** launched ends | **My schedules**, **Anyone's schedules** | **Off** |
| **Jobs waiting for approval** | A job stops for an approval | **Mine to approve**, **Anyone's** | **Mine to approve** |

- **My schedules** are the jobs you planned with **Run later**. Recurring schedules belong to nobody, so only **Anyone's schedules** includes them.
- **Mine to approve** are the jobs you may approve.
- The **Anyone's** choices show only if your role sees every job (`showAllJobLogs` or `manageAllJobs`).

A job that matches several choices notifies once.

---

## When they come

The app itself raises them, so it has to be open:

- Only while an AnsibleForms tab is open, even in the background.
- Once, however many tabs are open.
- Not for the steps of a multistep job, only for the job itself.
- Not for the job you are looking at, nor for the approval of a job you launched yourself.

A click on a notification opens its job; a click on an approval opens the jobs waiting for approval.

---

## Approve and Reject on the notification

In Chrome and Edge an approval's notification has **Approve** and **Reject**, which vote at once, without a comment.

- Firefox and Safari show the notification without them.
- A site with a self-signed certificate shows no buttons either.
- From 7.12.0 it closes by itself once the job no longer waits for your vote.

The other ways to answer are on [Answering an approval](approvals/answering.html#where-you-can-answer).
