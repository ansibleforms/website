---
layout: default
title: Running in production
nav_order: 1
permalink: /production/
---

# Running in production
{: .no_toc }

Publish, back up and monitor an instance that people depend on
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Before you go live

The defaults get an instance running quickly, but several of them are only meant for a first look. AnsibleForms logs a `[SECURITY]` warning at startup when `ENCRYPTION_SECRET` or `ACCESS_TOKEN_SECRET` is not set, and the **Status** page reports the backups, the retention settings and the expression sanitizer.

---

## Production checklist

Go through these items once before users depend on the instance, and again after a major upgrade:

| Item | What to do | Details |
|------|------------|---------|
| Admin password | Change the password of the local admin account | [Hardening](../security/hardening.html#the-admin-account) |
| Encryption secret | Set [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) before you store any credential | [Encryption keys](../security/secrets.html#the-two-master-secrets) |
| Token secret | Set [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET), so sessions survive a restart | [Encryption keys](../security/secrets.html#the-two-master-secrets) |
| HTTPS | Terminate TLS with your own certificate, not the sample one | [HTTPS](../security/https.html) |
| Reverse proxy | Publish the instance behind a proxy, optionally under [`BASE_URL`](../customization/server.html#env_BASE_URL) | [Reverse proxy](reverse-proxy.html) |
| Schema endpoint | Set [`ALLOW_SCHEMA_CREATION`](../customization/server.html#env_ALLOW_SCHEMA_CREATION) to `0` once the schema exists | [Hardening](../security/hardening.html#the-database) |
| Outbound calls | Restrict REST expressions with [`REST_DENIED_HOSTS`](../customization/security.html#env_REST_DENIED_HOSTS) | [Hardening](../security/hardening.html#expressions-and-outbound-calls) |
| Optional features | Leave MCP and the chat assistant off unless you use them | [Hardening](../security/hardening.html#optional-features) |
| Backups | Check that the nightly backup works, and copy it off the host | [Backups](backups.html) |
| Retention | Decide how long jobs and audit entries are kept | [Logs](logs.html#retention) |

---

## In this section

Each topic has a page of its own; securing the instance is covered under [Hardening](../security/hardening.html):

| Page | What it covers |
|---|---|
| [Network](../network.html) | A reverse proxy in front of AnsibleForms, and HTTPS |
| [Backups](backups.html) | Nightly backups, what they contain, restores, and what else to keep |
| [The Observability pages](../observability/) | How the instance is doing now, and what happened on it |
| [Server log](logs.html) | Log files, syslog, and how long jobs and audit entries are kept |
| [Scaling](scaling.html) | Several controller nodes with a worker; the runner has its own section, [AnsibleForms runner](../rte/runner/) |
| [Monitoring](monitoring.html) | Health probes for a load balancer or Kubernetes, and Prometheus metrics |
| [Tracing](tracing.html) | An OpenTelemetry trace of each job, for Jaeger or Grafana Tempo |
| [Maintenance](../maintenance.html) | The tasks AnsibleForms runs on its own, and the cleanup of old jobs |
