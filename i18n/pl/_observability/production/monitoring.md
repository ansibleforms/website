---
layout: default
title: "Monitorowanie"
nav_order: 11
translated_from: eb4051fff9881653c2faae1c2c889e57a29a4add
---

# Monitorowanie
{: .no_toc }

Sondy stanu dla load balancera lub Kubernetes oraz metryki Prometheus
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Sondy stanu

Dwa endpointy mówią load balancerowi, healthcheckowi kontenera lub Kubernetes, czy proces może przyjmować ruch. Żaden nie wymaga logowania i żaden nie zwraca niczego o konfiguracji:

| Endpoint | Odpowiada | Do czego go używać |
|----------|---------|------------|
| `/api/v2/live` | `200` z `{"status":"live"}`, dopóki proces działa | Sonda liveness: zrestartuj proces, gdy przestanie odpowiadać |
| `/api/v2/ready` | `200` z `{"status":"ready"}` lub `503` z `{"status":"not ready","reason":"..."}` | Sonda readiness: kieruj ruch tylko do gotowych procesów |

Proces jest gotowy, gdy spełnione są wszystkie te warunki:

* nie jest w trakcie zamykania (`stopping`)
* baza danych odpowiada (`database unreachable`)
* schemat istnieje (`schema not provisioned`) i jest kompletny, z każdą tabelą, kolumną i indeksem tej wersji (`schema not upgraded`); to ostatnie sprawdzenie jest buforowane przez 30 sekund, więc sonda co kilka sekund pozostaje tania

Przy [`BASE_URL`](../customization/server.html#env_BASE_URL) ścieżki zaczynają się od niego, np. `/ansibleforms/api/v2/ready`. [Runner AnsibleForms](../rte/runner/), łącznie z runnerem Node, odpowiada na te same sondy pod `/live` i `/ready`, bez sprawdzania kompletności schematu; nie jest gotowy, gdy przy zamykaniu kończy swoje zadania, więc nie trafia do niego żadne nowe zadanie. Runner w trybie wychodzącym też nie jest gotowy (`not connected to the controller`), dopóki jego gniazdo do kontrolera nie jest otwarte. Proces uruchomiony z `AF_ROLE=worker` nie ma interfejsu WWW: odpowiada tylko na `/api/v2/version` i `/health` dla healthchecku swojego kontenera. Role opisuje strona [Skalowanie](scaling.html).

---

## Metryki Prometheus

Ustaw [`METRICS_TOKEN`](../customization/features.html#env_METRICS_TOKEN) na długi losowy ciąg, aby udostępniać metryki Prometheus. Proces obsługujący aplikację WWW odpowiada pod `/api/v2/metrics`, [runner Node](../rte/run.html) pod `/metrics`; runner AnsibleForms nie udostępnia metryk:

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

Bez `METRICS_TOKEN` endpointy odpowiadają `404`, jakby nie istniały, a żądanie bez właściwego nagłówka `Authorization: Bearer <token>` dostaje `401`. Każdy proces raportuje własne wartości, więc zbieraj metryki z każdego:

| Metryka | Co mierzy |
|--------|------------------|
| `af_process_*`, `af_nodejs_*` | Proces: CPU, pamięć, opóźnienie pętli zdarzeń, odśmiecanie pamięci |
| `af_http_requests_total{route,method,status}` | Obsłużone żądania |
| `af_http_request_duration_seconds{route}` | Jak długo trwały |
| `af_jobs{status}` | Zadania, które teraz działają (`running`) lub czekają na zatwierdzenie (`approve`) |
| `af_jobs_ended_24h{status}` | Zadania zakończone w ciągu ostatnich 24 godzin, według statusu |
| `af_nodes{role,alive}` | Procesy zarejestrowane w bazie danych, według roli, żywe lub nie |
| `af_login_failures_total`, `af_login_lockouts_total` | Nieudane logowania i blokady kont |
| `af_rte_running_jobs`, `af_rte_max_jobs` | Na runnerze Node: playbooki, które teraz uruchamia, i ile może uruchamiać naraz |
| `af_rte_socket_connected` | Na runnerze Node w trybie gniazda: `1`, gdy jego gniazdo jest otwarte, `0`, gdy nie |

Wartości zadań i węzłów są odczytywane z bazy danych przy każdym zbieraniu. Gdy baza danych nie odpowiada, są one pomijane, a zbieranie i tak się udaje z pozostałymi metrykami.
