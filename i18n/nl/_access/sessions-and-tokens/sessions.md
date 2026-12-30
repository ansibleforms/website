---
layout: default
title: "Browsersessies"
parent: "Sessies en tokens"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Browsersessies
{: .no_toc }

Hoe een sessie in leven blijft, hoelang ze duurt, en wanneer een nieuwe rol haar bereikt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat er tussen een aanmelding en een afmelding gebeurt.

---

## Hoe een sessie werkt

Een aanmelding, met een wachtwoord of via single sign-on, geeft de browser twee tokens:

| Token | Waarvoor hij dient | Geldig |
|---|---|---|
| Access-token | Wordt met elk verzoek meegestuurd | standaard `30m` |
| Refresh-token | Haalt een nieuw paar tokens op zodra het access-token is verlopen | standaard `24h`, en het werkt één keer |

1. De browser stuurt zijn access-token met elk verzoek mee.
2. Zodra dat token is verlopen, vraagt de browser met zijn refresh-token een nieuw paar aan en stuurt hij het verzoek opnieuw. De gebruiker merkt er niets van.
3. Het nieuwe refresh-token is weer de volle tijd geldig, dus een sessie die in gebruik is, eindigt niet.
4. Een browser die langer wegblijft dan het refresh-token geldig is, komt weer op de aanmeldpagina.

De tokens worden bewaard in de local storage van de browser: elk tabblad deelt de sessie, en de browser sluiten beëindigt haar niet. **Afmelden** wel.

---

## Hoelang ze duurt

Twee instellingen bepalen dit. Een wijziging die je opslaat in **Instellingen > Systeem > Beveiliging**, op het tabblad **Tokens** (**Algemeen**, op het tabblad **Authenticatie**, tot en met 7.13), geldt zonder herstart voor de tokens die vanaf dan worden uitgegeven:

| Instelling | Standaard | Wat ze bepaalt |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Hoelang een onderschept access-token bruikbaar is, en hoe snel een nieuwe rol de gebruiker bereikt |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Hoelang een inactieve browser aangemeld blijft |

Schrijf de eenheid bij het getal: `15m`, `8h` of `7d`. Een getal alleen wordt als milliseconden gelezen.

Dit meldt bijvoorbeeld een browser af na acht uur zonder gebruik, zodat gebruikers zich elke werkdag één keer aanmelden:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Een refresh-token wordt hoe dan ook na 30 dagen vergeten, door de [systeemtaak](../jobs/system-tasks.html) **Verlopen tokens verwijderen**. Een langere `ACCESS_TOKEN_REFRESH_EXPIRATION` houdt een inactieve browser dus hoogstens 30 dagen aangemeld.

---

## Wanneer een wijziging van rollen haar bereikt

De rollen en rolinstellingen van een sessie worden opnieuw bepaald telkens als de browser een nieuw paar tokens krijgt:

| Wat er veranderd is | Wanneer een aangemelde gebruiker ze krijgt |
|---|---|
| Een rol, in de app of in git | Bij het volgende nieuwe paar, dus binnen `ACCESS_TOKEN_EXPIRATION` |
| De groepen van een lokale gebruiker | Hetzelfde |
| De groepen van een LDAP- of SSO-gebruiker, in zijn directory of bij zijn provider | Bij zijn volgende aanmelding, omdat de groepen dan worden gelezen |

Een gebruiker die niet kan wachten, meldt zich af en weer aan. Om toegang meteen af te nemen, [beëindig je zijn sessies](ending.html).
