---
layout: default
title: "API-tokens"
parent: "Sessies en tokens"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# API-tokens
{: .no_toc }

Wie er een mag maken, hoelang het geldig is, en wiens rollen het heeft
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: bepaal welke gebruikers API-tokens mogen maken, en houd ze in het oog. Hoe een gebruiker er een maakt, staat in [API-token](../profile/api-token.html).

---

## Wie er een mag maken

Twee [rolinstellingen](../repositories/role-options.html) bepalen dit. Vanaf 7.7.0 hebben beheerders `allowApiTokens`, tenzij een van hun rollen het uitschakelt; alle anderen hebben een rol nodig die het geeft:

| Rolinstelling | Wat ze toestaat |
|---|---|
| `allowApiTokens` | API-tokens die een aantal dagen geldig zijn |
| `extendedTokenExpiration` | Daarmee ook tokens die nooit verlopen |

Geef ze alleen aan rollen die de API vanuit scripts nodig hebben, zoals een rol voor automatisering:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Een beheerder kan geen token voor iemand anders maken: een token wordt altijd door zijn eigen gebruiker gemaakt. Maak voor een pipeline een eigen lokale gebruiker met alleen de rollen die ze nodig heeft, en meld je als die gebruiker aan om het token te maken.

---

## Hoelang het geldig is

De gebruiker kiest het aantal dagen, tot hoogstens [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (standaard `90`); een langere aanvraag wordt daartoe ingekort.

Een token dat nooit verloopt, is 50 jaar geldig en kan net als elk ander worden beëindigd. `API_TOKEN_MAX_DAYS` verlagen verkort de tokens die al gemaakt zijn niet: trek de tokens in die te lang geldig zijn.

---

## Wat het maken ervan beschermt

Een API-token blijft langer geldig dan de sessie waaruit het is gemaakt, dus om er een te maken is meer nodig dan aangemeld zijn:

| Regel | Waarom |
|---|---|
| Een lokale of LDAP-gebruiker typt zijn wachtwoord opnieuw; een SSO-gebruiker meldt zich opnieuw aan bij de provider, hoogstens 10 minuten ervoor | Van een browser die open is blijven staan, kan niemand een token van maanden maken |
| Een API-token kan geen ander API-token maken | Een token kan zijn eigen geldigheid niet verlengen |
| Het token wordt één keer getoond | AnsibleForms kan het niet opnieuw tonen: een verloren token wordt ingetrokken, en er wordt een nieuw gemaakt |

---

## Wiens rollen het heeft

Een API-token handelt namens zijn gebruiker, met de rollen die die gebruiker nu heeft, niet die van de dag waarop het werd gemaakt. Een wijziging bereikt het binnen 30 seconden:

- **Een rol** die in de app of in git is gewijzigd.
- **De groepen van een lokale gebruiker**, zoals een beheerder ze instelt.
- **De groepen van een LDAP- of SSO-gebruiker**, zoals zijn laatste aanmelding ze vastlegde. Een groep die in de directory is gewijzigd, bereikt het token wanneer de gebruiker zich opnieuw aanmeldt.

Wat een script ermee doet, komt onder de naam van de gebruiker in het auditlogboek. Het wordt niet gevraagd de [disclaimer](../disclaimer.html) te accepteren.

---

## Zien wie er een heeft

Het tabblad **API-tokens** van de pagina van een gebruiker, onder **Instellingen > Toegang > Gebruikers**, toont zijn tokens, met wanneer elk is gemaakt, verloopt en voor het laatst is gebruikt. Een token dat lang niet is gebruikt, trek je het best in, met **Intrekken** in het menu van zijn rij.
