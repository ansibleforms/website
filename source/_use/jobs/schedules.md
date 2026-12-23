---
layout: default
title: Schedules
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
---

# Schedules
{: .no_toc }

Run a form later, on a cron or a rrule, and manage every schedule
{: .fs-6 .fw-300 }

---

For everyone who wants a form to run without being there: what a schedule is, and who may make one.

---

## What a schedule is

A schedule runs a form on its own, with the values it was made with: once at a set time, or again and again. Each run is an ordinary [job](./), with its own status and output.

You make one from a form, with the arrow beside **Submit**, or under **Jobs > Scheduled**. What you may do depends on your [role options](../repositories/role-options.html):

| Role option | What it allows |
|---|---|
| `allowPlannedJobs` | **Run later**: plan a run of a form for yourself, once |
| `allowScheduledJobs` | Make, see and change every schedule, one-time and recurring: an admin-level option (see [the warning](schedules/creating.html#the-form-actions)) |

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Scheduling a form](schedules/creating.html) | Run a form later, or again and again, from the form itself |
| [The schedules page](schedules/list.html) | Every schedule in one list, and the page of each |
| [Timing and end](schedules/timing.html) | On a cron, on a recurrence rule or once, and when it stops |
| [How a schedule runs](schedules/running.html) | The queue, the user a run runs as, and the job it makes |
| [Planned runs](schedules/planned-runs.html) | What Run later does: one run of a form, as the user who planned it |
| [In git and the API](schedules/as-code.html) | Schedules kept in a git repository, and their fields in the API |
