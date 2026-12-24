---
layout: default
title: "Chat-assistent"
nav_order: 3
has_children: true
has_toc: false
permalink: /chat/
translated_from: 5af0c6492608153788e4b947b7d5b97d7f1f28b9
---

# Chat-assistent
{: .no_toc }

Vul formulieren in en start ze via een gesprek
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders die hem inschakelen, en de gebruikers die ermee chatten: vul formulieren in en start ze via een gesprek.

Een chatknop op elke pagina opent een assistent die het juiste formulier vindt, om ontbrekende informatie vraagt, de eigen keuzes van het formulier als knoppen aanbiedt, en een samenvatting toont met een knop **Starten**. Een job start pas als de gebruiker daarop klikt.

---

## Hoe het werkt

De assistent communiceert via de server met het AI-model, en de server beantwoordt de verzoeken van het model met dezelfde formulier-engine als de browser:

```text
the user types           ->     controller      -> the AI model (Anthropic, OpenAI, ...)
                                   |                  asks for a tool
                                   v
                         catalog | resolve | relaunch preview | job status
                                   |   the same form engine as the browser and the MCP server,
                                   |   as the logged-in user, with their roles
                                   v
the page shows the reply, the choices, and a summary card with a Launch button
the user clicks Launch   -> AnsibleForms resolves the form again and launches exactly that payload, once
```

- **Aanroepen naar het model komen van de server**, nooit van de browser, dus de API-sleutel blijft op de server (zie [Providers](providers.html)).
- **Het model kan niets starten.** Het bereidt een eenmalige samenvatting voor; Starten controleert die opnieuw voordat er iets draait.
- **De gebruiker kiest de doelen.** Keuzes en verplichte namen komen van de gebruiker, nooit van het model.
- **"Ja" of "start" typen doet niets.** Alleen de knop start een job.
- **Je kunt om een proefrun vragen.** Vanaf 7.13.0 bereidt een verzoek als "test het eerst" een start in [check-modus](../jobs/actions.html#check-mode) voor, voor een gebruiker met `allowCheckMode`, en de samenvatting toont een badge **Check-modus**.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat het behandelt |
|---|---|
| [Inschakelen](switching-it-on.html) | De assistent inschakelen en er formulieren in aanbieden |
| [Providers](providers.html) | Het taalmodel achter de assistent, en proxy's |
| [Privacy en limieten](privacy-and-limits.html) | Wat het netwerk verlaat, en de limieten per gebruiker |
| [Opnieuw starten en audit](relaunching-and-audit.html) | Opnieuw starten vanuit de chat, het audittrail en de beperkingen |
