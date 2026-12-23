---
layout: default
title: In the app
nav_order: 4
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
- **Builders waiting for approval**: [builders](../rte/builder/installing.html#joining-the-controller) that asked to join. It opens **Connections > Builders**.
- **Repositories with a failed pull**: [repositories](../repositories/adding.html#the-repositories-page) whose last pull failed. It opens **Connections > Repositories**.
- **Repositories with a failed push**: repositories whose last push failed. It opens **Connections > Repositories**.

For the paused jobs, an admin counts every user's, as does a role with `showAllJobLogs` or `manageAllJobs`; anyone else counts their own. For the approvals, an admin counts every waiting job, anyone else those they may approve, also for a user they stand in for; a job you voted on already no longer counts. A multistep job counts once, not each of its steps. The job rows show to users who see the Jobs page; the runner, builder and repository rows to roles with `showSettings` or `showConnectionsSettings`. A label follows its count, **Job paused** for one and **Jobs paused** for more.

A row leaves the menu by itself once its cause is handled: the job resumed or aborted, the runner approved, the next pull worked. The counts follow live, without a reload. With nothing waiting, the bell shows no count and its menu says **Nothing pending**.

Up to 7.10, the bell counted only the jobs and runners waiting for approval.

---

## Desktop notifications

Desktop notifications pop up on your computer, outside the browser, so you hear about your jobs while you work elsewhere: when one ends or fails, when a schedule starts one, or when one waits for your approval.

Each user turns them on for their own browser under **Profile > Notifications**: see [Notifications](../profile/notifications.html) in Your profile.
