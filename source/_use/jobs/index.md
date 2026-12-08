---
layout: default
title: Jobs
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
---

# Jobs
{: .no_toc }

Follow, abort, relaunch, approve and delete the jobs your forms start
{: .fs-6 .fw-300 }

---

For everyone who launches forms: what a job is, where to find it, and who can see it.

---

## What a job is

A job is one run of a form: AnsibleForms records it with its status, extravars and output as soon as the form is submitted. Each job keeps:

* the **form** it ran and the **user** who launched it (with the user type, such as `local` or `ldap`);
* its **job type** and **status**, and its **start time** and **end time**;
* its **output**, the extravars and credentials it ran with, and the field values entered in the form.

A multistep form creates one job for the form and one job per step. The steps are linked to the main job and are listed under it.

The same jobs can be launched, followed and managed through the [REST API](../api/jobs.html).

---

## The Jobs page

The **Jobs** link in the header opens the list of every job, newest first (`/jobs/all`). The page and its link are shown to users whose role sets the `showJobs` [role option](../repositories/roles.html#role-options).

![The jobs list](../assets/screenshots/job-log.jpg)

The left menu sorts the jobs in time, with the number of jobs in each entry; a status entry filters the list on that status:

| Section | Menu entry | Shows |
|---|---|---|
| **Past** | **Succeeded** | Jobs with status `success` |
| | **Failed** | Jobs with status `failed` |
| | **Aborted** | Jobs with status `aborted` |
| | **Rejected** | Jobs with status `rejected` |
| | **Abandoned** | Jobs with status `abandoned` |
| **Present** | **Running** | Jobs with status `running` |
| | **Paused** | Jobs with status `paused`, from 7.10.0 (see [Pausing jobs](pausing.html)) |
| | **Waiting for approval** | Jobs with status `approve`; the count turns orange when one is waiting |
| **Future** | **Scheduled** | The [Schedules](schedules.html) page (role option `allowScheduledJobs`) |
| | **Stored** | The [Stored jobs](stored-jobs.html) page (role option `allowStoredJobs`) |
| | **System** | The [System tasks](system-tasks.html) page, from 7.8.0 (role option `showSettings`, admins) |

The menu has no entry for every job: the header's **Jobs** link shows them all, `warning` jobs included.

Above the table, on the title line:

* the **search box** keeps the jobs whose shown columns hold the text (case-insensitive), or one of whose steps has it as its id or target;
* **Delete** (with the number of jobs ticked) deletes the jobs ticked in the first column together;
* **Columns** shows or hides the columns `id`, `form`, `job type`, `status`, `start time`, `end time`, `duration` and `user`; a running job's duration counts up;
* **Refresh** reloads the list.

The list loads the newest jobs, as many as the [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) setting says (**Settings > System > General**, **Jobs** tab, `1000` by default); its pages, search and filters cover those jobs.

Each column can be sorted and has its own filter field. A multistep job has an arrow just before its `form` that expands its steps; a click on the rest of a row opens the job.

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

## Who sees which jobs

The jobs a user sees depend on their roles:

| User | Sees |
|---|---|
| Admin (`admin` role) | Every job |
| Role option `showAllJobLogs` | Every job |
| Role option `manageAllJobs` (from 7.3.0) | Every job, and may abort, delete and relaunch it |
| Any other user | Their own jobs, and the jobs waiting for an approval that names one of their roles |

Up to 7.2, every user could open any job waiting for approval, its extravars and output included; from 7.3.0 only its owner and its approvers can. Seeing a job does not grant every action on it: aborting, deleting and relaunching another user's job takes an admin or `manageAllJobs`, and `showAllJobLogs` only shows the jobs. Deleting also needs `allowJobDeletion` and relaunching `allowJobRelaunch`.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Statuses and types](statuses.html) | Every status a job can have, and the kinds of job |
| [Following a job](following.html) | Live output, extravars, filters and downloads |
| [Job actions](actions.html) | Launch, abort, relaunch, approve or reject, and delete a job |
| [Pausing jobs](pausing.html) | Hold a running job between two steps, and let it go on later |
| [Schedules](schedules.html) | Run a form later, on a cron or a rrule, and manage every schedule |
| [Stored jobs](stored-jobs.html) | Keep the data of a form to load it again later |
| [Cleanup](cleanup.html) | Jobs cut off by a restart, and how long finished jobs are kept |
| [System tasks](system-tasks.html) | The maintenance tasks AnsibleForms runs on its own, and when they run |
