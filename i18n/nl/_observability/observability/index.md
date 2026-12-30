---
layout: default
title: "De observability-pagina's"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# De observability-pagina's
{: .no_toc }

Hoe het nu met de instantie gaat, en wat er is gebeurd
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De pagina's

Vanaf 7.13.0 opent **Observability** in de kopbalk de pagina's die laten zien hoe het met de instantie gaat en wat er is gebeurd. Er wordt daar niets ingesteld: dat blijft onder **Instellingen**. Vanaf 7.14.0 staan ze in vijf groepen:

| Groep | Pagina | Wat ze toont |
|---|---|---|
| **Overzicht** | [**Samenvatting**](summary.html) | Wat aandacht nodig heeft, de jobs van een periode en het systeem in één oogopslag |
| | [**Jobs**](jobs.html) | De jobs die nu gepland zijn, lopen en wachten, en die welke in een periode eindigden |
| | [**Topologie**](topology.html) | De controllernodes, de runners en de builders, en hoe elk verbonden is |
| | [**Status**](status.html) | De gezondheid van de instantie en de systemen waarvan ze afhankelijk is |
| **Inzichten** | [**Formulierruns**](insights.html#form-runs) | Hoe vaak elk formulier draait, hoeveel runs slagen en hoelang ze duren |
| | [**Hostwijzigingen**](insights.html#host-changes) | Wat de jobs op elke host wijzigden |
| | [**Hostfouten**](insights.html#host-failures) | Wat er op elke host mislukte, en waarom |
| | [**Goedkeuringen**](insights.html#approvals) | Hoe elke goedkeuring eindigde, wie besliste en hoelang de job wachtte |
| **Resources** | [**Rekenkracht**](resources.html#compute) | De CPU die de server gebruikt |
| | [**Geheugen**](resources.html#memory) | Het geheugen dat de server gebruikt |
| | [**Netwerk**](resources.html#network) | De HTTP-verzoeken die de server krijgt en doet |
| | [**Opslag**](resources.html#storage) | De schijfruimte, en de grootte van elke persistente map |
| **Verbindingen** | [**Repositories**](connections.html#repositories) | De pulls en pushes, en waarom sommige mislukten |
| | [**Runners**](connections.html#runners) | Of de runners de jobs bijhouden |
| | [**Builders**](connections.html#builders) | Hetzelfde voor de builders |
| | [**Meldingen**](connections.html#notifications) | De verstuurde meldingen, die welke niet werden verstuurd, en waarom |
| **Logboeken** | [**Auditlogboek**](audit-log.html) | Wie wat heeft gewijzigd, en of dat was toegestaan |
| | [**Serverlog**](../production/logs.html#the-server-log-page) | Het eigen log van de server, voor het oplossen van problemen |

In 7.13 waren er **Samenvatting**, **Topologie**, **Resources** (één pagina), **Status** en de twee logboeken. Vóór 7.13.0 stonden **Status**, **Auditlogboek** en **Serverlog** onder **Instellingen**.

---

## Wie ze ziet

Elke pagina heeft een [rolinstelling](../repositories/role-options.html) nodig:

| Rolinstelling | Wat ze opent |
|---|---|
| `showObservability` | Elke pagina behalve de twee logboeken |
| `showAuditLog` | **Auditlogboek** |
| `showLogs` | **Serverlog** |

`showSettings` opent ze allemaal behalve **Serverlog**, waarvoor altijd `showLogs` nodig is. Een gebruiker die niet de jobs van elke gebruiker mag zien (`showAllJobLogs`), ziet op **Samenvatting**, **Jobs**, de pagina's van Inzichten en **Meldingen** alleen de eigen jobs, en de jobs die wachten op een goedkeuring die deze gebruiker mag geven.

---

## De periode

Vanaf 7.14.0 kiest een keuzelijst naast de titel de dagen die een pagina toont. **Topologie** en **Status** hebben er geen, omdat ze tonen hoe het nu is:

| Keuze | Wat ze omvat |
|---|---|
| **Vandaag** | Sinds middernacht; een pagina opent hierop |
| **Deze week**, **Vorige week** | Een week begint op maandag |
| **Deze maand**, **Vorige maand** | Een kalendermaand |
| **Laatste 90 dagen** | Elke bewaarde dag, dus het aantal volgt hoelang de gegevens van die pagina worden bewaard, hooguit 365 dagen |

De dagen zijn die van de tijdzone in je [voorkeuren](../profile/preferences.html). Alleen **Serverlog** telt ze in de tijdzone van het log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Kaarten, grafiek en tabel

De pagina's met een periode lees je op dezelfde manier, behalve **Samenvatting** en **Jobs**, die een eigen indeling hebben:

* **De kaarten** bevatten de cijfers van de periode, vergeleken met de vorige periode. Een periode die nog niet voorbij is, wordt vergeleken met hetzelfde deel van de vorige, dus deze week tot nu met vorige week tot hetzelfde moment. Een streepje betekent dat de vorige periode niet volledig is bewaard.
* **De grafiek** heeft een staaf voor elke dag, of voor elk uur als de periode één dag is. Een klik op een staaf beperkt de kaarten en de tabel daartoe. Op **Rekenkracht**, **Geheugen**, **Netwerk**, **Runners** en **Builders** toont een klik op een dag ook de uren ervan, en **Alle dagen** gaat terug.
* **Een rij** van de pagina's van Inzichten, **Repositories** en **Meldingen** is ook aanklikbaar: de kaarten en de grafiek tonen dan alleen die rij.
* Een tweede klik op dezelfde staaf of rij, een klik ernaast of Escape toont weer de hele periode.
* **Het zoeken** kijkt in elke kolom, en een klik op de kop van een kolom opent haar [menu](../jobs/#the-jobs-page), om te sorteren en te filteren.
* **Kolommen** verbergt en toont kolommen, en **Exporteer CSV** slaat de rijen op die het zoeken en de filters overlaten.

De pagina's van Inzichten en **Meldingen** lezen hooguit de laatste 1000 rijen van de periode, en zeggen het als er meer zijn: kies een kortere periode voor de andere. **Formulierruns** heeft die limiet niet.

---

## Hoelang de gegevens worden bewaard

Wat de pagina's tonen, komt van verschillende plaatsen, elk met een eigen maximale leeftijd:

| Pagina's | Bewaard |
|---|---|
| **Samenvatting**, **Jobs**, **Formulierruns**, **Hostwijzigingen**, **Hostfouten** | Zolang als de jobs: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), standaard 90 dagen |
| **Goedkeuringen**, de pagina's van Resources, de pagina's van Verbindingen | 90 dagen, vastgelegd vanaf 7.14.0 |
| **Auditlogboek** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), standaard 365 dagen |
| **Serverlog** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), standaard 90 dagen |

---

## Uitschakelen

Vanaf 7.14.0 verbergt de schakelaar **Observability** onder **Instellingen > Uiterlijk > Links** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), standaard aan) de pagina's voor iedereen, ook voor admins. Dat geldt zonder herstart.

De twee logboeken blijven voor wie ze mag lezen, en de link in de kopbalk heet dan **Logs**. Zolang de schakelaar uit staat, wordt er niets toegevoegd aan de geschiedenis van de goedkeuringen, de resources en de verbindingen. Wat eerder is vastgelegd, verdwijnt nog steeds na 90 dagen.

---

## Voor andere tools

Een monitoringsysteem, een tracingtool of een SIEM krijgt zijn gegevens zonder deze pagina's:

| Pagina | Wat ze toont |
|---|---|
| [Monitoring](../production/monitoring.html) | Health probes en Prometheus-metrics |
| [Tracing](../production/tracing.html) | Een OpenTelemetry-trace van elke job |
| [Syslog](../production/logs.html#syslog) | Het serverlog en de auditregels, verstuurd zodra ze worden geschreven |
