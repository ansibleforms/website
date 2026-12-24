---
layout: default
title: "Die Seiten unter Observability"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Die Seiten unter Observability
{: .no_toc }

Wie es der Instanz gerade geht und was auf ihr passiert ist
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Seiten

Ab 7.13.0 öffnet **Observability** in der Kopfzeile die Seiten, die zeigen, wie es der Instanz geht und was auf ihr passiert ist. Eingestellt wird dort nichts: Das bleibt unter **Einstellungen**. Jede Seite braucht eine [Rollenoption](../repositories/role-options.html):

| Seite | Was sie zeigt | Rollenoption |
|---|---|---|
| [**Zusammenfassung**](summary.html) | Was gerade läuft, wie der heutige Tag verlief und was Aufmerksamkeit braucht | `showObservability` |
| [**Topologie**](topology.html) | Die Controller-Knoten, die Runner und die Builder, und wie jeder verbunden ist | `showObservability` |
| [**Ressourcen**](resources.html) | CPU, Arbeitsspeicher und Festplatte, die der Server nutzt | `showObservability` |
| [**Status**](status.html) | Der Zustand der Instanz und der Systeme, von denen sie abhängt | `showObservability` |
| [**Audit-Protokoll**](audit-log.html) | Wer was geändert hat und ob es erlaubt war | `showAuditLog` |
| [**Serverprotokoll**](../production/logs.html) | Das eigene Protokoll des Servers, zur Fehlersuche | `showLogs` |

`showSettings` öffnet alle außer **Serverprotokoll**, das immer `showLogs` braucht. Vor 7.13.0 waren **Status**, **Audit-Protokoll** und **Serverprotokoll** unter **Einstellungen**.

---

## Für andere Werkzeuge

Ein Überwachungssystem, ein Tracing-Werkzeug oder ein SIEM bekommt seine Daten ohne diese Seiten:

| Seite | Was sie zeigt |
|---|---|
| [Überwachung](../production/monitoring.html) | Health-Probes und Prometheus-Metriken |
| [Tracing](../production/tracing.html) | Ein OpenTelemetry-Trace jedes Jobs |
| [Syslog](../production/logs.html#syslog) | Das Serverprotokoll und die Audit-Einträge, gesendet, sobald sie geschrieben werden |
