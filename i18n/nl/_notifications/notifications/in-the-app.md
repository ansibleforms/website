---
layout: default
title: In de app
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# In de app
{: .no_toc }

De bel in de kop en de meldingen op je bureaublad
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De bel

Vanaf 7.12.0 verzamelt de bel in de kopbalk wat op je wacht, met een rood getal voor het totaal.

Een klik opent altijd het menu, dat alleen de rijen toont waar iets wacht, elk met een oranje getal, in deze volgorde:

| Rij | Telt | Getoond aan | Een klik opent |
|---|---|---|---|
| **Gepauzeerde jobs** | De gepauzeerde jobs die je onder **Gepauzeerd** ziet: allemaal voor een beheerder of een rol met `showAllJobLogs` of `manageAllJobs`, anders je eigen. Een multistep-job telt één keer, niet zijn stappen | Gebruikers die de pagina Jobs zien | **Jobs > Gepauzeerd** |
| **Jobs die wachten op goedkeuring** | De jobs die wachten op een goedkeuring die een van je rollen mag geven, allemaal voor een beheerder | Gebruikers die de pagina Jobs zien | **Jobs > Wacht op goedkeuring** |
| **Runners die wachten op goedkeuring** | De [runners die vroegen om toe te treden](../runners/list.html#approving-a-runner) | Rollen met `showSettings` of `showConnectionsSettings` | **Verbindingen > Runners** |
| **Builders die wachten op goedkeuring** | De [builders die vroegen om toe te treden](../rte/builder.html#joining-the-controller) | Dezelfde | **Verbindingen > Builders** |
| **Repositories met een mislukte pull** | De [repositories](../repositories/adding.html#the-repositories-page) waarvan de laatste pull mislukte | Dezelfde | **Verbindingen > Repositories** |
| **Repositories met een mislukte push** | De repositories waarvan de laatste push mislukte | Dezelfde | **Verbindingen > Repositories** |

Het label van een rij volgt het getal: **Gepauzeerde job** voor één, **Gepauzeerde jobs** voor meer, en zo voor elke rij.

Een rij verdwijnt vanzelf uit het menu zodra de oorzaak is afgehandeld: de job hervat of afgebroken, de job, runner of builder goedgekeurd of afgewezen, de volgende pull of push geslaagd. De getallen volgen live, zonder herladen.

Wacht er niets, dan toont de bel geen getal en toont het menu één grijze regel met een vinkje, **Niets in behandeling**.

Tot en met 7.11 telde de bel alleen de jobs en runners die op goedkeuring wachtten, en opende hij hun lijst als er maar één soort wachtte.

---

## Bureaubladmeldingen

Bureaubladmeldingen zet je aan in **Profiel > Voorkeuren**.

Vanaf 7.3.0 zet het tabblad **Meldingen** bureaubladmeldingen in deze browser aan, voor gebruikers van wie de rol `showJobs` instelt.

De browser vraagt de eerste keer om toestemming. Blokkeert hij meldingen voor de site, dan blijft de schakelaar uit en staat erbij hoe je ze toestaat, en een site op gewone `http` kan ze helemaal niet tonen. Staat het aan, dan komt er een melding:

| Wanneer | Wat ze zegt | Een klik erop |
|---|---|---|
| Een job die je startte, eindigt | Het formulier en de uitkomst, zoals *Patch Linux servers: Geslaagd*, met het jobnummer en de duur | Brengt het tabblad naar voren op die job |
| Een job wacht op jouw goedkeuring | Het formulier, het jobnummer en wie hem startte, met de knoppen **Goedkeuren** en **Afwijzen** | Opent de jobs die op goedkeuring wachten |

De knoppen **Goedkeuren** en **Afwijzen** verschijnen in Chrome en Edge; Firefox en Safari tonen de melding zonder die knoppen, en dat geldt ook voor een site met een zelfondertekend certificaat, omdat de knoppen een service worker nodig hebben. Meldingen komen alleen zolang er een tabblad van AnsibleForms open is, ook op de achtergrond: zodra elk tabblad is gesloten, wordt er niets meer gestuurd. Elke melding verschijnt één keer, hoeveel tabbladen er ook open zijn, en de stappen van een multistep-job en de job die je aan het bekijken bent, blijven stil.
