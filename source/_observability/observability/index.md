---
layout: default
title: The Observability pages
nav_order: 1
permalink: /observability/
---

# The Observability pages
{: .no_toc }

How the instance is doing now, and what happened on it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The pages

From 7.13.0 **Observability** in the header opens the pages that show how the instance is doing and what happened on it. Nothing is configured there: that stays under **Settings**. From 7.14.0 they are in five groups:

| Group | Page | What it shows |
|---|---|---|
| **Overview** | [**Summary**](summary.html) | What needs attention, the jobs of a period and the system at a glance |
| | [**Jobs**](jobs.html) | The jobs scheduled, running and waiting now, and those that ended in a period |
| | [**Topology**](topology.html) | The controller nodes, the runners and the builders, and how each one is connected |
| | [**Status**](status.html) | The health of the instance and of the systems it depends on |
| **Insights** | [**Form runs**](insights.html#form-runs) | How often each form runs, how many runs succeed and how long they take |
| | [**Host changes**](insights.html#host-changes) | What the jobs changed on each host |
| | [**Host failures**](insights.html#host-failures) | What failed on each host, and why |
| | [**Approvals**](insights.html#approvals) | How each approval ended, who decided it and how long its job waited |
| **Resources** | [**Compute**](resources.html#compute) | The CPU the server uses |
| | [**Memory**](resources.html#memory) | The memory the server uses |
| | [**Network**](resources.html#network) | The HTTP requests the server gets and makes |
| | [**Storage**](resources.html#storage) | The disk space, and the size of each persistent folder |
| **Connections** | [**Repositories**](connections.html#repositories) | The pulls and pushes, and why some failed |
| | [**Runners**](connections.html#runners) | Whether the runners keep up with the jobs |
| | [**Builders**](connections.html#builders) | The same for the builders |
| | [**Notifications**](connections.html#notifications) | The notifications sent, those that were not, and why |
| **Logs** | [**Audit log**](audit-log.html) | Who changed what, and whether it was allowed |
| | [**Server log**](../production/logs.html#the-server-log-page) | The server's own log, for troubleshooting |

In 7.13 there were **Summary**, **Topology**, **Resources** (one page), **Status** and the two logs. Before 7.13.0 **Status**, **Audit log** and **Server log** were under **Settings**.

---

## Who sees them

Each page needs a [role option](../repositories/role-options.html):

| Role option | What it opens |
|---|---|
| `showObservability` | Every page but the two logs |
| `showAuditLog` | **Audit log** |
| `showLogs` | **Server log** |

`showSettings` opens all of them except **Server log**, which always needs `showLogs`. A user who may not see the jobs of every user (`showAllJobLogs`) sees only their own jobs, and those waiting for an approval they may give, on **Summary**, **Jobs**, the Insights pages and **Notifications**.

---

## The period

From 7.14.0 a dropdown beside the title picks the days a page shows. **Topology** and **Status** have none, as they show how things are now:

| Choice | What it covers |
|---|---|
| **Today** | Since midnight; a page opens on it |
| **This week**, **Last week** | A week starts on Monday |
| **This month**, **Last month** | A calendar month |
| **Last 90 days** | Every day kept, so the number follows how long that page's data is kept, 365 days at most |

The days are those of the time zone in your [preferences](../profile/preferences.html). Only **Server log** counts them in the time zone of the log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Cards, chart and table

The pages with a period are read the same way, except **Summary** and **Jobs**, which have a layout of their own:

* **The cards** hold the figures of the period, compared with the period before. A period that is not over is compared with the same part of the one before, so this week until now with last week until the same moment. A dash means that the period before is not fully kept.
* **The chart** has a bar for each day, or for each hour when the period is a single day. A click on a bar narrows the cards and the table to it. On **Compute**, **Memory**, **Network**, **Runners** and **Builders**, a click on a day also shows its hours, and **All days** goes back.
* **A row** of the Insights pages, **Repositories** and **Notifications** can be clicked too: the cards and the chart then show that row only.
* A second click on the same bar or row, a click beside it or Escape shows the whole period again.
* **The search** looks in every column, and a click on a column's header opens its [menu](../jobs/#the-jobs-page), to sort and filter.
* **Columns** hides and shows columns, and **Export CSV** saves the rows the search and the filters keep.

The Insights pages and **Notifications** read the last 1000 rows of the period at most, and say so when there are more: pick a shorter period for the others. **Form runs** has no such limit.

---

## How long the data is kept

What the pages show comes from different places, each with its own age limit:

| Pages | Kept for |
|---|---|
| **Summary**, **Jobs**, **Form runs**, **Host changes**, **Host failures** | As long as the jobs: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 days by default |
| **Approvals**, the Resources pages, the Connections pages | 90 days, recorded from 7.14.0 on |
| **Audit log** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 days by default |
| **Server log** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 days by default |

---

## Switching it off

From 7.14.0 the **Observability** switch under **Settings > Appearance > Links** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), on by default) hides the pages for everyone, admins too. It applies without a restart.

The two logs stay for whoever may read them, and the link in the header is then called **Logs**. While it is off, nothing is added to the history of the approvals, the resources and the connections. What was recorded before still goes after 90 days.

---

## For other tools

A monitoring system, a tracing tool or a SIEM gets its data without these pages:

| Page | What it shows |
|---|---|
| [Monitoring](../production/monitoring.html) | Health probes and Prometheus metrics |
| [Tracing](../production/tracing.html) | An OpenTelemetry trace of each job |
| [Syslog](../production/logs.html#syslog) | The server log and the audit entries, sent as they are written |
