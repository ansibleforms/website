---
layout: default
title: In git and the API
parent: Schedules
nav_order: 6
---

# In git and the API
{: .no_toc }

Schedules kept in a git repository, and their fields in the API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators and scripts: schedules from outside the app.

---

## Schedules in a git repository

Since 7.8.0 schedules can also be kept in a git repository, as entries of a `controller_schedules:` list in its YAML files. One repository at most has the **Schedules** usage: its entries are read into **Jobs > Scheduled** on every pull, timed by a `cron`, a `rrule` or a `one_time_run`, and a schedule made or changed in the app is written back to its file, waiting for the repository's push. Its end only ever turns such a schedule off, and deleting it in the app removes its entry from the file too. See [Git repositories](../../repositories/).

---

## In the API

Since 7.8.0 a schedule of the API has three timing fields, exactly one of them set: `cron`, `rrule` or `one_time_run`.

| Field | Holds |
|---|---|
| `cron` | A cron expression |
| `rrule` | A recurrence rule, on one line |
| `one_time_run` | The moment of its one run, an ISO 8601 time with its offset or `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Its end: `never`, `date` or `count`, its date, its number of runs, and `disable` or `remove` |
| `remove_after_run` | A one-time schedule: `false` keeps it, turned off, after its run |

{: .warning }
> The pair the API took before 7.8.0, `one_time_run: true` with `run_at`, is deprecated since 7.8.0 and removed in 8. It is still read as `one_time_run` at that moment, with a warning in the server log; `one_time_run: false` with a cron is read as that cron.
