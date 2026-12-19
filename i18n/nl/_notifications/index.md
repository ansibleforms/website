---
layout: default
title: Meldingen
nav_order: 1
permalink: /notifications/
translated_from: 88763d0ad478a07ded674cf26098f2d275df30e2
---

# Meldingen
{: .no_toc }

Wat AnsibleForms wie vertelt, wanneer, en waarheen het dat stuurt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat er verstuurd wordt

AnsibleForms vertelt op drie manieren over jobs: een mail of kanaalbericht dat een formulier vraagt, een goedkeuringsverzoek, en wat in de app zelf verschijnt.

| Wat | Wanneer | Aan wie | Ingesteld in |
|---|---|---|---|
| [Jobmeldingen](jobs.html) | Een job eindigt, of er gebeurt iets mee (gestart, goedgekeurd, verwijderd...) | De `recipients` en `channels` van het formulier | De `notifications` van het formulier |
| [Goedkeuringsverzoeken](approvals.html) | Een job wacht op goedkeuring, bij elke fase; een kort vervolgbericht zodra de fase beslist is | De `notifications` en `channels` van de goedkeuring | De `approval` van het formulier |
| [De bel](in-the-app.html#the-bell) | Er wacht iets op je: een gepauzeerde job, een goedkeuring, een runner, een mislukte pull | Jij, in de kop | Niets: hij volgt je rollen |
| [Bureaubladmeldingen](in-the-app.html#desktop-notifications) | Een job die je startte eindigt, een job wacht op je goedkeuring | Jij, in deze browser | **Profiel > Voorkeuren** |

---

## Waarheen het gestuurd wordt

Mails en kanaalberichten gaan via de [meldingskanalen](../notification-channels.html) die een admin toevoegt onder **Verbindingen > Meldingen**: mailservers, Microsoft 365, Slack, Microsoft Teams, Telegram en webhooks. Een formulier noemt ze bij naam. Ze kunnen ook in een repository of in de config seed staan: zie [Als code](as-code.html).

Een melding die niet verstuurd kan worden, wordt in de log geschreven; ze laat nooit een job of een goedkeuring mislukken.

---

## In deze sectie

| Pagina | Wat ze behandelt |
|---|---|
| [Meldingskanalen](../notification-channels.html) | De mailservers en chatkanalen, een pagina per type |
| [Jobmeldingen](jobs.html) | De `notifications` van een formulier: wie over zijn jobs hoort, en wanneer |
| [Goedkeuringsverzoeken](approvals.html) | Om goedkeuring vragen, Goedkeuren en Afwijzen vanuit het bericht, het vervolgbericht |
| [In de app](in-the-app.html) | De bel en bureaubladmeldingen |
| [Als code](as-code.html) | De kanalen in een repository of in de config seed |
