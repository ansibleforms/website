---
layout: default
title: "Serverlog"
nav_order: 7
translated_from: 70e56ce21316bdf449303ff8dc00f93c498dac19
---

# Serverlog
{: .no_toc }

Logbestanden, syslog, en hoe lang jobs en auditregels worden bewaard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Logbestanden

AnsibleForms schrijft twee dagelijks geroteerde logs naar [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), comprimeert oudere dagen en bewaart ze [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) dagen (standaard 90 sinds 7.6.0, daarvoor 30; `0` bewaart elk bestand; een wijziging op de instellingenpagina geldt meteen):

* `ansibleforms.<date>.log` : alles op [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) en hoger
* `ansibleforms.errors.<date>.log` : alleen fouten

De console, gelezen met `docker logs` of `kubectl logs`, heeft een eigen niveau, [`LOG_CONSOLE_LEVEL`](../customization/logging.html#env_LOG_CONSOLE_LEVEL). Beide staan standaard op `notice`, wat juist is voor productie; gebruik `info` of `debug` alleen tijdens het oplossen van problemen, en laat [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) uit. De niveaus kunnen op de instellingenpagina's zonder herstart worden gewijzigd.

De pagina **Serverlog** (onder **Observability > Logboeken**) toont het log aan gebruikers met de rolinstelling `showLogs`. Vanaf 7.7.0 kies je er een dag en haal je met **Downloaden** het hele log ervan op; de pagina zelf toont de laatste [`LOG_VIEW_LINES`](../customization/logging.html#env_LOG_VIEW_LINES) regels, standaard 1000.

---

## JSON-regels

Stel voor een logcollector zoals Loki, ELK of Splunk [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) in op `json`. Elke regel, op de console en in de bestanden, is dan één JSON-object in plaats van `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Veld | Inhoud |
|-------|---------|
| `time` | Het tijdstip, in ISO 8601 UTC |
| `level` | Het logniveau |
| `message` | Het bericht |
| `requestId` | Het verzoek waartoe de regel behoort, als hij werd geschreven tijdens het afhandelen ervan |
| `traceId` | De [trace](tracing.html) van de job waartoe de regel behoort, op de regels van de start van een getraceerde job (vanaf 7.13.0) |
| `role` | De rol van het proces, [`AF_ROLE`](scaling.html), of `all` als die niet is ingesteld |
| `host` | De hostnaam van de machine of container waarin het proces draait |

Elk verzoek krijgt een id: de header `X-Request-Id` die een reverse proxy meestuurde, of een nieuwe. Die wordt teruggegeven in de header `X-Request-Id` van het antwoord en meegenomen in elke regel die tijdens het afhandelen van het verzoek wordt geschreven (als `[req <id>]` in tekstregels), zodat een verzoek door het log kan worden gevolgd en met dat van de proxy kan worden vergeleken. Een wijziging op de instellingenpagina geldt meteen.

---

## Syslog

Syslogservers worden beheerd onder **Instellingen > Verbindingen > Syslog**, zodat een syslogserver of SIEM het log krijgt zodra het wordt geschreven. Je kunt meerdere servers toevoegen, en elke server heeft eigen instellingen:

| Instelling | Wat ze doet |
|---------|--------------|
| Ingeschakeld | Alleen ingeschakelde servers krijgen iets, zodat een server kan worden gepauzeerd zonder hem te verwijderen; **Inschakelen** en **Uitschakelen** in het rijmenu schakelen hem ook om |
| Protocol | `udp4` (standaard), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` of `unix-connect` |
| Host en poort | De server waarnaar wordt verstuurd, standaard poort `514`; een `unix`-protocol neemt in plaats daarvan een socketpad |
| Ontvangt | Het serverlog, de auditregels, of beide (de standaard voor een nieuwe server) |
| Niveau | Het laagste niveau van het serverlog dat hij krijgt, standaard `info`; auditregels worden altijd verstuurd |
| Formaat | `BSD` (RFC 3164, de standaard) of `RFC 5424` |
| App-naam | De naam die de regels dragen, standaard `AnsibleForms` |
| Bronhost | De hostnaam die de regels dragen, standaard `localhost` |

Een wijziging geldt op elke node zonder herstart, en de pagina van de server heeft een knop **Testbericht verzenden** die er een testbericht naartoe stuurt. Een server die onbereikbaar is, stopt nooit de applicatie: de fout wordt naar de console geschreven.

Vanaf 7.3.0 vereisen de syslogservers de volledige instellingenrechten, de rolinstelling [`showSettings`](../repositories/role-options.html): toegang tot alleen de verbindingsinstellingen is niet genoeg, omdat een syslogserver het serverlog en de auditregels ontvangt.

De variabelen `LOG_SYSLOG_*` van eerdere versies zijn sinds 7 verouderd. De eerste start die [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) ingesteld vindt, importeert ze eenmaal als de server `syslog`, die zoals voorheen het serverlog ontvangt, en negeert ze vanaf dan. Verwijder ze na die eerste start uit de omgeving, en beheer de server op de instellingenpagina.

---

## Bewaartermijn

Twee dagelijkse taken met een instelling voorkomen dat de database onbeperkt groeit:

| Variabele | Standaard | Draait om | Verwijdert |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Auditregels die ouder zijn dan dit |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Voltooide jobs die ouder zijn dan dit, met hun uitvoer |

`0` bewaart bij beide alles. Nog twee dagelijkse taken ruimen op: om 3:00 worden de opgeslagen refresh-tokens die ouder zijn dan 30 dagen, de verlopen tokenintrekkingen en de verlopen API-tokens verwijderd, en om 4:00 de [opgeslagen jobs](../jobs/stored-jobs.html) waarvan de vervaldatum voorbij is, of die niemand gebruikte gedurende [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) dagen (vanaf 7.7.0, standaard `0`: nooit). De tijden zijn in de tijdzone van [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), en de worker voert ze uit.

Dit zijn de standaardtijden. Sinds 7.8.0 is elk van deze taken een [systeemtaak](../jobs/system-tasks.html) onder **Jobs > Systeem**, waar een beheerder wijzigt wanneer ze draait, haar uitschakelt (vanaf 7.9.0) en elke run met haar resultaat ziet.

De joboutput is meestal de snelst groeiende tabel: de pagina **Status** meldt de grootte ervan en waarschuwt als die 1 GB overschrijdt zonder ingestelde bewaartermijn. Lopende jobs en jobs die op goedkeuring wachten, worden nooit verwijderd. Kies een bewaartermijn voor jobs die past bij je auditvereisten, en bewaar het audittrail minstens zo lang.
