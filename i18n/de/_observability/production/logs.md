---
layout: default
title: "Serverprotokoll"
nav_order: 7
translated_from: 70e56ce21316bdf449303ff8dc00f93c498dac19
---

# Serverprotokoll
{: .no_toc }

Protokolldateien, Syslog und wie lange Jobs und Audit-Einträge aufbewahrt werden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Protokolldateien

AnsibleForms schreibt zwei täglich rotierte Protokolle nach [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), komprimiert ältere Tage und bewahrt sie [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) lang auf (standardmäßig 90 seit 7.6.0, vorher 30; `0` behält jede Datei; eine Änderung auf der Einstellungsseite gilt sofort):

* `ansibleforms.<date>.log` : alles ab [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) aufwärts
* `ansibleforms.errors.<date>.log` : nur Fehler

Die Konsole, gelesen mit `docker logs` oder `kubectl logs`, hat eine eigene Stufe, [`LOG_CONSOLE_LEVEL`](../customization/logging.html#env_LOG_CONSOLE_LEVEL). Beide sind standardmäßig `notice`, was für die Produktion richtig ist; verwenden Sie `info` oder `debug` nur bei der Fehlersuche, und lassen Sie [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) ausgeschaltet. Die Stufen lassen sich auf den Einstellungsseiten ohne Neustart ändern.

Die Seite **Serverprotokoll** (unter **Observability > Protokolle**) zeigt das Protokoll Benutzern mit der Rollenoption `showLogs`. Ab 7.7.0 wählen Sie dort einen Tag und laden mit **Herunterladen** sein ganzes Protokoll; die Seite selbst zeigt die letzten [`LOG_VIEW_LINES`](../customization/logging.html#env_LOG_VIEW_LINES) Zeilen, standardmäßig 1000.

---

## JSON-Zeilen

Für einen Log-Collector wie Loki, ELK oder Splunk setzen Sie [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) auf `json`. Jede Zeile, auf der Konsole und in den Dateien, ist dann ein JSON-Objekt statt `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Feld | Inhalt |
|-------|---------|
| `time` | Die Uhrzeit, in ISO 8601 UTC |
| `level` | Die Protokollstufe |
| `message` | Die Meldung |
| `requestId` | Die Anfrage, zu der die Zeile gehört, wenn sie während deren Bearbeitung geschrieben wurde |
| `traceId` | Der [Trace](tracing.html) des Jobs, zu dem die Zeile gehört, in den Zeilen des Starts eines verfolgten Jobs (ab 7.13.0) |
| `role` | Die Rolle des Prozesses, [`AF_ROLE`](scaling.html), oder `all`, wenn sie nicht gesetzt ist |
| `host` | Der Hostname der Maschine oder des Containers, in dem der Prozess läuft |

Jede Anfrage erhält eine ID: den Header `X-Request-Id`, den ein Reverse Proxy gesendet hat, oder eine neue. Sie wird im Header `X-Request-Id` der Antwort zurückgegeben und von jeder Zeile getragen, die während der Bearbeitung der Anfrage geschrieben wird (als `[req <id>]` in Textzeilen), sodass sich eine Anfrage durch das Protokoll verfolgen und mit der des Proxys abgleichen lässt. Eine Änderung auf der Einstellungsseite gilt sofort.

---

## Syslog

Syslog-Server werden unter **Einstellungen > Verbindungen > Syslog** verwaltet, sodass ein Syslog-Server oder SIEM das Protokoll erhält, während es geschrieben wird. Sie können mehrere Server hinzufügen, und jeder hat eigene Einstellungen:

| Einstellung | Was sie tut |
|---------|--------------|
| Aktiviert | Nur aktivierte Server erhalten etwas, sodass sich ein Server pausieren lässt, ohne ihn zu löschen; **Aktivieren** und **Deaktivieren** im Menü seiner Zeile schalten ihn ebenfalls um |
| Protokoll | `udp4` (Standard), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` oder `unix-connect` |
| Host und Port | Der Zielserver, standardmäßig Port `514`; ein `unix`-Protokoll nimmt stattdessen einen Socket-Pfad |
| Empfängt | Das Serverprotokoll, die Audit-Einträge oder beides (der Standard für einen neuen Server) |
| Stufe | Die niedrigste Stufe des Serverprotokolls, die er erhält, standardmäßig `info`; Audit-Einträge werden immer gesendet |
| Format | `BSD` (RFC 3164, der Standard) oder `RFC 5424` |
| App-Name | Der Name, den die Zeilen tragen, standardmäßig `AnsibleForms` |
| Quell-Host | Der Hostname, den die Zeilen tragen, standardmäßig `localhost` |

Eine Änderung gilt auf jedem Knoten ohne Neustart, und die Seite des Servers hat eine Schaltfläche **Testmeldung senden**, die ihm eine Testmeldung sendet. Ein nicht erreichbarer Server hält die Anwendung nie an: Der Fehler wird auf die Konsole geschrieben.

Ab 7.3.0 brauchen die Syslog-Server die vollen Einstellungsrechte, die Rollenoption [`showSettings`](../repositories/role-options.html): Der Zugriff auf die Verbindungs-Einstellungen allein genügt nicht, da ein Syslog-Server das Serverprotokoll und die Audit-Einträge erhält.

Die Variablen `LOG_SYSLOG_*` früherer Versionen sind seit 7 veraltet. Der erste Start, der [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) gesetzt vorfindet, importiert sie einmal als Server `syslog`, der wie bisher das Serverprotokoll empfängt, und ignoriert sie danach. Entfernen Sie sie nach diesem ersten Start aus der Umgebung und verwalten Sie den Server auf der Einstellungsseite.

---

## Aufbewahrung

Zwei tägliche Aufgaben mit einer Einstellung verhindern, dass die Datenbank unbegrenzt wächst:

| Variable | Standard | Läuft um | Entfernt |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Audit-Einträge, die älter sind |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Abgeschlossene Jobs, die älter sind, samt ihrer Ausgabe |

`0` behält bei beiden alles. Zwei weitere tägliche Aufgaben räumen auf: Um 3:00 werden die gespeicherten Refresh-Token, die älter als 30 Tage sind, die abgelaufenen Token-Widerrufe und die abgelaufenen API-Token entfernt, und um 4:00 die [gespeicherten Jobs](../jobs/stored-jobs.html), deren Ablauf verstrichen ist oder die [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) lang niemand verwendet hat (ab 7.7.0, standardmäßig `0`: nie). Die Zeiten gelten in der Zeitzone von [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), und der Worker führt die Aufgaben aus.

Das sind die Standardzeiten. Seit 7.8.0 ist jede dieser Aufgaben eine [Systemaufgabe](../jobs/system-tasks.html) unter **Jobs > System**, wo ein Admin ändert, wann sie läuft, sie ausschaltet (ab 7.9.0) und jeden Lauf mit seinem Ergebnis sieht.

Die Jobausgabe ist meist die am schnellsten wachsende Tabelle: Die Seite **Status** meldet ihre Größe und warnt, wenn sie 1 GB überschreitet, ohne dass eine Aufbewahrung gesetzt ist. Laufende Jobs und Jobs, die auf Genehmigung warten, werden nie entfernt. Legen Sie eine Job-Aufbewahrung fest, die Ihren Audit-Anforderungen entspricht, und bewahren Sie den Audit-Trail mindestens ebenso lange auf.
