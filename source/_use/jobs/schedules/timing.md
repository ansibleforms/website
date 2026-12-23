---
layout: default
title: Timing and end
parent: Schedules
nav_order: 3
---

# Timing and end
{: .no_toc }

On a cron, on a recurrence rule or once, and when it stops
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For users with `allowScheduledJobs`: when a schedule runs, and when it ends.

---

## Timing a schedule

A schedule is timed one of three ways, chosen under **Timing** on its **Schedule** tab; the rrule is new in 7.8.0.

| Timing | Runs | See |
|---|---|---|
| **Cron** | Recurring, on a cron expression in the time zone of the server | [Cron expressions and time zone](#cron-expressions-and-time-zone) |
| **Recurrence rule (rrule)** | Recurring, on an iCal rule in its own time zone | [Recurrence rules](#recurrence-rules) |
| **One time run** | Once, at a date and time | [How a schedule runs](running.html#how-a-schedule-runs) |

Under a cron or a rrule, the editor shows the next three runs, and stops them at the schedule's end. Changing the timing keeps only the one chosen: a schedule switched from a cron to a rrule loses its cron.

---

## Cron expressions and time zone

A recurring schedule can take a standard 5-field cron expression: minute, hour, day of month, month and day of week.

| Expression | Runs |
|---|---|
| `*/15 * * * *` | Every 15 minutes |
| `0 2 * * *` | Every day at 02:00 |
| `30 7 * * 1-5` | Monday to Friday at 07:30 |
| `0 0 1 * *` | At midnight on the first day of every month |

The cron editor describes the expression in words, offers presets and previews the next runs. The server refuses an expression it cannot run, or one that can never occur. More examples, and the cron features the editor does not accept, are in the FAQ under [Which cron expressions can I use?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Cron schedules run in the server's time zone, set with [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (default `UTC`), not in the time zone of your profile or your browser. The cron editor previews the next runs in that same zone.

---

## Recurrence rules

Since 7.8.0 a recurring schedule can take an iCal recurrence rule (rrule) instead, which runs in a time zone of its own.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

The first runs every day at 02:00 in Brussels, the second every Monday at 06:00 UTC, the third on the last weekday of every month at 07:30 in New York. A rule is one line, its parts separated by spaces:

| Part | What it says |
|---|---|
| `DTSTART` | The first run, with a `TZID` (an IANA zone such as `Europe/Brussels`, or an offset such as `UTC+5` or `GMT-3`), or in UTC ending in `Z` |
| `RRULE` | When it repeats: `FREQ` with an `INTERVAL` of at least 1, and `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … as needed; one or more |
| `EXRULE` | Optional: a rule of runs to skip |

The server refuses a rule it cannot run, and says why:

- no `DTSTART`, more than one, or one without a time zone, and `EXDATE` or `RDATE`;
- a rule without `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` with a number (`5MO`), or `COUNT` together with `UNTIL`;
- `COUNT` above 999, a `BYxxx` number out of its range (`BYHOUR` 0 to 23, `BYSETPOS` 1 to 366 or -366 to -1 …), a `WKST` that is no weekday, a `DTSTART` or `UNTIL` that is no real date (`20300230`), or a part given twice in a rule;
- a rule that never fires: no run in the 50 years after its `DTSTART`, such as `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` from midnight, which only meets even hours.

The editor is a text box: a new rrule starts as every day at midnight in your browser's time zone. It says at once why a rule would be refused, else shows its next three runs in the rule's own time zone, or **This rrule has no run ahead.** when its `UNTIL` or `COUNT` is past. A time a daylight saving change skips runs when the clock reaches it (02:30 runs at 03:30 the night the clock goes from 02:00 to 03:00), as a cron does; a time the clock shows twice runs once, at the first.

---

## The end of a schedule

Since 7.8.0 a schedule timed by a cron or a rrule may end; under **Ends** on its **Schedule** tab, choose one option.

| Ends | The schedule ends |
|---|---|
| **Never** | Never: the default, and every schedule from before 7.8.0 |
| **On a date** | At the date and time picked: no run after it |
| **After** … **runs** | Once it has started that many jobs in all, the ones its **Runs** tab lists; the field says how many so far |

**When it ends**, it is turned off (**Disable it**, the default) or deleted (**Remove it**). The **End finished schedules** system task applies the ends every minute, and a schedule that reaches its number of runs ends right after its last one. A rrule's own `UNTIL` or `COUNT` still applies; the end comes on top of it.

A one-time schedule has no end: it ends with its run. Its **Remove after it runs** switch, on by default, deletes it after its run; turned off, the schedule is disabled after its run and kept with its outcome.
