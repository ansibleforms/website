---
layout: default
title: The schedules page
parent: Schedules
nav_order: 2
---

# The schedules page
{: .no_toc }

Every schedule in one list, and the page of each
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For users with `allowScheduledJobs`: find, change, run and turn off the schedules.

---

## The schedules list

**Jobs > Scheduled** lists every schedule and needs `allowScheduledJobs`; a row opens the schedule's own page.

| Column | Shows |
|---|---|
| **Enabled** | Whether the schedule runs on its own timing |
| **Name** and **Form** | The schedule, and the form it runs |
| **Schedule** | Its timing in plain language, such as *At 02:00 AM*; hover it to see the cron or the rule itself |
| **Last Run** | When it last ran |
| **Next Run** | When it runs next, a dash when it has no run ahead |
| **Status** | Its last launch: whether it started a job, or **Starting…** while it launches one |

The **Schedule** column says a one-time schedule as **One time run**. A rrule that plain language cannot describe is shown as it is. Each row's menu offers:

| Action | What it does |
|---|---|
| **Edit** | Opens the schedule's page |
| **Run now** | Runs the schedule now, without waiting for its timing |
| **Enable** or **Disable** | Turns the schedule on or off, whichever applies, as its **Enabled** column shows |
| **Delete** | Removes the schedule; it stops running at once |

**New schedule** creates one from scratch, in three steps: **Details** (its **Name**, **Description** and **Form**), **Schedule** (its timing and its end) and **Extra vars**. **Extra vars** is YAML with no form to fill it in, so add the values the playbook needs yourself, as a dictionary (key: value pairs).

---

## A schedule's page

A schedule's page holds the steps of its dialog as tabs, with **Run now**, **Delete** and **Save** at the top right.

| Tab | What it holds |
|---|---|
| **Details** | **Name**, **Description**, **Form**, then **Last launch**, **Started job**, **Last run**, **Next run** and **Enabled** |
| **Schedule** | How it is timed (see [Timing a schedule](timing.html#timing-a-schedule)) and how it ends (see [The end of a schedule](timing.html#the-end-of-a-schedule)) |
| **Extra vars** | The YAML the job gets; for a schedule kept in git, the prompts of its file too |
| **Runs** | The jobs it started, the latest first; a row opens the job |

**Last launch** says how its last launch went, as a status: a failed one says why when hovered. **Started job** links to the job it started, so you can open it and see how it ended. The **Runs** tab lists the jobs you may see, with who they ran as, their start, end, duration and status; its count is in the tab's title.

The **Enabled** switch pauses a schedule without deleting it, and is saved with **Save**, as every field of the page. A schedule turned off stays listed with its settings, but does not run on its own: a recurring one skips its runs, and a one-time one waits past its moment until it is turned on again. **Run now** still runs it on demand. A new schedule is on.
