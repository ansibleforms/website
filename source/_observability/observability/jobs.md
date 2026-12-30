---
layout: default
title: Jobs
nav_order: 3
---

# Jobs
{: .no_toc }

The jobs scheduled, running and waiting now, and those that ended in a period
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The cards

From 7.14.0 this page shows the jobs of the [period](./#the-period) picked beside the title, today when it opens. In 7.13 they were on the [Summary](summary.html) page. Each card has a count and opens its tab:

| Card | What it counts |
|---|---|
| **Jobs scheduled for today** | The scheduled runs still to come today, one for each run; only for users who may see the schedules |
| **Running jobs** | The jobs running now |
| **Paused jobs** | The jobs paused now |
| **Jobs waiting for approval** | The jobs that wait for an approval now |
| **Successful jobs today** | The jobs that succeeded; **Successful jobs** for a longer period |
| **Failed jobs today** | The jobs that failed; **Failed jobs** for a longer period |

The first four are about now, so they are greyed out for **Last week** and **Last month**. A job that ended with a warning is on neither of the last two: the [Summary](summary.html) counts it under what needs attention.

---

## The tables

The page opens on the first tab that has something. A click on a row opens the job, or the schedule of a scheduled run. The search looks in all the tabs at once, and each tab then counts the rows it finds.

A table shows as many rows as fit in the window, the newest jobs first. Every job, with its filters and its actions, is under [**Jobs**](../jobs/) in the header. The page refreshes every 30 seconds, and at once when a job changes; a period that is over is read once.
