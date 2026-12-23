---
layout: default
title: "Wie een rol krijgt"
parent: "Rollen"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Wie een rol krijgt
{: .no_toc }

Gebruikers en groepen, lokaal of extern, in een rol noemen
{: .fs-6 .fw-300 }

---

Voor beheerders: hoe een rol zijn leden vindt, op bron en naam.

Een rol noemt zijn leden met hun bron en hun naam, en een gebruiker krijgt elke rol die hem of een van zijn groepen noemt.

| Prefix | Noemt | Koppeling |
|---|---|---|
| `local/` | Een lokale gebruiker of groep | [Lokale accounts](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Een LDAP-gebruiker op zijn gebruikersnaam, een groep op zijn CN, beide hoofdlettergevoelig | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Een Microsoft Entra ID-gebruiker op zijn UPN, een groep op zijn object-id (aanbevolen) of weergavenaam | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Een OIDC-gebruiker op zijn `preferred_username`, een groep zoals de groups-claim van de provider hem geeft | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, de Entra ID-prefix van vóór 7.3, werkt nog net als `entraid/`, verouderd en verwijderd in 8.0; de app schrijft `entraid/`. Een [JWT](../../authentication/jwt.html)-bearertoken wordt gematcht als een OIDC-aanmelding. Hoe een aanmelding de groepen van een gebruiker vindt, staat in [Van gebruiker naar rollen](../../authentication/#from-user-to-roles), en de weergaven [Account](../../profile/account.html) en [Rechten](../../profile/permissions.html) van het profiel tonen elke gebruiker wat hij kreeg.
