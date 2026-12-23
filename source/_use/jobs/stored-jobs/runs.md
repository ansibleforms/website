---
layout: default
title: Last used and runs
parent: Stored jobs
nav_order: 3
---

# Last used and runs
{: .no_toc }

When a stored job was last used, and the jobs launched from it
{: .fs-6 .fw-300 }

---

For whoever keeps the list tidy: which stored jobs are still in use.

From 7.7.0 a stored job records when it was last used, and the jobs launched from it, so you can tell which ones are still in use.

These launches count as a use of a stored job:

| Launch | When it counts |
|---|---|
| The form opened from it (**Open in form**), or filled with **Load** | When the job is launched |
| **Run later** from that form | When the planned run fires, not when it is planned |
| A **relaunch** of a job launched from it | When the relaunch starts, with the same or changed values |
| The MCP `launch_job` or `plan_job` with it | As above |

The runs of a schedule never count, even of one made from a stored job: a schedule keeps its own copy of the values. A launch only counts when the user may see the stored job; one deleted or hidden since is skipped and the job still runs.

The job page names the stored job a job was launched from, with a link, when you may see it. The stored job page's **Runs** tab lists the jobs launched from it that you may see, with their status, start, end and duration.
