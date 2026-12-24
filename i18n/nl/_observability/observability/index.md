---
layout: default
title: "De observability-pagina's"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# De observability-pagina's
{: .no_toc }

Hoe het nu met de instantie gaat, en wat er is gebeurd
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De pagina's

Vanaf 7.13.0 opent **Observability** in de kopbalk de pagina's die laten zien hoe het met de instantie gaat en wat er is gebeurd. Er wordt daar niets ingesteld: dat blijft onder **Instellingen**. Elke pagina heeft een [rolinstelling](../repositories/role-options.html) nodig:

| Pagina | Wat ze toont | Rolinstelling |
|---|---|---|
| [**Samenvatting**](summary.html) | Wat er nu draait, hoe het vandaag ging en wat aandacht nodig heeft | `showObservability` |
| [**Topologie**](topology.html) | De controllernodes, de runners en de builders, en hoe elk verbonden is | `showObservability` |
| [**Resources**](resources.html) | De CPU, het geheugen en de schijf die de server gebruikt | `showObservability` |
| [**Status**](status.html) | De gezondheid van de instantie en de systemen waarvan ze afhankelijk is | `showObservability` |
| [**Auditlogboek**](audit-log.html) | Wie wat heeft gewijzigd, en of dat was toegestaan | `showAuditLog` |
| [**Serverlog**](../production/logs.html) | Het eigen log van de server, voor het oplossen van problemen | `showLogs` |

`showSettings` opent ze allemaal behalve **Serverlog**, waarvoor altijd `showLogs` nodig is. Vóór 7.13.0 stonden **Status**, **Auditlogboek** en **Serverlog** onder **Instellingen**.

---

## Voor andere tools

Een monitoringsysteem, een tracingtool of een SIEM krijgt zijn gegevens zonder deze pagina's:

| Pagina | Wat ze toont |
|---|---|
| [Monitoring](../production/monitoring.html) | Health probes en Prometheus-metrics |
| [Tracing](../production/tracing.html) | Een OpenTelemetry-trace van elke job |
| [Syslog](../production/logs.html#syslog) | Het serverlog en de auditregels, verstuurd zodra ze worden geschreven |
