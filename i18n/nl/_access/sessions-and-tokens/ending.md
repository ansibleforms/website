---
layout: default
title: "Eerder beëindigen"
parent: "Sessies en tokens"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Eerder beëindigen
{: .no_toc }

Een gebruiker afmelden, een token intrekken, of elke sessie in één keer beëindigen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: een token eindigt normaal wanneer het verloopt. Deze gebeurtenissen beëindigen het meteen, op elke app-node.

---

## Wat ze eerder beëindigt

Elke gebeurtenis beëindigt één aanmelding, één API-token, of alles wat de gebruiker heeft:

| Gebeurtenis | Wat er eindigt |
|-------|-----------|
| **Afmelden** | Alleen die aanmelding: haar access-token en haar refresh-token. De andere browsers en API-tokens van de gebruiker blijven werken |
| Een wachtwoordwijziging, door de gebruiker of door een admin | Elke sessie en elk API-token van de gebruiker, op elk apparaat |
| De schakelaar **Aanmelden toestaan** van een gebruiker uitgezet, of een lokale gebruiker verwijderd | Elke sessie en elk API-token van de gebruiker |
| **Sessies beëindigen** op de pagina van een [externe gebruiker](../users-and-groups/external.html) (LDAP of SSO) | Elke sessie en elk API-token van de gebruiker; hij kan zich opnieuw aanmelden, tenzij hij geblokkeerd is |
| **Intrekken** bij een API-token | Alleen dat ene API-token |

Een token van een provider voor [JWT-authenticatie](../authentication/jwt.html) is er geen van AnsibleForms: noch **Sessies beëindigen** noch intrekken beëindigt het. Zet je **Aanmelden toestaan** van de gebruiker uit, dan wordt het binnen 30 seconden geweigerd; anders blijft het geldig totdat het bij de provider zelf verloopt.

---

## Welke je gebruikt

Kies de kleinste ingreep die volstaat:

| Situatie | Wat te doen |
|---|---|
| Een gebruiker heeft ergens een browser open laten staan | Een LDAP- of SSO-gebruiker: **Sessies beëindigen**. Een lokale gebruiker: stel een nieuw wachtwoord in, op zijn pagina |
| Een gebruiker verlaat het bedrijf | Zet **Aanmelden toestaan** uit: zie [Een aanmelding blokkeren](../users-and-groups/blocking-a-sign-in.html) |
| Een API-token is uitgelekt | Gebruik **Intrekken**, op het tabblad **API-tokens** van de gebruiker, en maak een nieuw |
| Je weet niet wat er is uitgelekt | [Elke sessie in één keer beëindigen](#ending-every-session-at-once) |

Alleen een admin kan dit doen bij een account dat de rol admin noemt: zie [Accounts die admin geven](../users-and-groups/admin-accounts.html).

---

## Vanuit een script

Een script beëindigt zijn eigen API-token door zich ermee af te melden, bijvoorbeeld aan het einde van een pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

Het script van een beheerder toont de tokens van een gebruiker en trekt ze in, of beëindigt zijn sessies, met deze aanroepen:

| Aanroep | Wat het doet |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Toont de API-tokens van een lokale gebruiker, elk met zijn `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Trekt er een in |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | Dezelfde lijst voor een externe gebruiker, met `ldap`, `azuread` of `oidc` als bron |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Trekt er een in |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Beëindigt elke sessie en elk API-token van een externe gebruiker |

---

## Elke sessie in één keer beëindigen

[`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) wijzigen beëindigt bij de volgende start elke sessie en elk API-token van de instantie. Iedereen meldt zich opnieuw aan, en elk script heeft een nieuw API-token nodig. Zie [De ondertekeningssleutel](signing-key.html).
