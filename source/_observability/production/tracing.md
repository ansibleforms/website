---
layout: default
title: Tracing
nav_order: 12
---

# Tracing
{: .no_toc }

Follow each job in Jaeger, Grafana Tempo or another OpenTelemetry tool
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What a trace shows

From 7.13.0 AnsibleForms can send an [OpenTelemetry](https://opentelemetry.io) trace of each launched job to one or more collectors. It shows where the time of a job went:

| Part | What it is |
|---|---|
| The request | The API request that launched the job. The trace of a scheduled job starts with the job |
| `approval` | The time the job waited for an approval |
| `wait for runner` | The time until a runner took it |
| `run` | The run itself, with the tasks of the playbook inside |
| `paused` | The time a job was paused |

The steps of a multistep form and the nodes of a workflow are inside their parent job. A job on AWX, Jenkins, Semaphore or Rundeck shows one run, the queue of that system included.

The trace is sent a few seconds after the job ended, or 10 minutes after for an abandoned job. The job's page shows its trace id, and so do the API (`trace_id`) and the [JSON log lines](logs.html) of its launch (`traceId`).

---

## Adding a collector

Add the collectors under **Settings > Connections > Tracing**. A change applies on every node without a restart, and the trace of a job goes to all of them under the same id:

| Field | Meaning |
|---|---|
| Collector URL | Its OTLP/HTTP address, usually port `4318`, such as `http://tempo:4318`. `/v1/traces` is added to it |
| Service name | The name its traces are listed under, `ansibleforms` when empty |
| Jobs traced (%) | The share of the jobs whose trace it gets, from 1 to 100 |
| Credential | A credential of type [Trace collector](../credentials/types.html), only for a collector that asks for a token |

**Test connection** sends a test trace to it. A collector that does not answer never delays a job: that trace is lost, and the log says so.

---

## The token

The token of the credential is sent in the `Authorization` header, in the form the credential asks for:

| Credential | What is sent |
|---|---|
| A token | `Authorization: Bearer <token>` |
| A user and a token | `Authorization: Basic ...` |
| A token with its own scheme, such as `Api-Token <token>` | `Authorization: Api-Token <token>` |
| A **Token header** and a token | The token alone, in that header |

---

## A collector in the environment

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) sets one collector in the environment instead, and the other `OTEL_*` variables are about that one only:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Set them on every controller node, on the worker, and on a runner in database mode. They apply at a restart, and the collector shows under **Settings > Connections > Tracing**, read only.

---

## As code

The [config seed](../seed/) declares the collectors in its `tracing` section, and a [git repository](../repositories/config-as-code.html) with `use_for_tracing` in a `controller_tracing:` list with the same fields:

```yaml
credentials:
  items:
    - name: tempo-token
      credential_type: tracing
      password: ${TEMPO_TOKEN}

tracing:
  items:
    - name: tempo
      url: https://tempo.example.com:4318
      credential: tempo-token
      service_name: ansibleforms-prod
      sample_percent: 100
```

---

## What is sent

A trace holds the job's id, form, type, status and runner, its schedule and whether it ran in check mode, the method, route and status of the request that launched it, and the names of its tasks. It never holds the user, the field values, the credentials, the hosts or the output: in a task's name, the job's hosts and values of 3 characters or more are replaced with `***`. A whole name becomes `***` when it has 500 characters or more, or when the job has more than 5,000 values and hosts to hide.

A long playbook shows its first tasks only: the first 1,000 events, its plays, tasks and failures together.

A launch request with a `traceparent` header makes the job part of the caller's trace, so a pipeline that launches a form shows it in its own trace.
