---
layout: default
title: Je profiel
nav_order: 4
description: Je account, voorkeuren, wachtwoord, rechten, goedkeuringen en API-tokens
has_children: true
has_toc: false
permalink: /profile/
translated_from: 39a0cb71e45ba689dc18f3b0baac828be95222cb
---

# Je profiel
{: .no_toc }

Je account, voorkeuren, wachtwoord, rechten, goedkeuringen en API-tokens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor elke gebruiker: je eigen account, voorkeuren, wachtwoord, rechten, goedkeuringen en API-tokens.

Open je profiel via de avatar rechtsboven: **Profiel**.

---

## Een weergave openen

Het linkermenu toont de weergaven van het profiel in alfabetische volgorde. Elke weergave heeft een eigen adres, zodat je er rechtstreeks naar kunt linken:

| Weergave | Adres |
|---|---|
| Account | `/profile/account` |
| API-tokens | `/profile/token` |
| Goedkeuringen | `/profile/approvals` |
| Wachtwoord | `/profile/password` |
| Rechten | `/profile/permissions` |
| Voorkeuren | `/profile/preferences` |

`/profile` alleen opent de eerste weergave van het menu. Weergaven die je rollen niet toestaan, zijn verborgen; hun adres opent in plaats daarvan de eerste weergave. **API-tokens** wordt alleen getoond wanneer een van je rollen de roloptie `allowApiTokens` heeft.

Vanaf 7.12.0 draagt **Goedkeuringen** je goedkeuringen over aan een andere gebruiker tijdens je afwezigheid: zie [Goedkeuringen](approvals.html).

---

## In deze sectie

Elk onderwerp staat op een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Account](account.html) | Als wie je bent aangemeld |
| [Voorkeuren](preferences.html) | Taal, thema, datums, menubreedte en bureaubladmeldingen |
| [Wachtwoord](password.html) | Het wachtwoord van een lokaal account wijzigen |
| [Rechten](permissions.html) | Wat je rollen je toestaan |
| [API-tokens](api-token.html) | Een token maken voor scripts en AI-agents |
