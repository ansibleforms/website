---
layout: default
title: How a schedule runs
parent: Schedules
nav_order: 4
---

# How a schedule runs
{: .no_toc }

The queue, the user a run runs as, and the job it makes
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators and playbook authors: what happens when a schedule is due.

---

## When it is due
{: #how-a-schedule-runs }

When a schedule is due, it is queued, and the server starts queued schedules one at a time, checking the queue every 10 seconds.

- **Recurring** schedules skip a run while the previous one is still queued or being launched. The job itself is not waited for: a job that takes longer than the time between two runs overlaps with the next one.
- **One-time** schedules run within a minute of their moment, then are deleted (or kept, turned off, when **Remove after it runs** is off), also when started with **Run now**.
- **Status** is `success` when the job was started and `failed` when it could not be. A `success` only says the job was launched: open the job to see how it ended.

A schedule created with `allowScheduledJobs` runs as the built-in user `Schedule Service` (type `schedule`) with the `admin` role. It can run any form, whatever the access of the person who created the schedule, and `ansibleforms_user` in its extravars describes that user. A [planned run](planned-runs.html) runs as the user who planned it instead.

The job also gets a `schedule` object, so a playbook knows a schedule started it:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Its `one_time_run` is the moment of a one-time schedule's run, `null` for a recurring one. It carries the schedule's other settings too, such as `enabled` and `repository`, and `run_at`: the same moment under its name from before 7.8.0 (deprecated, removed in 8).

---

## When the form changes

A schedule refers to its form by name and runs it as it is defined at the moment of each run.

- **The form is edited**: the next run uses the new definition (playbook, template, inventory) with the extravars stored in the schedule. The form is not rendered, so no field is recalculated; edit the extra vars of the schedule to match.
- **The form is renamed or removed**: the run fails, **Status** becomes `failed` and **Last launch**, hovered, says `Failed to launch: No such form '<name>'`. Edit the schedule and pick the right form, or delete it.

---

## Scheduled jobs in the job history

Every run of a schedule creates an ordinary job, listed on the [Jobs](../) page with `Schedule Service` as its user, or, for a planned run, with the user who planned it. A `Schedule Service` job does not belong to the person who created the schedule, so it is visible only to admins and to users with `showAllJobLogs`; a planned run's job is visible to its user too. The schedule's **Runs** tab lists the jobs it started, and its **Started job** links to the last one.
