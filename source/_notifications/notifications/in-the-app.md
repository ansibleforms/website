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

Desktop notifications pop up on your computer, outside the browser window, so you hear about your jobs while you work in another tab or another program. From 7.3.0 you turn them on for this browser on the **Notifications** tab of **Profile > Preferences**, if your role lets you see jobs (`showJobs`).

The browser asks for its permission the first time. When it blocks notifications for the site, the switch stays off and says how to allow them; a site on plain `http` cannot show them at all.

Once they are on, two things raise one:

- **A job you launched ends.** It says the form and how it went, such as *Patch Linux servers: Succeeded*, with the job number and how long it took. A click brings the tab to the front on that job.
- **A job waits for your approval.** It says the form, the job number and who launched it, with **Approve** and **Reject** buttons. A click opens the jobs waiting for approval.

The **Approve** and **Reject** buttons show in Chrome and Edge. Firefox and Safari show the notification without them, and so does a site with a self-signed certificate, because the buttons need a service worker.

Notifications come only while an AnsibleForms tab is open, even in the background; nothing arrives once every tab is closed. Each shows once, however many tabs are open, and the steps of a multistep job and the job you are looking at stay quiet.
