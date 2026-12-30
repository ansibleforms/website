---
layout: default
title: Insights
nav_order: 6
---

# Insights
{: .no_toc }

What the last days came to: the runs, the changes, the failures and the approvals
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

From 7.14.0 the Insights pages add up the jobs of a period. The [period, the chart and the table](./#the-period) work the same on all of them.

---

## Form runs

How often each form runs, how many runs succeed and how long they take. A run is a job that ended; the steps of a multistep form or a workflow do not count on their own:

| Card | What it shows |
|---|---|
| **Runs** | The jobs that ended, however they did |
| **Success rate** | The share that succeeded, out of those that succeeded or failed. A job that ended with a warning counts as succeeded |
| **Failed runs** | The jobs that failed |
| **Average duration** | How long the successful runs took, without the time they were paused |
| **Average wait** | How long the jobs waited for a runner |

The chart shows the runs by how they ended: succeeded, failed, aborted, rejected or abandoned. The table has a row for each form, with the same figures, its longest run, how many users ran it, who ran it most and its last run.

The page covers every job still kept, also those from before 7.14.0. Only the wait is recorded from 7.14.0 on.

---

## Host changes

What the jobs changed on each host. The cards count the changes, and the hosts, the jobs and the forms they come from. A change is a task that Ansible reports as changed, and a job in [check mode](../jobs/actions.html#check-mode) has none.

The table has a row for each job and host: the tasks that changed something, the form, who launched it and who approved it. The caret of a row lists its tasks one by one, and the job's number opens the job. The page covers every job still kept.

---

## Host failures

What failed on each host, and why. The cards count the failures, and the hosts, the jobs and the forms they come from. The chart tells the failed tasks from the hosts that were **Unreachable**.

The table is that of **Host changes**, with the error of each task instead of the approvers. What a playbook ignores or rescues is no failure, and a job that failed before it reached a host is not here: find it on the [Jobs](jobs.html) page. The page covers every job still kept.

---

## Approvals

How each [approval](../forms/approval.html) ended. An approval with several stages counts once for each stage:

| Card | What it shows |
|---|---|
| **Approved** | The approvals somebody approved |
| **Rejected** | Those somebody rejected |
| **Timed out** | Those nobody decided in time, whether the job then went on or was rejected |
| **Average wait** | How long the jobs waited for the decision |

The table has a row for each one: the form, the approval, who decided it and on whose behalf, how long the job waited, the outcome and the comment. The job's number opens the job.

The history starts with 7.14.0 and is kept for 90 days. The upgrade fills it with the votes of the 90 days before, without the waiting times and without the approvals that timed out.
