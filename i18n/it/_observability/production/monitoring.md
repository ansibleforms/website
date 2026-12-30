---
layout: default
title: "Monitoraggio"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Monitoraggio
{: .no_toc }

Probe di salute per un load balancer o Kubernetes, e metriche Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Probe di salute

Due endpoint dicono a un load balancer, a un healthcheck di container o a Kubernetes se un processo può ricevere traffico. Nessuno dei due richiede un accesso, e nessuno dei due restituisce nulla sulla configurazione:

| Endpoint | Risponde | Usalo per |
|----------|---------|------------|
| `/api/v2/live` | `200` con `{"status":"live"}` finché il processo gira | Una liveness probe: riavvia il processo quando smette di rispondere |
| `/api/v2/ready` | `200` con `{"status":"ready"}`, o `503` con `{"status":"not ready","reason":"..."}` | Una readiness probe: invia traffico solo ai processi pronti |

Un processo è pronto quando valgono tutte queste condizioni:

* non si sta arrestando (`stopping`)
* il database risponde (`database unreachable`)
* lo schema esiste (`schema not provisioned`) ed è completo, con ogni tabella, colonna e indice di questa versione (`schema not upgraded`); quest'ultimo controllo resta in cache per 30 secondi, così una probe ogni pochi secondi resta economica

Sotto un [`BASE_URL`](../customization/server.html#env_BASE_URL) i percorsi iniziano con esso, per esempio `/ansibleforms/api/v2/ready`. Un [runner AnsibleForms](../rte/runner/), compreso il runner Node, risponde alle stesse probe su `/live` e `/ready`, senza il controllo di completezza dello schema; non è pronto mentre smaltisce i suoi job all'arresto, così non gli viene inviato nessun nuovo job. Un runner in uscita inoltre non è pronto (`not connected to the controller`) finché il suo socket verso il controller non è aperto. Un processo avviato con `AF_ROLE=worker` non ha interfaccia web: risponde solo a `/api/v2/version` e `/health` per l'healthcheck del suo container. Vedi [Scalabilità](scaling.html) per i ruoli.

---

## Metriche Prometheus

Imposta [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) con una stringa casuale lunga per esporre le metriche Prometheus. Un processo che serve l'applicazione web risponde su `/api/v2/metrics`, un [runner Node](../rte/run.html) su `/metrics`; il runner AnsibleForms non espone metriche:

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

Senza `METRICS_TOKEN` gli endpoint rispondono `404`, come se non esistessero, e una richiesta senza l'intestazione `Authorization: Bearer <token>` corretta riceve `401`. Ogni processo riporta i propri valori, quindi raccoglili da ciascuno:

| Metrica | Cosa misura |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | Il processo: CPU, memoria, ritardo dell'event loop, garbage collection |
| `af_http_requests_total{route,method,status}` | Le richieste servite |
| `af_http_request_duration_seconds{route}` | Quanto tempo hanno richiesto |
| `af_jobs{status}` | I job in esecuzione (`running`) o in attesa di approvazione (`approve`) in questo momento |
| `af_jobs_ended_24h{status}` | I job terminati nelle ultime 24 ore, per stato |
| `af_nodes{role,alive}` | I processi registrati nel database, per ruolo, vivi o no |
| `af_login_failures_total`, `af_login_lockouts_total` | Accessi non riusciti e blocchi di account |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Su un runner Node: i playbook che esegue ora, e quanti ne può eseguire insieme |
| `af_rte_socket_connected` | Su un runner Node in una modalità socket: `1` finché il suo socket è aperto, `0` quando non lo è |

I valori dei job e dei nodi si leggono dal database a ogni raccolta. Quando il database non risponde vengono lasciati fuori, e la raccolta riesce comunque con le altre metriche.
