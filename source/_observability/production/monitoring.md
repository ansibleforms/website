---
layout: default
title: Monitoring
nav_order: 11
---

# Monitoring
{: .no_toc }

Health probes for a load balancer or Kubernetes, and Prometheus metrics
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Health probes

Two endpoints tell a load balancer, a container healthcheck or Kubernetes whether a process can take traffic. Neither needs a login, and neither returns anything about the setup:

| Endpoint | Answers | Use it for |
|----------|---------|------------|
| `/api/v2/live` | `200` with `{"status":"live"}` as long as the process runs | A liveness probe: restart the process when it stops answering |
| `/api/v2/ready` | `200` with `{"status":"ready"}`, or `503` with `{"status":"not ready","reason":"..."}` | A readiness probe: send traffic only to ready processes |

A process is ready when all of these hold:

* it is not shutting down (`stopping`)
* the database answers (`database unreachable`)
* the schema exists (`schema not provisioned`) and is complete, with every table, column and index of this version (`schema not upgraded`); this last check is cached for 30 seconds, so a probe every few seconds stays cheap

Under a [`BASE_URL`](../customization/server.html#env_BASE_URL) the paths start with it, for example `/ansibleforms/api/v2/ready`. An [AnsibleForms runner](../rte/runner/), the Node runner included, answers the same probes at `/live` and `/ready`, without the schema completeness check; it is not ready while it drains its jobs at shutdown, so no new job is sent to it. An outbound runner is also not ready (`not connected to the controller`) until its socket to the controller is open. A process started with `AF_ROLE=worker` has no web interface: it answers only `/api/v2/version` and `/health` for its container healthcheck. See [Scaling](scaling.html) for the roles.

---

## Prometheus metrics

Set [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) to a long random string to serve Prometheus metrics. A process that serves the web application answers at `/api/v2/metrics`, a [Node runner](../rte/run.html) at `/metrics`; the AnsibleForms runner serves no metrics:

```yaml
scrape_configs:
  - job_name: ansibleforms
    metrics_path: /api/v2/metrics
    authorization:
      type: Bearer
      credentials: <METRICS_TOKEN>
    static_configs:
      - targets: ['forms01.example.com:8000']
```

Without `METRICS_TOKEN` the endpoints answer `404`, as if they did not exist, and a request without the right `Authorization: Bearer <token>` header gets `401`. Every process reports its own figures, so scrape each one:

| Metric | What it measures |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | The process: CPU, memory, event loop lag, garbage collection |
| `af_http_requests_total{route,method,status}` | The requests served |
| `af_http_request_duration_seconds{route}` | How long they took |
| `af_jobs{status}` | Jobs running (`running`) or awaiting approval (`approve`) now |
| `af_jobs_ended_24h{status}` | Jobs that ended in the last 24 hours, by status |
| `af_nodes{role,alive}` | The processes registered on the database, by role, alive or not |
| `af_login_failures_total`, `af_login_lockouts_total` | Failed sign-ins and account lockouts |
| `af_rte_running_jobs`, `af_rte_max_jobs` | On a Node runner: the playbooks it runs now, and how many it may run at once |
| `af_rte_socket_connected` | On a Node runner in a socket mode: `1` while its socket is open, `0` when it is not |

The job and node figures are read from the database at each scrape. When the database does not answer they are left out, and the scrape still succeeds with the other metrics.
