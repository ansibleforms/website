---
layout: default
title: "Hoe een planning draait"
parent: "Planningen"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Hoe een planning draait
{: .no_toc }

De wachtrij, de gebruiker als wie een run draait, en de job die hij maakt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en auteurs van playbooks: wat er gebeurt als het tijd is voor een planning.

---

## Als het zover is
{: #how-a-schedule-runs }

Is een planning aan de beurt, dan komt ze in de wachtrij, en de server start planningen uit de wachtrij één voor één, waarbij hij de wachtrij elke 10 seconden controleert.

- **Terugkerende** planningen slaan een run over zolang de vorige nog in de wachtrij staat of wordt gestart. Op de job zelf wordt niet gewacht: een job die langer duurt dan de tijd tussen twee runs, overlapt met de volgende.
- **Eenmalige** planningen draaien binnen een minuut na hun moment en worden daarna verwijderd (of bewaard, uitgezet, wanneer **Verwijderen na de run** uitstaat), ook wanneer ze met **Nu uitvoeren** zijn gestart.
- **Status** is `success` wanneer de job is gestart en `failed` wanneer dat niet lukte. Een `success` zegt alleen dat de job is gestart: open de job om te zien hoe hij eindigde.

Een planning die met `allowScheduledJobs` is gemaakt, draait als de ingebouwde gebruiker `Schedule Service` (type `schedule`) met de rol `admin`. Ze kan elk formulier uitvoeren, ongeacht de toegang van degene die de planning maakte, en `ansibleforms_user` in haar extravars beschrijft die gebruiker. Een [geplande uitvoering](planned-runs.html) draait in plaats daarvan als de gebruiker die haar plande.

De job krijgt ook een object `schedule`, zodat een playbook weet dat een planning hem startte:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

De `one_time_run` ervan is het moment van de run van een eenmalige planning, `null` voor een terugkerende. Het bevat ook de andere instellingen van de planning, zoals `enabled` en `repository`, en `run_at`: hetzelfde moment onder zijn naam van vóór 7.8.0 (verouderd, verdwijnt in 8).

---

## Wanneer het formulier verandert

Een planning verwijst op naam naar haar formulier en voert het uit zoals het op het moment van elke uitvoering is gedefinieerd.

- **Het formulier wordt bewerkt**: de volgende uitvoering gebruikt de nieuwe definitie (playbook, sjabloon, inventaris) met de extravars die in de planning zijn opgeslagen. Het formulier wordt niet opgebouwd, dus er wordt geen veld opnieuw berekend; pas de extra vars van de planning daarop aan.
- **Het formulier wordt hernoemd of verwijderd**: de uitvoering mislukt, **Status** wordt `failed` en **Laatste start** toont, als je er met de muis over gaat, `Failed to launch: No such form '<name>'`. Bewerk de planning en kies het juiste formulier, of verwijder haar.

---

## Geplande jobs in de jobgeschiedenis

Elke run van een planning maakt een gewone job, die op de pagina [Jobs](../) staat met `Schedule Service` als gebruiker, of, bij een geplande uitvoering, met de gebruiker die haar plande. Een job van `Schedule Service` hoort niet bij de persoon die de planning maakte, dus alleen admins en gebruikers met `showAllJobLogs` zien hem; de job van een geplande uitvoering ziet ook haar gebruiker. Het tabblad **Runs** van de planning toont de jobs die ze startte, en haar **Gestarte job** linkt naar de laatste.
