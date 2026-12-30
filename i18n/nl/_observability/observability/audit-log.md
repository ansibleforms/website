---
layout: default
title: "Auditlogboek"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Auditlogboek
{: .no_toc }

Wie wat heeft gewijzigd, en of dat was toegestaan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Audittrail

De pagina **Auditlogboek** (onder **Observability > Logboeken**) legt vast wie wat heeft gewijzigd, een vraag die de logbestanden slecht beantwoorden. Ze legt vast:

* elke wijziging via de API (`POST`, `PUT`, `PATCH`, `DELETE`), inclusief pogingen die met 401 of 403 zijn geweigerd
* aanmeldingen, met de gebruikersnaam die werd geprobeerd
* gebeurtenissen van de applicatie zelf, zoals nachtelijke back-ups, verwijderde back-ups, opgeschoonde jobs en toepassingen van de config seed

Elke regel heeft een tijdstip, de actor (een gebruiker, of de applicatie zelf voor haar eigen taken), het IP-adres van de client, de actie, het doel en de uitkomst: `success`, `failure` of `denied`. Het pijltje van een rij toont het doel en de details zoals ze zijn opgeslagen. Regels kunnen vanaf de pagina niet worden gewijzigd of verwijderd. Gebruikers met de rolinstelling `showSettings` of `showAuditLog` kunnen haar openen.

Het IP-adres is het adres dat AnsibleForms ziet, en dat is dat van de proxy als het erachter draait. Stel [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) in op het aantal of de adressen van je proxy's, en AnsibleForms legt dan het clientadres vast dat de proxy in `X-Forwarded-For` meldt; zie [Reverse proxy](../production/reverse-proxy.html).

---

## Het auditlogboek lezen

Vanaf 7.14.0 toont de pagina de regels van de [periode](./#the-period) die naast de titel is gekozen, vandaag bij het openen. De kaarten vergelijken de periode met de vorige:

| Kaart | Wat ze toont |
|---|---|
| **Vermeldingen** | De regels van de periode |
| **Gebruikers** | Van hoeveel verschillende gebruikers ze zijn |
| **Mislukt** | De acties die mislukten |
| **Geweigerd** | De acties die werden geweigerd |

De grafiek toont de regels per uitkomst, en een klik op een dag toont alleen die dag. De dagen en de tijden staan in de tijdzone van je [voorkeuren](../profile/preferences.html).

Het zoeken vindt de regels die elk van de getypte woorden in een van de kolommen hebben. Een klik op de kop van een kolom sorteert erop, of filtert: **Tijd** op een eerste en een laatste dag, die dan de periode vervangen, en **Gebruiker**, **Actie** en **Resultaat** op een waarde.

**Kolommen** verbergt kolommen, en **Exporteer CSV** slaat elke regel op die het zoeken en de filters overlaten, niet alleen de getoonde pagina. Tot en met 7.13 stonden de filters boven de tabel, met een jaar, een maand en een dag in plaats van de periode, en heette de knop **Downloaden**.

Een script krijgt hetzelfde bestand van `/api/v2/audit/download`, en de aantallen van de kaarten en de grafiek, vanaf 7.14.0, van `/api/v2/audit/summary`.

---

## Buiten de instantie bewaren

Om het audittrail buiten de instantie te bewaren, voor een SIEM, voeg je een syslogserver toe die de auditregels ontvangt (zie [Syslog](../production/logs.html#syslog)). Elke regel wordt verstuurd zodra hij ontstaat, als één regel `audit {...}` met de regel als JSON, ongeacht het niveau van de server. De syslogkopie wordt niet verwijderd door de [bewaartermijn](../production/logs.html#retention), en ook niet vervangen door het terugzetten van de database.
