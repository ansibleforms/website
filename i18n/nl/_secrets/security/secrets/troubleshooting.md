---
layout: default
title: "Problemen oplossen"
parent: "Versleutelingssleutels"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Problemen oplossen
{: .no_toc }

De meldingen bij de start, en wat je eraan doet
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de meldingen over de sleutel staan in het serverlog, die van de worker als `AF_ROLE` de server opsplitst. De meeste beginnen met `[SECURITY]`.

---

## De meldingen

Elke melding zegt of er iets is gewijzigd:

| Bericht | Wat te doen |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Alleen een waarschuwing. [Stel een sleutel in](encryption-secret.html#setting-it): de opgeslagen geheimen worden ermee opnieuw versleuteld |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | De server start niet, en er is niets gewijzigd. Zet `ENCRYPTION_SECRET_PREVIOUS` op de oude sleutel, of zet de oude sleutel terug |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | De rest van de melding zegt waarom. De geheimen hebben nog de oude sleutel |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Niets: het is gelukt |

---

## De sleutel is niet gewijzigd, maar de server weigert te starten

De waarde die de server bereikt, is dan niet de waarde die je denkt:

| Wat je controleert | Waarom |
|---|---|
| Aanhalingstekens om de waarde | `docker run --env-file` maakt ze deel van de sleutel |
| Een `$` in de waarde | Docker Compose vervangt het: zet de waarde tussen enkele aanhalingstekens |
| Een regeleinde aan het eind | Een `Secret` dat met `echo` is gemaakt, bevat er een: gebruik `printf '%s'` |
| Een ander bestand of `Secret` | De nieuwe container leest een ander dan voorheen |

Meer hierover staat op [Geheimen uit de omgeving](../../secrets-from-the-environment/troubleshooting.html).

---

## Elke aanmelding bij een ander systeem mislukt

LDAP, de runners en de repositories weigeren allemaal tegelijk hun wachtwoord als een node de geheimen met een andere sleutel leest:

- **Op slechts één node**: die heeft niet hetzelfde `ENCRYPTION_SECRET` als de andere.
- **Na een herstel**: de back-up is met een andere sleutel gemaakt, zie [Een back-up herstellen](backups-and-loss.html#restoring-it).
- **`Invalid key length` in het log**: de sleutel bevat een letter met een accent, zie [Een goed geheim maken](encryption-secret.html#making-a-good-one).
