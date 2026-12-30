---
layout: default
title: "Supervisió"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Supervisió
{: .no_toc }

Sondes de salut per a un balancejador de càrrega o Kubernetes, i mètriques de Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sondes de salut

Dos endpoints indiquen a un balancejador de càrrega, a un healthcheck de contenidor o a Kubernetes si un procés pot rebre trànsit. Cap dels dos no necessita iniciar sessió, i cap dels dos no retorna res sobre la configuració:

| Endpoint | Respon | Fes-lo servir per a |
|----------|---------|------------|
| `/api/v2/live` | `200` amb `{"status":"live"}` mentre el procés s'executa | Una sonda de liveness: reinicia el procés quan deixa de respondre |
| `/api/v2/ready` | `200` amb `{"status":"ready"}`, o `503` amb `{"status":"not ready","reason":"..."}` | Una sonda de readiness: envia trànsit només als processos preparats |

Un procés està preparat quan es compleix tot això:

* no s'està aturant (`stopping`)
* la base de dades respon (`database unreachable`)
* l'esquema existeix (`schema not provisioned`) i és complet, amb totes les taules, columnes i índexs d'aquesta versió (`schema not upgraded`); aquesta última comprovació es desa en memòria cau durant 30 segons, de manera que una sonda cada pocs segons continua sent barata

Sota un [`BASE_URL`](../customization/server.html#env_BASE_URL) els camins comencen per aquest valor, per exemple `/ansibleforms/api/v2/ready`. Un [runner d'AnsibleForms](../rte/runner/), inclòs el runner de Node, respon les mateixes sondes a `/live` i `/ready`, sense la comprovació de completesa de l'esquema; no està preparat mentre buida les seves tasques en aturar-se, de manera que no se li envia cap tasca nova. Un runner sortint tampoc no està preparat (`not connected to the controller`) fins que el seu socket cap al controlador està obert. Un procés iniciat amb `AF_ROLE=worker` no té interfície web: només respon `/api/v2/version` i `/health` per al healthcheck del seu contenidor. Vegeu [Escalat](scaling.html) per als rols.

---

## Mètriques de Prometheus

Posa a [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) una cadena aleatòria llarga per servir mètriques de Prometheus. Un procés que serveix l'aplicació web respon a `/api/v2/metrics`, i un [runner de Node](../rte/run.html) a `/metrics`; el runner d'AnsibleForms no serveix cap mètrica:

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

Sense `METRICS_TOKEN` els endpoints responen `404`, com si no existissin, i una petició sense la capçalera `Authorization: Bearer <token>` correcta rep `401`. Cada procés informa de les seves pròpies xifres, així que fes scrape de cadascun:

| Mètrica | Què mesura |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | El procés: CPU, memòria, retard del bucle d'esdeveniments, recollida d'escombraries |
| `af_http_requests_total{route,method,status}` | Les peticions servides |
| `af_http_request_duration_seconds{route}` | Quant de temps han trigat |
| `af_jobs{status}` | Tasques en execució (`running`) o pendents d'aprovació (`approve`) ara mateix |
| `af_jobs_ended_24h{status}` | Tasques que han acabat les últimes 24 hores, per estat |
| `af_nodes{role,alive}` | Els processos registrats a la base de dades, per rol, vius o no |
| `af_login_failures_total`, `af_login_lockouts_total` | Inicis de sessió fallits i bloquejos de comptes |
| `af_rte_running_jobs`, `af_rte_max_jobs` | En un runner de Node: els playbooks que executa ara, i quants en pot executar alhora |
| `af_rte_socket_connected` | En un runner de Node en un mode de socket: `1` mentre el seu socket està obert, `0` quan no ho està |

Les xifres de tasques i de nodes es llegeixen de la base de dades a cada scrape. Quan la base de dades no respon, es deixen fora, i l'scrape funciona igualment amb les altres mètriques.
