---
layout: default
title: "Auditlogboek"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Elke regel heeft een tijdstip, de actor (een gebruiker, of de applicatie zelf voor haar eigen taken), het IP-adres van de client, de actie, het doel en de uitkomst: `success`, `failure` of `denied`. De pagina filtert op actor, actie, uitkomst en, vanaf 7.7.0, een jaar, maand of dag, en **Downloaden** slaat de regels op als CSV-bestand. Gebruikers met de rolinstelling `showSettings` of `showAuditLog` kunnen haar openen.

Het IP-adres is het adres dat AnsibleForms ziet, en dat is dat van de proxy als het erachter draait. Stel [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) in op het aantal of de adressen van je proxy's, en AnsibleForms legt dan het clientadres vast dat de proxy in `X-Forwarded-For` meldt; zie [Reverse proxy](../production/reverse-proxy.html).

---

## Buiten de instantie bewaren

Om het audittrail buiten de instantie te bewaren, voor een SIEM, voeg je een syslogserver toe die de auditregels ontvangt (zie [Syslog](../production/logs.html#syslog)). Elke regel wordt verstuurd zodra hij ontstaat, als één regel `audit {...}` met de regel als JSON, ongeacht het niveau van de server. De syslogkopie wordt niet verwijderd door de [bewaartermijn](../production/logs.html#retention), en ook niet vervangen door het terugzetten van de database.
