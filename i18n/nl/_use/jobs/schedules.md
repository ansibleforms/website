---
layout: default
title: "Planningen"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Planningen
{: .no_toc }

Voer een formulier later uit, volgens een cron of een rrule, en beheer elke planning
{: .fs-6 .fw-300 }

---

Voor iedereen die een formulier wil laten draaien zonder erbij te zijn: wat een planning is, en wie er een mag maken.

---

## Wat een planning is

Een planning voert een formulier vanzelf uit, met de waarden waarmee ze is gemaakt: één keer op een vast tijdstip, of telkens opnieuw. Elke run is een gewone [job](./), met een eigen status en uitvoer.

Je maakt er een vanuit een formulier, met het pijltje naast **Verzenden**, of onder **Jobs > Gepland**. Wat je mag doen, hangt af van je [rolinstellingen](../repositories/role-options.html):

| Rolinstelling | Wat ze toestaat |
|---|---|
| `allowPlannedJobs` | **Later uitvoeren**: plan voor jezelf één uitvoering van een formulier |
| `allowScheduledJobs` | Elke planning maken, zien en wijzigen, eenmalig en terugkerend: een instelling op adminniveau (zie [de waarschuwing](schedules/creating.html#the-form-actions)) |

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Een formulier plannen](schedules/creating.html) | Voer een formulier later uit, of telkens opnieuw, vanuit het formulier zelf |
| [De pagina met planningen](schedules/list.html) | Alle planningen in één lijst, en de pagina van elke planning |
| [Timing en einde](schedules/timing.html) | Op een cron, op een herhalingsregel of eenmalig, en wanneer ze stopt |
| [Hoe een planning draait](schedules/running.html) | De wachtrij, de gebruiker als wie een run draait, en de job die hij maakt |
| [Geplande uitvoeringen](schedules/planned-runs.html) | Wat Later uitvoeren doet: één run van een formulier, als de gebruiker die hem plande |
| [In git en de API](schedules/as-code.html) | Planningen die in een git-repository worden bewaard, en hun velden in de API |
