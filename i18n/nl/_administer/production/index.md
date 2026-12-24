---
layout: default
title: "Draaien in productie"
nav_order: 1
permalink: /production/
translated_from: 9d4d9def9f79603cb8b589a5b934105af42b6560
---

# Draaien in productie
{: .no_toc }

Publiceer, back-up en monitor een instantie waarvan mensen afhankelijk zijn
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Voordat je live gaat

Met de standaardwaarden draait een instantie snel, maar een aantal ervan is alleen bedoeld om eens rond te kijken. AnsibleForms logt bij het opstarten een waarschuwing `[SECURITY]` als `ENCRYPTION_SECRET` of `ACCESS_TOKEN_SECRET` niet is ingesteld, en de pagina **Status** rapporteert over de back-ups, de instellingen voor de bewaartermijn en de expressie-sanitizer.

---

## Checklist voor productie

Loop deze punten één keer door voordat gebruikers van de instantie afhankelijk zijn, en opnieuw na een grote upgrade:

| Punt | Wat te doen | Details |
|------|------------|---------|
| Adminwachtwoord | Wijzig het wachtwoord van het lokale adminaccount | [Hardening](../security/hardening.html#the-admin-account) |
| Versleutelingsgeheim | Stel [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) in voordat je een referentie opslaat | [Versleutelingssleutels](../security/secrets.html#the-two-master-secrets) |
| Tokengeheim | Stel [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) in, zodat sessies een herstart overleven | [Versleutelingssleutels](../security/secrets.html#the-two-master-secrets) |
| HTTPS | Handel TLS af met je eigen certificaat, niet met het voorbeeldcertificaat | [HTTPS](../security/https.html) |
| Reverse proxy | Publiceer de instantie achter een proxy, optioneel onder [`BASE_URL`](../customization/server.html#env_BASE_URL) | [Reverse proxy](reverse-proxy.html) |
| Schema-endpoint | Zet [`ALLOW_SCHEMA_CREATION`](../customization/server.html#env_ALLOW_SCHEMA_CREATION) op `0` zodra het schema bestaat | [Hardening](../security/hardening.html#the-database) |
| Uitgaande aanroepen | Beperk REST-expressies met [`REST_DENIED_HOSTS`](../customization/security.html#env_REST_DENIED_HOSTS) | [Hardening](../security/hardening.html#expressions-and-outbound-calls) |
| Optionele functies | Laat MCP en de chatassistent uit, tenzij je ze gebruikt | [Hardening](../security/hardening.html#optional-features) |
| Back-ups | Controleer of de nachtelijke back-up werkt, en kopieer hem van de host af | [Back-ups](backups.html) |
| Bewaartermijn | Bepaal hoe lang jobs en auditregels worden bewaard | [Logs](logs.html#retention) |

---

## In deze sectie

Elk onderwerp heeft een eigen pagina; het beveiligen van de instantie wordt behandeld onder [Hardening](../security/hardening.html):

| Pagina | Wat er aan bod komt |
|---|---|
| [Netwerk](../network.html) | Een reverse proxy vóór AnsibleForms, en HTTPS |
| [Back-ups](backups.html) | Nachtelijke back-ups, wat ze bevatten, terugzetten, en wat je verder moet bewaren |
| [De observability-pagina's](../observability/) | Hoe het nu met de instantie gaat, en wat er is gebeurd |
| [Serverlog](logs.html) | Logbestanden, syslog, en hoe lang jobs en auditregels worden bewaard |
| [Schalen](scaling.html) | Meerdere controller-nodes met een worker; de runner heeft een eigen sectie, [AnsibleForms-runner](../rte/runner/) |
| [Monitoring](monitoring.html) | Health probes voor een load balancer of Kubernetes, en Prometheus-metrics |
| [Tracing](tracing.html) | Een OpenTelemetry-trace van elke job, voor Jaeger of Grafana Tempo |
| [Onderhoud](../maintenance.html) | De taken die AnsibleForms zelf uitvoert, en het opruimen van oude jobs |
