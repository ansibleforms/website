---
layout: default
title: Planned runs
parent: Schedules
nav_order: 5
---

# Planned runs
{: .no_toc }

What Run later does: one run of a form, as the user who planned it
{: .fs-6 .fw-300 }

---

For administrators: the runs users plan for themselves, and how they are checked.

**Run later (one-time)** creates a planned run: a one-time schedule tied to the user who picked it. From 7.2.0 this holds for every user, an admin or one with `allowScheduledJobs` included.

- **When it is planned**, the server checks that the user may run the form (its `roles`), and verbose mode needs `allowVerboseMode`. A planned run is always one-time; a cron expression or a rrule is refused. From 7.13.0 [check mode](../actions.html#check-mode) needs `allowCheckMode`.
- **Under launch validation `enforce`**, the field values are checked when it is planned, so a run that would be refused is refused while the user is still looking.
- **When it runs**, the job runs as that user, owned by them, through the same checks as a launch from the browser: the form's roles as they are then, the reserved extravars stripped, and launch validation. `ansibleforms_user` describes them.

A planner without `allowScheduledJobs` does not see **Jobs > Scheduled**; the job appears in their own job history. A planned run is always removed after its run.
