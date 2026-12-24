---
layout: default
title: "Le pagine di osservabilità"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Le pagine di osservabilità
{: .no_toc }

Come sta l'istanza in questo momento, e cosa vi è successo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le pagine

Dalla 7.13.0 **Osservabilità** nell'intestazione apre le pagine che mostrano come sta l'istanza e cosa vi è successo. Lì non si configura nulla: quello resta in **Impostazioni**. Ogni pagina richiede un'[opzione di ruolo](../repositories/role-options.html):

| Pagina | Cosa mostra | Opzione di ruolo |
|---|---|---|
| [**Riepilogo**](summary.html) | Cosa è in esecuzione ora, com'è andata la giornata e cosa richiede attenzione | `showObservability` |
| [**Topologia**](topology.html) | I nodi controller, i runner e i builder, e come è connesso ciascuno | `showObservability` |
| [**Risorse**](resources.html) | CPU, memoria e disco usati dal server | `showObservability` |
| [**Stato**](status.html) | Lo stato di salute dell'istanza e dei sistemi da cui dipende | `showObservability` |
| [**Registro di audit**](audit-log.html) | Chi ha cambiato cosa, e se era consentito | `showAuditLog` |
| [**Log del server**](../production/logs.html) | Il log del server stesso, per la risoluzione dei problemi | `showLogs` |

`showSettings` le apre tutte tranne **Log del server**, che richiede sempre `showLogs`. Prima della 7.13.0 **Stato**, **Registro di audit** e **Log del server** erano in **Impostazioni**.

---

## Per altri strumenti

Un sistema di monitoraggio, uno strumento di tracciamento o un SIEM riceve i suoi dati senza queste pagine:

| Pagina | Cosa mostra |
|---|---|
| [Monitoraggio](../production/monitoring.html) | Probe di salute e metriche Prometheus |
| [Tracciamento](../production/tracing.html) | Una traccia OpenTelemetry di ogni job |
| [Syslog](../production/logs.html#syslog) | Il log del server e le voci di audit, inviati man mano che vengono scritti |
