---
layout: default
title: Summary
nav_order: 2
---

# Summary
{: .no_toc }

What runs now, how today went and what needs attention
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What needs attention

These lines show at the top of the page, only while there is something to look at. A click on one opens its page:

| Line | Shows when |
|---|---|
| **Jobs ended today that need attention** | A job of today ended with a warning |
| **Runners waiting for approval** | A runner or a builder asked to join |
| **Not connected** | A runner or a builder that is turned on is not connected |
| **Repository with a failed pull** | The last pull of a repository failed |
| **Repository with a failed push** | The last push of a repository failed |
| **Disk almost full** | The disk of the data folder is 85% full or more |
| **Checks with a warning** | A check of the [Status](status.html) page is amber; a red one gets a line of its own |

---

## Today's jobs

Each group below has a card with its count, and a click on the card opens its table:

* **Jobs scheduled for today**
* **Running jobs**
* **Paused jobs**
* **Jobs waiting for approval**
* **Successful jobs today**
* **Failed jobs today**

Today starts at midnight in your browser's timezone. The page shows the jobs you may see under **Jobs**, and the scheduled ones only when you may see the schedules. It refreshes every 30 seconds, and at once when a job, a runner or a repository changes. The checks of the **Status** page ask other systems, so they run less often: when the page opens, every 5 minutes after that, and with **Refresh**.
