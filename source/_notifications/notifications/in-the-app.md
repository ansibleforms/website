---
layout: default
title: In the app
nav_order: 5
---

# In the app
{: .no_toc }

The bell in the header and the notifications of your desktop
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The bell

The bell in the header gathers what waits for you, so you see at a glance whether anything needs you. From 7.11.0 it shows a red count of everything waiting, and a click opens a menu that lists only the kinds of things that wait, each with its own orange count. A click on a row opens the page where you deal with it.

The rows, in the order the menu shows them:

- **Jobs paused**: jobs paused and waiting to go on. It opens **Jobs > Paused**.
- **Jobs waiting for approval**: jobs waiting for an approval you may give. It opens **Jobs > Waiting for approval**.
- **Runners waiting for approval**: [runners](../runners/list.html#approving-a-runner) that asked to join. It opens **Connections > Runners**.
- **Builders waiting for approval**: [builders](../rte/builder.html#joining-the-controller) that asked to join. It opens **Connections > Builders**.
- **Repositories with a failed pull**: [repositories](../repositories/adding.html#the-repositories-page) whose last pull failed. It opens **Connections > Repositories**.
- **Repositories with a failed push**: repositories whose last push failed. It opens **Connections > Repositories**.

An admin counts every user's jobs, as does a role with `showAllJobLogs` or `manageAllJobs`; anyone else counts their own. A multistep job counts once, not each of its steps. The job rows show to users who see the Jobs page; the runner, builder and repository rows to roles with `showSettings` or `showConnectionsSettings`. A label follows its count, **Job paused** for one and **Jobs paused** for more.

A row leaves the menu by itself once its cause is handled: the job resumed or aborted, the runner approved, the next pull worked. The counts follow live, without a reload. With nothing waiting, the bell shows no count and its menu says **Nothing pending**.

Up to 7.10, the bell counted only the jobs and runners waiting for approval.

---

## Desktop notifications

Desktop notifications pop up on your computer, outside the browser, so you hear about your jobs while you work elsewhere. From 7.12.0 they have their own view, **Profile > Notifications**; before, they were a **Notifications** tab under **Profile > Preferences** (from 7.3.0).

Turn on **Desktop notifications** for this browser, then pick what raises one. The choices show under the switch once it is on, and wait for **Save**.

### What raises one

- **Jobs end**: a job ends, however it ended; scheduled jobs have their own choice.
- **Jobs fail**: a job fails, is aborted or rejected, or ends with a warning.
- **Jobs waiting for approval**: a job stops for an approval.
- **Scheduled jobs start**: a schedule or Run later launches a job.
- **Scheduled jobs end**: a job a schedule or Run later launched ends.

Each choice is **Off**, yours, or anyone's:

- **My jobs**: the jobs you launched. **Jobs end** is on for them by default.
- **Mine to approve**: the jobs you may approve, the default for approvals.
- **My schedules**: the jobs you planned with Run later.
- **Anyone's jobs**, **Anyone's schedules** and **Anyone's**: every user's, recurring schedules included.

A job that matches several choices notifies once. A click on a notification opens that job; a click on an approval opens the jobs waiting for approval.

### Before you start

- Your role must let you see jobs (`showJobs`).
- The **Anyone's** choices need a role that sees every job (`showAllJobLogs` or `manageAllJobs`).
- The browser asks for permission the first time; allow it.
- The choices are kept in this browser; a choice made before 7.12.0 carries over.
- If the browser blocks the site, the switch stays off and says how to allow it.
- The site must be on `https`: plain `http` cannot show notifications.

### Approve and Reject on the notification

- Chrome and Edge show **Approve** and **Reject** buttons on an approval notification.
- Firefox and Safari show the notification without them.
- A site with a self-signed certificate shows no buttons either.

### When they come

- Only while an AnsibleForms tab is open, even in the background.
- Once, however many tabs are open.
- Not for the steps of a multistep job, only for the job itself.
- Not for the job you are looking at.
- An approval notification closes by itself once the job no longer waits for your vote (from 7.12.0).
