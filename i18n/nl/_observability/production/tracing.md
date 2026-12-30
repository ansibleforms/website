---
layout: default
title: "Tracing"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Tracing
{: .no_toc }

Volg elke job in Jaeger, Grafana Tempo of een andere OpenTelemetry-tool
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat een trace laat zien

Vanaf 7.13.0 kan AnsibleForms van elke gestarte job een [OpenTelemetry](https://opentelemetry.io)-trace naar een of meer collectors sturen. Die laat zien waar de tijd van een job aan opging:

| Deel | Wat het is |
|---|---|
| Het verzoek | Het API-verzoek dat de job startte. De trace van een geplande job begint met de job |
| `approval` | De tijd dat de job op een goedkeuring wachtte |
| `wait for runner` | De tijd tot een runner hem oppakte |
| `run` | De uitvoering zelf, met de taken van het playbook erin |
| `paused` | De tijd dat een job gepauzeerd was |

De stappen van een multistep-formulier en de nodes van een workflow zitten in hun bovenliggende job. Een job op AWX, Jenkins, Semaphore of Rundeck toont één uitvoering, inclusief de wachtrij van dat systeem.

De trace wordt enkele seconden na het einde van de job verstuurd, of 10 minuten erna bij een verlaten job. De pagina van de job toont zijn trace-id, net als de API (`trace_id`) en de [JSON-logregels](logs.html) van zijn start (`traceId`).

---

## Een collector toevoegen

Voeg de collectors toe onder **Instellingen > Verbindingen > Tracing**. Een wijziging geldt op elke node zonder herstart, en de trace van een job gaat met hetzelfde id naar alle collectors:

| Veld | Betekenis |
|---|---|
| Collector-URL | Zijn OTLP/HTTP-adres, meestal poort `4318`, zoals `http://tempo:4318`. `/v1/traces` wordt eraan toegevoegd |
| Servicenaam | De naam waaronder zijn traces staan, `ansibleforms` indien leeg |
| Getraceerde jobs (%) | Het deel van de jobs waarvan hij de trace krijgt, van 1 tot 100 |
| Inloggegevens | Inloggegevens van het type [Trace-collector](../credentials/types.html), alleen voor een collector die om een token vraagt |

**Verbinding testen** stuurt er een testtrace naartoe. Een collector die niet antwoordt, vertraagt nooit een job: die trace gaat verloren, en het log meldt het.

---

## Het token

Het token van de inloggegevens wordt in de header `Authorization` verstuurd, in de vorm die uit de inloggegevens volgt:

| Inloggegevens | Wat er wordt verstuurd |
|---|---|
| Een token | `Authorization: Bearer <token>` |
| Een gebruiker en een token | `Authorization: Basic ...` |
| Een token met een eigen schema, zoals `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Een **Token-header** en een token | Alleen het token, in die header |

---

## Een collector in de omgeving

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) stelt in plaats daarvan één collector in de omgeving in, en de andere `OTEL_*`-variabelen gaan alleen over die collector:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Stel ze in op elke controllernode, op de worker en op een runner in databasemodus. Ze gelden na een herstart, en de collector staat alleen-lezen onder **Instellingen > Verbindingen > Tracing**.

---

## Als code

De [config seed](../seed/) declareert de collectors in zijn sectie `tracing`, en een [git-repository](../repositories/config-as-code.html) met `use_for_tracing` in een lijst `controller_tracing:` met dezelfde velden:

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

## Wat er wordt verstuurd

Een trace bevat het id, het formulier, het type, de status en de runner van de job, zijn planning en of hij in check-modus draaide, de methode, de route en de status van het verzoek dat hem startte, en de namen van zijn taken. Hij bevat nooit de gebruiker, de veldwaarden, de inloggegevens, de hosts of de uitvoer: in de naam van een taak worden de hosts en de waarden van de job van 3 tekens of meer vervangen door `***`. Een hele naam wordt `***` als hij 500 tekens of meer heeft, of als de job meer dan 5.000 waarden en hosts te verbergen heeft.

Een lang playbook toont alleen zijn eerste taken: de eerste 1.000 gebeurtenissen, zijn plays, taken en mislukkingen samen.

Een startverzoek met een `traceparent`-header maakt de job deel van de trace van de aanroeper: een pipeline die een formulier start, toont hem in zijn eigen trace.
