---
layout: default
title: "Goedkeuringen"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Goedkeuringen
{: .no_toc }

Keur de jobs die op je wachten goed of wijs ze af, en draag je goedkeuringen over als je weg bent
{: .fs-6 .fw-300 }

---

Voor iedereen die jobs goedkeurt: wat er op je wacht, en wie antwoordt als je weg bent.

---

## Hoe goedkeuringen werken

Een formulier kan om een goedkeuring vragen voordat het draait, of tussen twee van zijn stappen. De job ervan wacht dan tot de mensen die het formulier noemt, hebben geantwoord, en gaat met hun antwoord verder of eindigt.

Je kunt in de app antwoorden, of beginnen vanuit een bericht: vanaf 7.12.0 heeft een verzoek in Slack, Microsoft Teams, Telegram of je mail **Goedkeuren** en **Afwijzen**. Met een [Slack-app](../notification-channels/slack.html#voting-from-slack) stem je in Slack zelf; de andere openen de job in AnsibleForms, waar je bevestigt (zie [Waar je kunt antwoorden](approvals/answering.html#where-you-can-answer)).

Als je weg bent, laat een delegatie iemand anders voor je antwoorden. Hoe een formulier om een goedkeuring vraagt, staat op [Goedkeuringspunten](../forms/approval.html), voor wie de formulieren bouwt.

---

## Wat een goedkeuring kan

Release 7.12.0 bracht dit allemaal. Het formulier bepaalt de goedkeurders, de fasen en de tijdslimiet; de rest is er voor elke goedkeuring:

| Wat | Wat het voor jou betekent | Meer lezen |
|---|---|---|
| **Meerdere goedkeurders (quorum)** | De job wacht tot genoeg verschillende mensen hebben goedgekeurd, zoals 2 van de 3 | [Meerdere goedkeurders](../forms/approval.html#several-approvers) |
| **Fasen** | De ene groep keurt na de andere goed, elke fase met eigen goedkeurders en een eigen quorum | [Goedkeurders en fasen](../forms/approval.html#approvers-and-stages) |
| **Groepen en gebruikers** | Goedkeurders worden per groep of per gebruiker genoemd, naast per rol | [Goedkeurders en fasen](../forms/approval.html#approvers-and-stages) |
| **Tijdslimiet** | Als niemand op tijd beslist, wordt de job vanzelf afgewezen, of goedgekeurd | [Een tijdslimiet](../forms/approval.html#a-time-limit) |
| **Delegatie** | Een gebruiker, een groep of een rol antwoordt voor je als je weg bent | [Je goedkeuringen delegeren](approvals/delegating.html) |
| **Antwoorden vanuit een bericht** | Slack, Teams, Telegram en mail bevatten **Goedkeuren** en **Afwijzen** | [Waar je kunt antwoorden](approvals/answering.html#where-you-can-answer) |
| **Opmerkingen en stemmen** | Je zegt waarom, en de job toont wie heeft gestemd, wanneer en voor wie | [Wie heeft gestemd](approvals/answering.html#who-voted) |

Twee regels zorgen dat een tweede persoon meekijkt: vanaf 7.3.0 keur je geen job goed die je zelf hebt gestart, en vanaf 7.12.0 keur je geen twee fasen van dezelfde job goed. Een formulier kan elk van beide opheffen.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Een goedkeuring beantwoorden](approvals/answering.html) | Keur een job goed of wijs hem af in de app, in Slack, of vanuit een bericht in Teams, Telegram of je mail |
| [Je goedkeuringen delegeren](approvals/delegating.html) | Laat iemand anders voor je goedkeuren als je weg bent |
| [Delegaties beheren](approvals/managing.html) | Wie mag delegeren, en de delegaties van elke gebruiker |
