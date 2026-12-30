---
layout: default
title: "Śledzenie"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Śledzenie
{: .no_toc }

Śledź każde zadanie w Jaegerze, Grafana Tempo lub innym narzędziu OpenTelemetry
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Co pokazuje ślad

Od wersji 7.13.0 AnsibleForms może wysyłać ślad [OpenTelemetry](https://opentelemetry.io) każdego uruchomionego zadania do jednego lub kilku kolektorów. Pokazuje on, na co zadanie zużyło czas:

| Część | Co to jest |
|---|---|
| Żądanie | Żądanie API, które uruchomiło zadanie. Ślad zadania z harmonogramu zaczyna się od zadania |
| `approval` | Czas, przez który zadanie czekało na zatwierdzenie |
| `wait for runner` | Czas, zanim przejął je runner |
| `run` | Samo wykonanie, z zadaniami playbooka w środku |
| `paused` | Czas, przez który zadanie było wstrzymane |

Kroki formularza wieloetapowego i węzły workflow znajdują się wewnątrz zadania nadrzędnego. Zadanie w AWX, Jenkinsie, Semaphore lub Rundecku pokazuje jedno wykonanie, razem z kolejką tego systemu.

Ślad jest wysyłany kilka sekund po zakończeniu zadania, a w przypadku zadania porzuconego 10 minut po nim. Strona zadania pokazuje identyfikator jego śladu, podobnie jak API (`trace_id`) i [wiersze dziennika JSON](logs.html) z jego uruchomienia (`traceId`).

---

## Dodawanie kolektora

Dodaj kolektory w **Ustawienia > Połączenia > Śledzenie**. Zmiana działa na każdym węźle bez restartu, a ślad zadania trafia do wszystkich pod tym samym identyfikatorem:

| Pole | Znaczenie |
|---|---|
| URL kolektora | Jego adres OTLP/HTTP, zwykle port `4318`, na przykład `http://tempo:4318`. Dodawane jest do niego `/v1/traces` |
| Nazwa usługi | Nazwa, pod którą widać jego ślady, `ansibleforms`, gdy pole jest puste |
| Śledzone zadania (%) | Część zadań, których ślad otrzymuje, od 1 do 100 |
| Poświadczenie | Poświadczenie typu [Kolektor śladów](../credentials/types.html), tylko dla kolektora, który wymaga tokenu |

**Testuj połączenie** wysyła do niego ślad testowy. Kolektor, który nie odpowiada, nigdy nie opóźnia zadania: ten ślad przepada, a dziennik o tym informuje.

---

## Token

Token poświadczenia jest wysyłany w nagłówku `Authorization`, w postaci wynikającej z poświadczenia:

| Poświadczenie | Co jest wysyłane |
|---|---|
| Token | `Authorization: Bearer <token>` |
| Użytkownik i token | `Authorization: Basic ...` |
| Token z własnym schematem, na przykład `Api-Token <token>` | `Authorization: Api-Token <token>` |
| **Nagłówek tokenu** i token | Sam token, w tym nagłówku |

---

## Kolektor w środowisku

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) ustawia zamiast tego jeden kolektor w środowisku, a pozostałe zmienne `OTEL_*` dotyczą tylko jego:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Ustaw je na każdym węźle kontrolera, na workerze i na runnerze w trybie bazy danych. Działają po restarcie, a kolektor widać w **Ustawienia > Połączenia > Śledzenie**, tylko do odczytu.

---

## Jako kod

[Config seed](../seed/) deklaruje kolektory w sekcji `tracing`, a [repozytorium git](../repositories/config-as-code.html) z `use_for_tracing` na liście `controller_tracing:` z tymi samymi polami:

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

## Co jest wysyłane

Ślad zawiera identyfikator, formularz, typ, status i runner zadania, jego harmonogram i to, czy działało w trybie check, metodę, trasę i status żądania, które je uruchomiło, oraz nazwy zadań playbooka. Nigdy nie zawiera użytkownika, wartości pól, poświadczeń, hostów ani wyjścia: w nazwie zadania playbooka hosty i wartości o długości co najmniej 3 znaków są zastępowane przez `***`. Cała nazwa staje się `***`, gdy ma co najmniej 500 znaków lub gdy zadanie ma ponad 5000 wartości i hostów do ukrycia.

Długi playbook pokazuje tylko swoje pierwsze zadania: pierwszych 1000 zdarzeń, licząc razem jego plays, zadania i błędy.

Żądanie uruchomienia z nagłówkiem `traceparent` włącza zadanie do śladu wywołującego: pipeline, który uruchamia formularz, pokazuje je we własnym śladzie.
