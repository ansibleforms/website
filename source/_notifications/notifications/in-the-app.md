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

Desktop notifications pop up on your computer, outside the browser, so you hear about your jobs while you work elsewhere. You turn them on for this browser under **Profile > Preferences**, on the **Notifications** tab (from 7.3.0).

### What raises one

- **A job you launched ends**: the form, how it went, and how long it took.
- **A job waits for your approval**: the form, the job number and who launched it.

A click on the first opens that job; a click on the second opens the jobs waiting for approval.

### Before you start

- Your role must let you see jobs (`showJobs`).
- The browser asks for permission the first time; allow it.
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
