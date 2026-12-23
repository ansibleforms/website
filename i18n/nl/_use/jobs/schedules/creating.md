---
layout: default
title: "Een formulier plannen"
parent: "Planningen"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Een formulier plannen
{: .no_toc }

Voer een formulier later uit, of telkens opnieuw, vanuit het formulier zelf
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor iedereen van wie de rol het toestaat: de acties naast **Verzenden**, en wat elke actie vraagt.

---

## De acties van het formulier

Een formulier kan meer dan meteen uitvoeren: de keuzelijst naast de knop **Verzenden** bevat nog drie acties.

| Actie | Wat het doet | Rolinstelling |
|---|---|---|
| **Schedule (terugkerend)** | Maakt een planning die het formulier volgens een cron-expressie uitvoert | `allowScheduledJobs` |
| **Later uitvoeren (eenmalig)** | Maakt een planning die het formulier één keer uitvoert, op een datum en tijd die je kiest | `allowPlannedJobs` |
| **Store** | Slaat de veldwaarden op, om ze later weer in het formulier te laden | `allowStoredJobs` |

Een actie waarvan de rolinstelling uitstaat, wordt niet getoond. Het formulier wordt vóór elk van deze acties gevalideerd, net als bij **Verzenden**. Beide planningsacties maken een item aan onder **Jobs > Gepland**; **Store** maakt een item aan op de pagina **Opgeslagen invoer**. De zijbalk van de pagina [Jobs](../) opent ze onder **Toekomst**, als **Gepland** en **Opgeslagen**. De rolinstellingen staan beschreven in [Rolinstellingen](../../repositories/role-options.html).

{: .warning }
> Behandel `allowScheduledJobs` als een optie op adminniveau. De planningen zijn niet van de gebruiker die ze aanmaakte: elke gebruiker met de optie ziet alle planningen en kan ze wijzigen. Zo'n planning draait bovendien met adminrechten, voor elk formulier, ongeacht de eigen toegang van de maker. Ken haar alleen toe aan rollen die je als admin zou vertrouwen.

{: .note }
> **Later uitvoeren (eenmalig)** vereist alleen `allowPlannedJobs`. Het plant een uitvoering **als de gebruiker die het kiest**, ook als dat een admin is: de server controleert of de gebruiker het formulier mag uitvoeren, en de job draait als die gebruiker, met die gebruiker als eigenaar, wanneer het zover is (zie [Geplande uitvoeringen](planned-runs.html)).

---

## Een formulier plannen

Vul het formulier in, open daarna de keuzelijst naast **Verzenden** en kies een van de planningsacties.

- **Schedule (terugkerend)** opent **Planning aanmaken**: vul een **Naam** en een **Cron expressie** in (de standaard, `0 0 * * *`, draait elke dag om middernacht), en kies dan **Planning aanmaken**.
- **Later uitvoeren (eenmalig)** opent **Later uitvoeren**: vul een **Naam** in en kies de datum en tijd bij **Uitvoeren op**, en kies dan **Job plannen**.

De naam moet uniek zijn over alle planningen. De planning bewaart de naam van het formulier en een kopie van de extravars die het formulier op dat moment opleverde, als YAML; elke uitvoering gebruikt die kopie, dus bewerk haar op de pagina van de planning om te veranderen wat de job krijgt. Om haar in plaats daarvan met een rrule te timen, of haar een einde te geven, open je haar pagina en wijzig je haar tabblad **Planning**.

![Planningen](../../assets/screenshots/schedules.jpg)
