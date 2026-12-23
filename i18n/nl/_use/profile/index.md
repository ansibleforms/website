---
layout: default
title: "Je profiel"
nav_order: 7
has_children: true
has_toc: false
description: "Je account, voorkeuren, meldingen, wachtwoord, rechten, goedkeuringen en API-tokens"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# Je profiel
{: .no_toc }

Je account, voorkeuren, meldingen, wachtwoord, rechten, goedkeuringen en API-tokens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor elke gebruiker: je eigen account, voorkeuren, meldingen, wachtwoord, rechten, goedkeuringen en API-tokens.

Open je profiel via de avatar rechtsboven: **Profiel**.

---

## Een weergave openen

Het linkermenu toont de weergaven van het profiel in alfabetische volgorde. Elke weergave heeft een eigen adres, zodat je er rechtstreeks naar kunt linken:

| Weergave | Adres |
|---|---|
| Account | `/profile/account` |
| API-tokens | `/profile/token` |
| Goedkeuringen | `/profile/approvals` |
| Meldingen | `/profile/notifications` |
| Wachtwoord | `/profile/password` |
| Rechten | `/profile/permissions` |
| Voorkeuren | `/profile/preferences` |

`/profile` alleen opent de eerste weergave van het menu. Weergaven die je rollen niet toestaan, zijn verborgen; hun adres opent in plaats daarvan de eerste weergave. **API-tokens** wordt alleen getoond wanneer een van je rollen de rolinstelling `allowApiTokens` heeft, en **Meldingen** alleen wanneer er een `showJobs` heeft.

**Goedkeuringen** en **Meldingen** zijn nieuw in 7.12.0. **Goedkeuringen** draagt je goedkeuringen aan iemand anders over als je weg bent: zie [Je goedkeuringen delegeren](approvals/delegating.html).

---

## In deze sectie

Elk onderwerp staat op een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Account en wachtwoord](account.html) | Als wie je bent aangemeld, en het wachtwoord van een lokaal account wijzigen |
| [Voorkeuren](preferences.html) | Taal, thema, datums en menubreedte |
| [Meldingen](notifications.html) | Bureaubladmeldingen over je jobs, en welke jobs er een oproepen |
| [Rechten](permissions.html) | Wat je rollen je toestaan |
| [Goedkeuringen](approvals.html) | Keur jobs goed, en draag je goedkeuringen over als je weg bent |
| [API-token](api-token.html) | Een token maken voor scripts en AI-agents |
