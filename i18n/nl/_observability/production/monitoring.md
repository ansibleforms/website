---
layout: default
title: "Monitoring"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Monitoring
{: .no_toc }

Health probes voor een load balancer of Kubernetes, en Prometheus-metrics
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Health probes

Twee endpoints vertellen een load balancer, een container-healthcheck of Kubernetes of een proces verkeer kan aannemen. Geen van beide vereist een aanmelding, en geen van beide geeft iets prijs over de opzet:

| Endpoint | Antwoordt | Gebruik het voor |
|----------|---------|------------|
| `/api/v2/live` | `200` met `{"status":"live"}` zolang het proces draait | Een liveness probe: herstart het proces als het niet meer antwoordt |
| `/api/v2/ready` | `200` met `{"status":"ready"}`, of `503` met `{"status":"not ready","reason":"..."}` | Een readiness probe: stuur alleen verkeer naar processen die gereed zijn |

Een proces is gereed als al deze voorwaarden gelden:

* het wordt niet afgesloten (`stopping`)
* de database antwoordt (`database unreachable`)
* het schema bestaat (`schema not provisioned`) en is volledig, met elke tabel, kolom en index van deze versie (`schema not upgraded`); deze laatste controle wordt 30 seconden gecachet, zodat een probe om de paar seconden goedkoop blijft

Onder een [`BASE_URL`](../customization/server.html#env_BASE_URL) beginnen de paden daarmee, bijvoorbeeld `/ansibleforms/api/v2/ready`. Een [AnsibleForms-runner](../rte/runner/), ook de Node-runner, beantwoordt dezelfde probes op `/live` en `/ready`, zonder de controle op de volledigheid van het schema; hij is niet gereed terwijl hij bij het afsluiten zijn jobs afbouwt, zodat er geen nieuwe job naartoe wordt gestuurd. Een uitgaande runner is ook niet gereed (`not connected to the controller`) totdat zijn socket naar de controller open is. Een proces dat met `AF_ROLE=worker` is gestart, heeft geen webinterface: het beantwoordt alleen `/api/v2/version` en `/health` voor zijn container-healthcheck. Zie [Schalen](scaling.html) voor de rollen.

---

## Prometheus-metrics

Stel [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) in op een lange willekeurige string om Prometheus-metrics aan te bieden. Een proces dat de webapplicatie bedient, antwoordt op `/api/v2/metrics`, een [Node-runner](../rte/run.html) op `/metrics`; de AnsibleForms-runner biedt geen metrics aan:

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

Zonder `METRICS_TOKEN` antwoorden de endpoints met `404`, alsof ze niet bestaan, en een verzoek zonder de juiste header `Authorization: Bearer <token>` krijgt `401`. Elk proces rapporteert zijn eigen cijfers, dus scrape ze allemaal:

| Metric | Wat ze meet |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | Het proces: CPU, geheugen, vertraging van de event loop, garbage collection |
| `af_http_requests_total{route,method,status}` | De afgehandelde verzoeken |
| `af_http_request_duration_seconds{route}` | Hoe lang ze duurden |
| `af_jobs{status}` | Jobs die nu draaien (`running`) of op goedkeuring wachten (`approve`) |
| `af_jobs_ended_24h{status}` | Jobs die in de laatste 24 uur zijn geëindigd, per status |
| `af_nodes{role,alive}` | De processen die in de database zijn geregistreerd, per rol, levend of niet |
| `af_login_failures_total`, `af_login_lockouts_total` | Mislukte aanmeldingen en accountblokkeringen |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Op een Node-runner: de playbooks die hij nu draait, en hoeveel hij er tegelijk mag draaien |
| `af_rte_socket_connected` | Op een Node-runner in een socketmodus: `1` zolang zijn socket open is, `0` als dat niet zo is |

De job- en nodecijfers worden bij elke scrape uit de database gelezen. Als de database niet antwoordt, worden ze weggelaten en slaagt de scrape toch met de andere metrics.
