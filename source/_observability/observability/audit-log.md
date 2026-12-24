---
layout: default
title: Audit log
nav_order: 6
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

Each entry has its time, the actor (a user, or the application itself for its own tasks), the client IP address, the action, its target and its outcome: `success`, `failure` or `denied`. The page filters on the actor, the action, the outcome and, from 7.7.0, a year, month or day, and **Download** saves the entries as a CSV file. Users with the `showSettings` or the `showAuditLog` role option can open it.

The IP address is the one AnsibleForms sees, which is the proxy's when it runs behind one. Set [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) to the number or the addresses of your proxies, and AnsibleForms records the client address the proxy reports in `X-Forwarded-For` instead; see [Reverse proxy](../production/reverse-proxy.html).

---

## Keeping it outside the instance

To keep the audit trail outside the instance, for a SIEM, add a syslog server that receives the audit entries (see [Syslog](../production/logs.html#syslog)). Each entry is sent as it happens, as one line `audit {...}` with the entry as JSON, whatever the server's level. The syslog copy is not removed by the [retention](../production/logs.html#retention), nor replaced by a restore of the database.
