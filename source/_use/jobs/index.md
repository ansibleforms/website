---
layout: default
title: Jobs
nav_order: 2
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
* its [**job type**](types.html) and [**status**](statuses.html), and its **start time** and **end time**;
* its **output**, the extravars and credentials it ran with, and the field values entered in the form.

A multistep form creates one job for the form and one job per step. The steps are linked to the main job and are listed under it.

The same jobs can be launched, followed and managed through the [REST API](../api/jobs.html).

---

## The Jobs page

The **Jobs** link in the header opens the list of every job, newest first (`/jobs/all`). The page and its link are shown to users whose role sets the `showJobs` [role option](../repositories/role-options.html).

![The jobs list](../assets/screenshots/job-log.jpg)

The left menu sorts the jobs in time, with the number of jobs in each entry; a status entry filters the list on that status:

| Section | Menu entry | Shows |
|---|---|---|
| **Past** | **Succeeded** | Jobs with status `success` |
| | **Needs attention** | Jobs with status `warning`, from 7.8.0 (see [A job that needs attention](statuses.html#a-job-that-needs-attention)) |
| | **Failed** | Jobs with status `failed` |
| | **Aborted** | Jobs with status `aborted` |
| | **Rejected** | Jobs with status `rejected` |
| | **Abandoned** | Jobs with status `abandoned` |
| **Present** | **Running** | Jobs with status `running` |
| | **Paused** | Jobs with status `paused`, from 7.10.0 (see [Pausing jobs](pausing.html)) |
| | **Waiting for approval** | Jobs with status `approve` |
| **Future** | **Scheduled** | The [Schedules](schedules.html) page (role option `allowScheduledJobs`) |
| | **Stored** | The [Stored jobs](stored-jobs.html) page (role option `allowStoredJobs`) |
| | **System** | The [System tasks](system-tasks.html) page, from 7.8.0 (role option `showSettings`, admins) |

The count of a **Present** entry turns orange while it has any job. The menu has no entry for every job: the header's **Jobs** link shows them all.

Above the table, on the title line:

* the **search box** keeps the jobs whose shown columns hold the text (case-insensitive), or one of whose steps has it as its id or target;
* **Select all** ticks every job of the list you may delete, and the paused ones you may resume or abort, on all pages, with the search and the filters applied, and **Clear selection** unticks them;
* **Delete** (with the number of jobs ticked) deletes the jobs ticked in the first column together;
* **Resume** and **Abort**, from 7.10.0, act on the paused jobs among the ticked ones;
* **Columns** shows or hides the columns **ID**, **Form**, **Job Type**, **Start Time**, **End Time**, **Duration**, **Status** and **Launched By**; a running job's duration counts up;
* **Refresh** reloads the list.

From 7.14.0 the list has every job kept, read from the server a page at a time: its search, its filters and its order cover them all, not only the page shown. The menu counts every job you may see, whatever is searched or filtered. Up to 7.13 the list, its search and the menu counts covered only the newest jobs, `1000` unless `JOBS_LIST_SIZE` said otherwise.

A click on a column's header sorts by it. From 7.14.0 it opens a menu under the header instead, which sorts the list both ways and filters it by that column:

* **text**: a search box, and a checkbox for each value the search and the other filters leave, with **Select all**;
* **numbers**: from and to, a duration in minutes;
* **dates**: from and to, each picked in a calendar.

A blue funnel in its header marks a filtered column, and **Clear filter** in its menu takes the filter off. The filters of several columns add up. The lists of the settings and of the record pages have the same menus, and so has the [audit log](../observability/audit-log.html).

A multistep job has an arrow just before its form that expands its steps; a click on the rest of a row opens the job, or its review when it waits for your approval.

---

## The bell

The bell in the header, and what it counts, is described under [In the app](../notifications/in-the-app.html#the-bell).

---

## Who sees which jobs

The jobs a user sees depend on their roles:

| User | Sees |
|---|---|
| Admin (`admin` role) | Every job |
| Role option `showAllJobLogs` | Every job |
| Role option `manageAllJobs` (from 7.3.0) | Every job, and may abort, delete and relaunch it; from 7.14.0 not abort one of a form with `abortable: false` |
| Any other user | Their own jobs, and the jobs waiting for an approval they may give: by their role and, from 7.12.0, by group, by user or as a [delegate](../profile/approvals/delegating.html) |

Up to 7.2, every user could open any job waiting for approval, its extravars and output included; from 7.3.0 only its owner and its approvers can. Seeing a job does not grant every action on it: aborting, deleting and relaunching another user's job takes an admin or `manageAllJobs`, and `showAllJobLogs` only shows the jobs. From 7.14.0 only an admin aborts the jobs of a form with `abortable: false`. Deleting also needs `allowJobDeletion` and relaunching `allowJobRelaunch`.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Job statuses](statuses.html) | Every status a job can have, and what you can do with a job in it |
| [Job types](types.html) | The kinds of job, and what each one runs |
| [Following a job](following.html) | Live output, extravars, filters and downloads |
| [Job actions](actions.html) | Launch, abort, relaunch, approve or reject, and delete a job |
| [Pausing jobs](pausing.html) | Hold a running job between two steps, and let it go on later |

Related pages:

| Page | What it covers |
|---|---|
| [Schedules](schedules.html) | Run a form later, on a cron or a rrule, and manage every schedule |
| [Stored jobs](stored-jobs.html) | Keep the data of a form to load it again later |
| [Cleanup](cleanup.html) | Jobs cut off by a restart, and how long finished jobs are kept |
| [System tasks](system-tasks.html) | The maintenance tasks AnsibleForms runs on its own, and when they run |
