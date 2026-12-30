---
layout: default
title: "Überwachung"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Überwachung
{: .no_toc }

Health-Probes für einen Load Balancer oder Kubernetes und Prometheus-Metriken
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Health-Probes

Zwei Endpunkte sagen einem Load Balancer, einem Container-Healthcheck oder Kubernetes, ob ein Prozess Verkehr annehmen kann. Keiner braucht eine Anmeldung, und keiner gibt etwas über die Einrichtung preis:

| Endpunkt | Antwortet | Verwendung |
|----------|---------|------------|
| `/api/v2/live` | `200` mit `{"status":"live"}`, solange der Prozess läuft | Eine Liveness-Probe: den Prozess neu starten, wenn er nicht mehr antwortet |
| `/api/v2/ready` | `200` mit `{"status":"ready"}` oder `503` mit `{"status":"not ready","reason":"..."}` | Eine Readiness-Probe: Verkehr nur an bereite Prozesse senden |

Ein Prozess ist bereit, wenn all das zutrifft:

* er fährt nicht gerade herunter (`stopping`)
* die Datenbank antwortet (`database unreachable`)
* das Schema existiert (`schema not provisioned`) und ist vollständig, mit jeder Tabelle, jeder Spalte und jedem Index dieser Version (`schema not upgraded`); diese letzte Prüfung wird 30 Sekunden zwischengespeichert, sodass eine Probe alle paar Sekunden günstig bleibt

Unter einer [`BASE_URL`](../customization/server.html#env_BASE_URL) beginnen die Pfade mit ihr, zum Beispiel `/ansibleforms/api/v2/ready`. Ein [AnsibleForms-Runner](../rte/runner/), der Node-Runner eingeschlossen, beantwortet dieselben Probes unter `/live` und `/ready`, ohne die Prüfung der Vollständigkeit des Schemas; er ist nicht bereit, während er beim Herunterfahren seine Jobs abarbeitet, sodass ihm kein neuer Job gesendet wird. Ein ausgehender Runner ist außerdem nicht bereit (`not connected to the controller`), bis sein Socket zum Controller offen ist. Ein mit `AF_ROLE=worker` gestarteter Prozess hat keine Weboberfläche: Er beantwortet nur `/api/v2/version` und `/health` für seinen Container-Healthcheck. Die Rollen finden Sie unter [Skalierung](scaling.html).

---

## Prometheus-Metriken

Setzen Sie [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) auf eine lange Zufallszeichenfolge, um Prometheus-Metriken bereitzustellen. Ein Prozess, der die Webanwendung bereitstellt, antwortet unter `/api/v2/metrics`, ein [Node-Runner](../rte/run.html) unter `/metrics`; der AnsibleForms-Runner stellt keine Metriken bereit:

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

Ohne `METRICS_TOKEN` antworten die Endpunkte mit `404`, als gäbe es sie nicht, und eine Anfrage ohne den richtigen Header `Authorization: Bearer <token>` erhält `401`. Jeder Prozess meldet seine eigenen Werte, scrapen Sie also jeden einzeln:

| Metrik | Was sie misst |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | Den Prozess: CPU, Speicher, Event-Loop-Verzögerung, Garbage Collection |
| `af_http_requests_total{route,method,status}` | Die bearbeiteten Anfragen |
| `af_http_request_duration_seconds{route}` | Wie lange sie gedauert haben |
| `af_jobs{status}` | Jobs, die gerade laufen (`running`) oder auf Genehmigung warten (`approve`) |
| `af_jobs_ended_24h{status}` | Jobs, die in den letzten 24 Stunden geendet haben, nach Status |
| `af_nodes{role,alive}` | Die in der Datenbank registrierten Prozesse, nach Rolle, lebend oder nicht |
| `af_login_failures_total`, `af_login_lockouts_total` | Fehlgeschlagene Anmeldungen und Kontosperren |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Auf einem Node-Runner: die Playbooks, die er gerade ausführt, und wie viele er gleichzeitig ausführen darf |
| `af_rte_socket_connected` | Auf einem Node-Runner in einem Socket-Modus: `1`, solange sein Socket offen ist, `0`, wenn nicht |

Die Job- und Knotenwerte werden bei jedem Scrape aus der Datenbank gelesen. Antwortet die Datenbank nicht, werden sie weggelassen, und der Scrape gelingt trotzdem mit den übrigen Metriken.
