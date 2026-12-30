---
layout: default
title: Audit log
nav_order: 9
---

# Audit log
{: .no_toc }

Who changed what, and whether it was allowed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Audit trail

The **Audit log** page (under **Observability > Logs**) records who changed what, which the log files do not answer well. It records:

* every change made through the API (`POST`, `PUT`, `PATCH`, `DELETE`), including attempts refused with 401 or 403
* sign-ins, with the username that was tried
* events of the application itself, such as nightly backups, removed backups, pruned jobs and config seed applies

Each entry has its time, the actor (a user, or the application itself for its own tasks), the client IP address, the action, its target and its outcome: `success`, `failure` or `denied`. The caret of a row shows its target and its details as they are stored. Entries cannot be changed or deleted from the page. Users with the `showSettings` or the `showAuditLog` role option can open it.

The IP address is the one AnsibleForms sees, which is the proxy's when it runs behind one. Set [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) to the number or the addresses of your proxies, and AnsibleForms records the client address the proxy reports in `X-Forwarded-For` instead; see [Reverse proxy](../production/reverse-proxy.html).

---

## Reading it

From 7.14.0 the page shows the entries of the [period](./#the-period) picked beside the title, today when it opens. Its cards compare the period with the one before:

| Card | What it shows |
|---|---|
| **Entries** | The entries of the period |
| **Users** | How many different users they are from |
| **Failure** | The actions that failed |
| **Denied** | The actions that were refused |

The chart shows the entries by outcome, and a click on a day shows only that day. The days and the times are in the time zone of your [preferences](../profile/preferences.html).

The search finds the entries that have each of its words in one of the columns. A click on a column's header sorts by it, or filters: **Time** on a first and a last day, which then replace the period, and **User**, **Action** and **Outcome** on a value.

**Columns** hides columns, and **Export CSV** saves every entry the search and the filters keep, not only the page shown. Up to 7.13 the filters were above the table, with a year, a month and a day instead of the period, and the button was called **Download**.

A script gets the same file from `/api/v2/audit/download`, and the counts of the cards and the chart, from 7.14.0, from `/api/v2/audit/summary`.

---

## Keeping it outside the instance

To keep the audit trail outside the instance, for a SIEM, add a syslog server that receives the audit entries (see [Syslog](../production/logs.html#syslog)). Each entry is sent as it happens, as one line `audit {...}` with the entry as JSON, whatever the server's level. The syslog copy is not removed by the [retention](../production/logs.html#retention), nor replaced by a restore of the database.
