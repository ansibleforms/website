---
layout: default
title: "Tracing"
nav_order: 12
translated_from: 23f51c3889f160e768d4a396ac55525fe8eb3eb4
---

# Tracing
{: .no_toc }

Jeden Job in Jaeger, Grafana Tempo oder einem anderen OpenTelemetry-Werkzeug verfolgen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was ein Trace zeigt

Ab 7.13.0 kann AnsibleForms für jeden gestarteten Job einen [OpenTelemetry](https://opentelemetry.io)-Trace an einen oder mehrere Collectors senden. Er zeigt, wofür ein Job seine Zeit gebraucht hat:

| Teil | Was er ist |
|---|---|
| Die Anfrage | Die API-Anfrage, die den Job gestartet hat. Der Trace eines geplanten Jobs beginnt mit dem Job |
| `approval` | Die Zeit, die der Job auf eine Genehmigung gewartet hat |
| `wait for runner` | Die Zeit, bis ein Runner ihn übernommen hat |
| `run` | Der Lauf selbst, mit den Tasks des Playbooks darin |
| `paused` | Die Zeit, in der ein Job pausiert war |

Die Schritte eines mehrstufigen Formulars und die Knoten eines Workflows liegen in ihrem übergeordneten Job. Ein Job auf AWX, Jenkins, Semaphore oder Rundeck zeigt einen einzigen Lauf, einschließlich der Warteschlange dieses Systems.

Der Trace wird wenige Sekunden nach dem Ende des Jobs gesendet, bei einem aufgegebenen Job 10 Minuten danach. Die Seite des Jobs zeigt seine Trace-ID, ebenso die API (`trace_id`) und die [JSON-Logzeilen](logs.html) seines Starts (`traceId`).

---

## Einen Collector hinzufügen

Fügen Sie die Collectors unter **Einstellungen > Verbindungen > Tracing** hinzu. Eine Änderung gilt ohne Neustart auf jedem Knoten, und der Trace eines Jobs geht mit derselben ID an alle:

| Feld | Bedeutung |
|---|---|
| Collector-URL | Seine OTLP/HTTP-Adresse, meist Port `4318`, zum Beispiel `http://tempo:4318`. `/v1/traces` wird angehängt |
| Dienstname | Der Name, unter dem seine Traces aufgeführt werden, `ansibleforms`, wenn leer |
| Verfolgte Jobs (%) | Der Anteil der Jobs, deren Trace er erhält, von 1 bis 100 |
| Anmeldedaten | Anmeldedaten vom Typ [Trace-Collector](../credentials/types.html), nur für einen Collector, der ein Token verlangt |

**Verbindung testen** sendet ihm einen Test-Trace. Ein Collector, der nicht antwortet, verzögert nie einen Job: Dieser Trace geht verloren, und das Protokoll meldet es.

---

## Das Token

Das Token der Anmeldedaten wird im Header `Authorization` gesendet, in der Form, die sich aus ihnen ergibt:

| Anmeldedaten | Was gesendet wird |
|---|---|
| Ein Token | `Authorization: Bearer <token>` |
| Ein Benutzer und ein Token | `Authorization: Basic ...` |
| Ein Token mit eigenem Schema, etwa `Api-Token <token>` | `Authorization: Api-Token <token>` |
| Ein **Token-Header** und ein Token | Nur das Token, in diesem Header |

---

## Ein Collector in der Umgebung

[`OTEL_EXPORTER_OTLP_ENDPOINT`](../customization/features.html#env_OTEL_EXPORTER_OTLP_ENDPOINT) legt stattdessen einen Collector in der Umgebung fest, und die anderen `OTEL_*`-Variablen gelten nur für diesen:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4318
OTEL_SERVICE_NAME=ansibleforms-prod
```

Setzen Sie sie auf jedem Controller-Knoten, auf dem Worker und auf einem Runner im Datenbankmodus. Sie gelten ab einem Neustart, und der Collector erscheint schreibgeschützt unter **Einstellungen > Verbindungen > Tracing**.

---

## Als Code

Der [Config-Seed](../seed/) deklariert die Collectors in seinem Abschnitt `tracing`, ein [Git-Repository](../repositories/config-as-code.html) mit `use_for_tracing` in einer Liste `controller_tracing:` mit denselben Feldern:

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

## Was gesendet wird

Ein Trace enthält ID, Formular, Typ, Status und Runner des Jobs, seinen Zeitplan und ob er im Check-Modus lief, Methode, Route und Status der Anfrage, die ihn gestartet hat, sowie die Namen seiner Tasks. Er enthält nie den Benutzer, die Feldwerte, die Anmeldedaten, die Hosts oder die Ausgabe: Im Namen eines Tasks werden die Hosts und die Werte des Jobs ab 3 Zeichen durch `***` ersetzt. Ein ganzer Name wird zu `***`, wenn er 500 Zeichen oder mehr hat oder wenn der Job mehr als 5.000 zu verbergende Werte und Hosts hat.

Ein langes Playbook zeigt nur seine ersten Tasks: die ersten 1.000 Ereignisse, seine Plays, Tasks und Fehlschläge zusammen.

Eine Startanfrage mit einem `traceparent`-Header macht den Job zu einem Teil des Traces des Aufrufers. Eine Pipeline, die ein Formular startet, zeigt ihn so in ihrem eigenen Trace.
