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

From 7.13.0 **Observability** in the header opens the pages that show how the instance is doing and what happened on it. Nothing is configured there: that stays under **Settings**. Each page needs a [role option](../repositories/role-options.html):

| Page | What it shows | Role option |
|---|---|---|
| [**Summary**](summary.html) | What runs now, how today went and what needs attention | `showObservability` |
| [**Topology**](topology.html) | The controller nodes, the runners and the builders, and how each one is connected | `showObservability` |
| [**Resources**](resources.html) | The CPU, memory and disk the server uses | `showObservability` |
| [**Status**](status.html) | The health of the instance and of the systems it depends on | `showObservability` |
| [**Audit log**](audit-log.html) | Who changed what, and whether it was allowed | `showAuditLog` |
| [**Server log**](../production/logs.html) | The server's own log, for troubleshooting | `showLogs` |

`showSettings` opens all of them except **Server log**, which always needs `showLogs`. Before 7.13.0 **Status**, **Audit log** and **Server log** were under **Settings**.

---

## For other tools

A monitoring system, a tracing tool or a SIEM gets its data without these pages:

| Page | What it shows |
|---|---|
| [Monitoring](../production/monitoring.html) | Health probes and Prometheus metrics |
| [Tracing](../production/tracing.html) | An OpenTelemetry trace of each job |
| [Syslog](../production/logs.html#syslog) | The server log and the audit entries, sent as they are written |
