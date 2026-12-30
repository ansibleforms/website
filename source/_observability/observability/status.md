---
layout: default
title: Status
nav_order: 5
---

# Status
{: .no_toc }

The health of the instance and of the systems it depends on
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Checks

The **Status** page, under **Observability > Overview**, shows users with the `showSettings` or `showObservability` role option how the instance is doing. It only reads, so refreshing it never sends mail or launches a job. It has two tabs, and the number of problems shows on the **Checks** tab label.

Each check is green (healthy), amber (needs attention) or red (a problem), with its details on expanding the row:

| Check | What it looks at |
|-------|------------------|
| Database connection | The database answers |
| Database user | Amber when the user has rights on every database, like `root`, instead of `AnsibleForms.*` only |
| Database schema | Every table, column and index of this version exists, and which patch failed when not; amber when only an index is missing |
| Scheduler | A worker runs the system tasks, and none of them has stopped scheduling |
| Nodes | The processes on the database, amber when they run different versions |
| Jobs | Running jobs and jobs awaiting approval, amber when a job has run for more than 24 hours |
| Backup tooling | The dump command of [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) exists, and its version |
| Last backup | Amber when there is none or the newest is more than two days old, red when it has no usable dump |
| Designer lock | Who holds the designer lock, amber when it was held for more than 8 hours |
| Repositories | Red when a repository failed or has no working tree on disk |
| Config seed | The [config seed](../seed/) file is readable and parses, and its last reload worked |
| Secret stores | Every secret store answers, amber when the token of a HashiCorp Vault expires within 7 days |
| Runners | Every runner answers and can run jobs, amber when there is none or no default AnsibleForms runner |
| Server expressions | Amber when [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) is `legacy` |
| Secrets | Amber when `ENCRYPTION_SECRET` is the public default or `ACCESS_TOKEN_SECRET` is not set |
| LDAP | The servers of every enabled LDAP directory are reachable, without signing in to them. Amber when one of several does not answer or a TLS certificate expires within 14 days, red when it expired |
| Job storage | The size of the job tables, amber above 1 GB when no job retention is set |
| Writable folders | Every configured folder can be written to |
| Disk space | The disk holding the backups, amber from 85% used and red from 95% |

A repository, a secret store or a runner that is turned off is not checked, from 7.13.0: the details of its row name it.

---

## Information

Facts about the instance that have no verdict, the first things a support conversation asks for: the AnsibleForms version, the base URL, the database version and host, the configuration source, the config seed, the retention settings, the authentication methods, the server of the active [mail channel](../notification-channels.html), the log level and path, the uptime, the timezone, the Node.js version and the platform.

The page reads `/api/v2/health`, which needs a signed-in user with `showSettings` or `showObservability`. For a monitoring system, use the probes and the metrics of [Monitoring](../production/monitoring.html) instead.
