---
layout: default
title: Summary
nav_order: 2
---

# Summary
{: .no_toc }

What needs attention, the jobs of a period and the system at a glance
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What needs attention

These lines show at the top of the page, only while there is something to look at. A click on one opens its page, and the × closes them until you open the page again:

| Line | Shows when |
|---|---|
| **Jobs ended today that need attention** | A job of the period ended with a warning |
| **Runners waiting for approval** | A runner or a builder asked to join |
| **Not connected** | A runner or a builder that is turned on is not connected |
| **Repository with a failed pull** | The last pull of a repository failed |
| **Repository with a failed push** | The last push of a repository failed |
| **Disk almost full** | The disk of the data folder is 85% full or more |
| **Checks with a warning** | A check of the [Status](status.html) page is amber; a red one gets a line of its own |

---

## The jobs

From 7.14.0 the page shows the [period](./#the-period) picked beside the title, today when it opens. Its cards count the jobs scheduled, running, paused and waiting for approval now, and those that succeeded and failed in the period. A click on a card opens its tab on the [Jobs](jobs.html) page. In 7.13 the page listed the jobs of today itself.

Under the cards are the runs of the period, as a chart by how they ended, with their number, the success rate and the failed ones. A click on a day of the chart shows only that day, in the cards and the latest failures too. The title leads to [Form runs](insights.html#form-runs), for the same period.

---

## The system

Four cards show how the instance is doing now, whatever the period. Each one opens its page:

| Card | What it shows |
|---|---|
| **Runners** | How many are connected out of those turned on, with the jobs they run and those waiting for one |
| **Compute** | The CPU in use |
| **Memory** | The memory in use |
| **Storage** | How full the disk of the data folder is |

---

## The latest failures

The last five jobs that failed in the period, each with the host it failed on and the reason. A click on one opens the job, and the title leads to [Host failures](insights.html#host-failures).

---

## How fresh it is

The page reads the jobs every 30 seconds, and at once when a job, a runner or a repository changes. The chart follows every minute at most. The checks of the **Status** page ask other systems, so they run less often: when the page opens, every 5 minutes after that, and with **Refresh**.
