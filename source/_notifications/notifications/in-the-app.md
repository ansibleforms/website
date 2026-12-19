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

From 7.12.0 the bell in the header gathers what waits for you, with a red count of the total.

A click always opens its menu, which lists only the rows with something waiting, each with an orange count, in this order:

| Row | Counts | Shown to | A click opens |
|---|---|---|---|
| **Jobs paused** | The paused jobs you see under **Paused**: all of them for an admin or a role with `showAllJobLogs` or `manageAllJobs`, else your own. A multistep job counts once, not its steps | Users who see the Jobs page | **Jobs > Paused** |
| **Jobs waiting for approval** | The jobs waiting for an approval one of your roles may give, all of them for an admin | Users who see the Jobs page | **Jobs > Waiting for approval** |
| **Runners waiting for approval** | The [runners that asked to join](../runners/list.html#approving-a-runner) | Roles with `showSettings` or `showConnectionsSettings` | **Connections > Runners** |
| **Builders waiting for approval** | The [builders that asked to join](../rte/builder.html#joining-the-controller) | The same | **Connections > Builders** |
| **Repositories with a failed pull** | The [repositories](../repositories/adding.html#the-repositories-page) whose last pull failed | The same | **Connections > Repositories** |
| **Repositories with a failed push** | The repositories whose last push failed | The same | **Connections > Repositories** |

A row's label follows its count: **Job paused** for one, **Jobs paused** for more, and so on for every row.

A row leaves the menu on its own once its cause is handled: the job resumed or aborted, the job, runner or builder approved or rejected, the next pull or push succeeded. The counts follow live, without a reload.

With nothing waiting, the bell shows no count, and its menu shows a single grey line with a check, **Nothing pending**.

Up to 7.11, the bell counted only the jobs and runners waiting for approval, and opened their list when only one kind waited.

---

## Desktop notifications

Desktop notifications are turned on in **Profile > Preferences**.

From 7.3.0 the **Notifications** tab turns on desktop notifications in this browser, for users whose role sets `showJobs`.

The browser asks for its permission the first time. When it blocks notifications for the site, the switch stays off and says how to allow them, and a site on plain `http` cannot show them at all. Once on, a notification comes:

| When | It says | A click on it |
|---|---|---|
| A job you launched ends | The form and its outcome, such as *Patch Linux servers: Succeeded*, with the job number and duration | Brings the tab to the front on that job |
| A job waits for your approval | The form, the job number and who launched it, with **Approve** and **Reject** buttons | Opens the jobs waiting for approval |

The **Approve** and **Reject** buttons show in Chrome and Edge; Firefox and Safari show the notification without them, and so does a site with a self-signed certificate, as the buttons need a service worker. Notifications come only while an AnsibleForms tab is open, even in the background: nothing is sent once every tab is closed. Each one shows once, however many tabs are open, and the steps of a multistep job and the job you are looking at stay quiet.
