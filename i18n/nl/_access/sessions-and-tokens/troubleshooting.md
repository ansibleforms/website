---
layout: default
title: "Problemen oplossen"
parent: "Sessies en tokens"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Problemen oplossen
{: .no_toc }

Gebruikers die te vroeg worden afgemeld, en scripts die 401 als antwoord krijgen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: ga uit van wat de gebruiker of het script ziet.

---

## Gebruikers worden te vroeg afgemeld

| Wanneer het gebeurt | Waarom | Wat te doen |
|---|---|---|
| Na elke herstart | `ACCESS_TOKEN_SECRET` is niet ingesteld, dus elke start maakt een nieuwe sleutel | [Stel het in](signing-key.html#setting-it) |
| Na een nacht of een weekend | De browser was langer inactief dan het refresh-token geldig is | Verhoog [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| Af en toe, met meerdere controller-nodes | De nodes hebben niet hetzelfde `ACCESS_TOKEN_SECRET` | Geef ze allemaal hetzelfde |
| Meteen na het wijzigen van het wachtwoord | Een nieuw wachtwoord beëindigt elke sessie, ook deze | Niets: meld je aan met het nieuwe |
| Binnen seconden of minuten na elke aanmelding | Een geldigheidsduur zonder eenheid, gelezen als milliseconden | Schrijf `30m` of `24h`, niet alleen een getal |

---

## Een script krijgt 401 als antwoord

Het token wordt niet geaccepteerd. Controleer achtereenvolgens:

1. **Het is verlopen of beëindigd.** Het staat dan niet meer op het tabblad **API-tokens** van de gebruiker: maak een nieuw.
2. **De gebruiker heeft zijn wachtwoord gewijzigd, of is geblokkeerd.** Beide beëindigen al zijn API-tokens.
3. **`ACCESS_TOKEN_SECRET` is gewijzigd**, of is niet ingesteld en de app is herstart. Het tabblad kan het token nog tonen.
4. **De header klopt niet.** Die is `Authorization: Bearer <token>`, op één regel.

---

## Een token maken wordt geweigerd

| Bericht | Waarom |
|---|---|
| `Your role does not allow API tokens` | Geen van de rollen van de gebruiker geeft `allowApiTokens`, of een ervan zet het op `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Een SSO-gebruiker heeft in de laatste 10 minuten niet bij de provider bevestigd. Afmelden en weer aanmelden volstaat niet: gebruik **Nieuw token** in het profiel, dat de provider opnieuw om de aanmelding vraagt |
| `An API token cannot make another API token` | Het verzoek is verstuurd met een API-token, of met het token van een [JWT-provider](../authentication/jwt.html), in plaats van een sessie |

---

## Het antwoord is 429

Er zijn te veel aanmeldingen mislukt, of er kwamen te veel aanmeldverzoeken van één adres: het account of het adres wordt een tijdje tegengehouden. De limieten staan beschreven in [Hardening](../security/hardening.html).
