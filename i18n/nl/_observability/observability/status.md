---
layout: default
title: "Status"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Status
{: .no_toc }

De gezondheid van de instantie en de systemen waarvan ze afhankelijk is
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Controles

De pagina **Status**, onder **Observability > Overzicht**, laat gebruikers met de rolinstelling `showSettings` of `showObservability` zien hoe het met de instantie gaat. Ze leest alleen, dus het vernieuwen ervan verstuurt nooit mail en start nooit een job. Ze heeft twee tabbladen, en het aantal problemen staat op het label van het tabblad **Controles**.

Elke controle is groen (gezond), oranjegeel (vraagt aandacht) of rood (een probleem), met de details als je de rij uitklapt:

| Controle | Waar ze naar kijkt |
|-------|------------------|
| Databaseverbinding | De database antwoordt |
| Databasegebruiker | Oranjegeel als de gebruiker rechten heeft op elke database, zoals `root`, in plaats van alleen op `AnsibleForms.*` |
| Databaseschema | Elke tabel, kolom en index van deze versie bestaat, en welke patch mislukte als dat niet zo is; oranjegeel als alleen een index ontbreekt |
| Planner | Een worker voert de systeemtaken uit, en geen ervan is gestopt met plannen |
| Nodes | De processen in de database, oranjegeel als ze verschillende versies draaien |
| Jobs | Lopende jobs en jobs die op goedkeuring wachten, oranjegeel als een job langer dan 24 uur draait |
| Back-uptools | De dumpopdracht van [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) bestaat, en de versie ervan |
| Laatste back-up | Oranjegeel als er geen is of de nieuwste meer dan twee dagen oud is, rood als die geen bruikbare dump heeft |
| Designer-vergrendeling | Wie de designer-vergrendeling heeft, oranjegeel als die langer dan 8 uur wordt vastgehouden |
| Repositories | Rood als een repository is mislukt of geen werkboom op schijf heeft |
| Configuratie-seed | Het bestand van de [config seed](../seed/) is leesbaar en te parsen, en de laatste herlaadbeurt werkte |
| Secret stores | Elke secret store antwoordt, oranjegeel als het token van een HashiCorp Vault binnen 7 dagen verloopt |
| Runners | Elke runner antwoordt en kan jobs draaien, oranjegeel als er geen is of geen standaard-AnsibleForms-runner |
| Serverexpressies | Oranjegeel als [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) `legacy` is |
| Geheimen | Oranjegeel als `ENCRYPTION_SECRET` de openbare standaardwaarde is of `ACCESS_TOKEN_SECRET` niet is ingesteld |
| LDAP | De servers van elke ingeschakelde LDAP-directory zijn bereikbaar, zonder zich erbij aan te melden. Oranjegeel als een van meerdere niet antwoordt of een TLS-certificaat binnen 14 dagen verloopt, rood als het verlopen is |
| Jobopslag | De grootte van de jobtabellen, oranjegeel boven 1 GB als er geen bewaartermijn voor jobs is ingesteld |
| Schrijfbare mappen | Naar elke geconfigureerde map kan worden geschreven |
| Schijfruimte | De schijf met de back-ups, oranjegeel vanaf 85% gebruikt en rood vanaf 95% |

Een repository, een secret store of een runner die is uitgeschakeld, wordt vanaf 7.13.0 niet gecontroleerd: de details van de rij noemen hem.

---

## Informatie

Feiten over de instantie zonder oordeel, het eerste waar een supportgesprek om vraagt: de AnsibleForms-versie, de basis-URL, de databaseversie en -host, de configuratiebron, de config seed, de instellingen voor de bewaartermijn, de authenticatiemethoden, de server van het actieve [mailkanaal](../notification-channels.html), het logniveau en -pad, de uptime, de tijdzone, de Node.js-versie en het platform.

De pagina leest `/api/v2/health`, waarvoor een aangemelde gebruiker met `showSettings` of `showObservability` nodig is. Gebruik voor een monitoringsysteem in plaats daarvan de probes en de metrics van [Monitoring](../production/monitoring.html).
