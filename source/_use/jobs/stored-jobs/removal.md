---
layout: default
title: When it is removed
parent: Stored jobs
nav_order: 4
---

# When it is removed
{: .no_toc }

On a date, after days without use, or never
{: .fs-6 .fw-300 }

---

For users who store jobs, and for the admin who sets a limit for all of them.

Each stored job says when it is removed: never, on a date, or once it has gone unused for some days.

| Choice | What it does |
|---|---|
| **Never** | Keeps it until someone deletes it. Not offered while `STORED_JOB_UNUSED_DAYS` is set |
| **On a date** | Removes it on that date |
| **When unused for N days** | Removes it once no job was launched from it for that many days |

An admin can set [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Settings > System > General**, **Retention** tab). It then removes every stored job left unused for that many days, a stored job's own days can only be fewer, the Store dialog starts at them, and one removed on a date is still removed once unused that long. The days count from the last use or, for a stored job never used, from when it was stored. Its default, 0, never removes one for being unused.

The **Remove unused stored jobs** [system task](../system-tasks.html) removes them, every day at 04:00 by default (in `LOG_TZ`), whichever of their date and their days comes first.
