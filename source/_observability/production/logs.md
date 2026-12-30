---
layout: default
title: Server log
nav_order: 10
---

# Server log
{: .no_toc }

Log files, syslog, and how long jobs and audit entries are kept
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Log files

AnsibleForms writes two daily-rotated logs to [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), compresses older days and keeps them for [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (90 by default since 7.6.0, 30 before; `0` keeps every file; a change on the settings page applies at once):

* `ansibleforms.<date>.log` : everything at [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) and above
* `ansibleforms.errors.<date>.log` : errors only

The console, read with `docker logs` or `kubectl logs`, follows `LOG_LEVEL` too from 7.14.0; up to 7.13 it had a level of its own, `LOG_CONSOLE_LEVEL`. The default, `notice`, is right for production; use `info` or `debug` only while troubleshooting, and leave [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) off. The level can be changed on the settings pages without a restart.

From 7.14.0 what still works but is removed in a later version, such as an old setting or variable, is logged with a level of its own, `deprecated`, instead of `warning`. Every `LOG_LEVEL` that keeps warnings keeps it. A variable that AnsibleForms no longer reads, such as `LOG_CONSOLE_LEVEL`, is named there at start while it is still set.

---

## The Server log page

The page, under **Observability > Logs**, shows the log to users with the `showLogs` role option. From 7.14.0 it is a table of every line of the [period](../observability/#the-period) picked beside the title, today when it opens, the newest first. Its cards compare the period with the one before:

| Card | What it counts |
|---|---|
| **Entries** | Every line of the period |
| **Errors** | The lines of level `error` and the more severe ones |
| **Warnings** | The lines of level `warning` |
| **Deprecated** | The lines of level `deprecated` |

The chart shows the same by day, and a click on a day shows only that day. The table is read again every 2 seconds while today is in it. New lines wait while you read older ones, and **New lines** brings you to them.

The search finds a text in the time, the level or the message, in any case. A part of a request's id gives all the lines of that request. A click on the header of **Time** filters on a first and a last day, which then replace the period, and the one of **Level** on the levels.

**Columns** hides columns, and **Export CSV** saves every line the search and the filters keep, not only the page shown. The times are in the time zone of your [preferences](../profile/preferences.html), but the days and hours of the period and the chart are those of the log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Up to 7.13 the page showed one day at a time as text, its last `LOG_VIEW_LINES` lines, with a search by regular expression and a **Download** of the whole day. A script still gets the file of a day from `/api/v2/log/download?date=2026-12-24`, today's without a date.

---

## JSON lines

For a log collector such as Loki, ELK or Splunk, set [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) to `json`. Every line, on the console and in the files, is then one JSON object instead of `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Field | Content |
|-------|---------|
| `time` | The time, in ISO 8601 UTC |
| `level` | The log level, `deprecated` included (from 7.14.0) |
| `message` | The message |
| `requestId` | The request the line belongs to, when it was written while serving one |
| `traceId` | The [trace](tracing.html) of the job the line belongs to, on the lines of a traced job's launch (from 7.13.0) |
| `role` | The role of the process, [`AF_ROLE`](scaling.html), or `all` when it is not set |
| `host` | The host name of the machine or container the process runs in |

Every request gets an id: the `X-Request-Id` header a reverse proxy sent, or a new one. It is returned in the response's `X-Request-Id` header and carried by every line written while the request is served (as `[req <id>]` in text lines), so a request can be followed through the log and matched with the proxy's. A change on the settings page applies at once.

---

## Syslog

Syslog servers are managed under **Settings > Connections > Syslog**, so a syslog server or SIEM gets the log as it is written. You can add several servers, and each one has its own settings:

| Setting | What it does |
|---------|--------------|
| Enabled | Only enabled servers get anything, so a server can be paused without deleting it; **Enable** and **Disable** in its row menu switch it too |
| Protocol | `udp4` (default), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` or `unix-connect` |
| Host and port | The server to send to, port `514` by default; a `unix` protocol takes a socket path instead |
| Receives | The server log, the audit entries, or both (the default for a new server) |
| Level | The lowest level of the server log it gets, `info` by default; audit entries are always sent. A `deprecated` line is sent as a warning |
| Format | `BSD` (RFC 3164, the default) or `RFC 5424` |
| App name | The name the lines carry, `AnsibleForms` by default |
| Source host | The host name the lines carry, `localhost` by default |

A change applies on every node without a restart, and the server's page has a **Send test message** button that sends it a test message. A server that cannot be reached never stops the application: the error is written to the console.

From 7.3.0 the syslog servers need the full settings rights, the [`showSettings`](../repositories/role-options.html) role option: access to the connections settings alone is not enough, as a syslog server receives the server log and the audit entries.

The `LOG_SYSLOG_*` variables of earlier versions are deprecated since 7. The first start that finds [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) set imports them once as the server `syslog`, receiving the server log as before, and ignores them from then on. Remove them from the environment after that first start, and manage the server on the settings page.

---

## Retention

Two daily tasks with a setting keep the database from growing without limit:

| Variable | Default | Runs at | Removes |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Audit entries older than this |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Finished jobs older than this, with their output |

`0` keeps everything for both. Two more daily tasks tidy up: at 3:00 the stored refresh tokens older than 30 days, the expired token revocations and the expired API tokens are removed, and at 4:00 the [stored jobs](../jobs/stored-jobs.html) whose expiry has passed, or that nobody used for [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (from 7.7.0, `0` by default: never). The times are in the timezone of [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), and the worker runs them.

These are the default times. Since 7.8.0 each of these tasks is a [system task](../jobs/system-tasks.html) under **Jobs > System**, where an admin changes when it runs, turns it off (from 7.9.0) and sees every run with its result.

Job output is usually the fastest growing table: the **Status** page reports its size and warns when it passes 1 GB with no retention set. Running jobs and jobs awaiting approval are never removed. Decide on a job retention that matches your audit requirements, and keep the audit trail at least as long.
