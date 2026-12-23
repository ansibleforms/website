---
layout: default
title: "Variabelen in een bestand"
parent: "Geheimen uit de omgeving"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variabelen in een bestand
{: .no_toc }

Schrijf een variabele op de plaats van een geheim, in de config seed of in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat `${VARIABLE}` in een bestand doet, en waar de regels van de seed en van een repository verschillen.

---

## Een variabele schrijven

Een variabele schrijf je als `${NAME}`, met letters, cijfers en `_` in de naam:

| Je schrijft | Wat er gebeurt |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | De waarde van de variabele is het wachtwoord |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Geen variabele: standaardwaarden bestaan niet |
| `password: $LDAP_BIND_PASSWORD` | Geen variabele: de accolades zijn nodig |

Kies namen die zeggen waar het geheim voor is, en die geen [instelling van de server](../customization/) zijn.

---

## De seed en een repository

De [config seed](../seed/) en de bestanden van een [git-repository](../repositories/config-as-code.html) lezen de variabelen met iets andere regels:

|  | Config seed | Git-repository |
|---|---|---|
| Waar `${VARIABLE}` wordt vervangen | In elke tekstwaarde | Alleen in de geheime velden, zoals `password`, `client_key` of `api_key`; elders blijft het staan zoals geschreven |
| Een leesbaar geschreven geheim | Aanvaard, dus let erop dat je een variabele gebruikt | Geweigerd, en genoemd in de pull-uitvoer |
| Een variabele die niet is ingesteld | De server weigert te starten, en noemt haar | Het item wordt geweigerd, en genoemd in de pull-uitvoer |
| De eigen variabelen van de server (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Kunnen worden gelezen | Geweigerd, zodat een bestand in git ze nooit kan lezen |

Een repository is strenger omdat er mogelijk meer mensen naar mogen pushen dan er de server mogen wijzigen.

---

## Het geheim in de app wijzigen

Als een item in git een geheim als variabele opgeeft, weigert de app een nieuwe waarde die op de pagina van dat object wordt getypt, omdat de volgende pull die ongedaan zou maken. [Wijzig de variabele](changing-a-secret.html), of het item in git.

Een geheim dat in een item in git is weggelaten, houdt de waarde die in de app is getypt.
