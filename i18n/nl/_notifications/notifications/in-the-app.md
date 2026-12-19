---
layout: default
title: In de app
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
---

# In de app
{: .no_toc }

De bel in de kop en de meldingen op je bureaublad
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De bel

De bel in de kop verzamelt wat op je wacht, zodat je in één oogopslag ziet of er iets voor je klaarligt. Vanaf 7.11.0 toont hij een rood getal voor alles wat wacht, en een klik opent een menu dat alleen de soorten dingen toont die wachten, elk met een eigen oranje getal. Een klik op een rij opent de pagina waar je het afhandelt.

De rijen, in de volgorde van het menu:

- **Gepauzeerde jobs**: jobs die gepauzeerd zijn en wachten om verder te gaan. Opent **Jobs > Gepauzeerd**.
- **Jobs die wachten op goedkeuring**: jobs die wachten op een goedkeuring die jij mag geven. Opent **Jobs > Wacht op goedkeuring**.
- **Runners die wachten op goedkeuring**: [runners](../runners/list.html#approving-a-runner) die vroegen om toe te treden. Opent **Verbindingen > Runners**.
- **Builders die wachten op goedkeuring**: [builders](../rte/builder.html#joining-the-controller) die vroegen om toe te treden. Opent **Verbindingen > Builders**.
- **Repositories met een mislukte pull**: [repositories](../repositories/adding.html#the-repositories-page) waarvan de laatste pull mislukte. Opent **Verbindingen > Repositories**.
- **Repositories met een mislukte push**: repositories waarvan de laatste push mislukte. Opent **Verbindingen > Repositories**.

Een admin telt de jobs van alle gebruikers, net als een rol met `showAllJobLogs` of `manageAllJobs`; ieder ander telt zijn eigen jobs. Een multistep-job telt één keer, niet elk van zijn stappen. De jobrijen verschijnen voor gebruikers die de pagina Jobs zien; de rijen voor runners, builders en repositories voor rollen met `showSettings` of `showConnectionsSettings`. Een label volgt zijn getal, **Gepauzeerde job** voor één en **Gepauzeerde jobs** voor meer.

Een rij verdwijnt vanzelf uit het menu zodra de oorzaak is afgehandeld: de job hervat of afgebroken, de runner goedgekeurd, de volgende pull geslaagd. De getallen volgen live, zonder herladen. Wacht er niets, dan toont de bel geen getal en zegt het menu **Niets in behandeling**.

Tot en met 7.10 telde de bel alleen de jobs en runners die op goedkeuring wachtten.

---

## Bureaubladmeldingen

Bureaubladmeldingen verschijnen op je computer, buiten de browser, zodat je over je jobs hoort terwijl je ergens anders werkt. Vanaf 7.12.0 hebben ze een eigen weergave, **Profiel > Meldingen**; daarvoor waren ze het tabblad **Meldingen** onder **Profiel > Voorkeuren** (vanaf 7.3.0).

Zet **Bureaubladmeldingen** aan voor deze browser en kies dan wat er een oproept. De keuzes verschijnen onder de schakelaar zodra die aan staat, en wachten op **Opslaan**.

### Wat er een oproept

- **Jobs eindigen**: als een job eindigt, hoe dan ook. Geplande jobs hebben een eigen keuze.
- **Jobs mislukken**: als een job mislukt, wordt afgebroken of afgewezen, of eindigt met een waarschuwing.
- **Jobs die op goedkeuring wachten**: als een job stopt voor een goedkeuring.
- **Geplande jobs starten**: als een planner of Later uitvoeren een job start.
- **Geplande jobs eindigen**: als een job eindigt die een planner of Later uitvoeren startte.

Elke keuze is **Uit**, die van jou, of die van iedereen:

- **Mijn jobs**: de jobs die je startte. Dit is de standaard voor **Jobs eindigen**.
- **Door mij goed te keuren**: de jobs die je mag goedkeuren, de standaard voor goedkeuringen.
- **Mijn planners**: de jobs die je met Later uitvoeren plande.
- **Jobs van iedereen**, **Planners van iedereen** en **Van iedereen**: die van elke gebruiker, terugkerende planners inbegrepen.

Een job die bij meerdere keuzes past, meldt zich één keer. Een klik op een melding opent die job; een klik op een goedkeuring opent de jobs die op goedkeuring wachten.

### Voordat je begint

- Je rol moet je jobs laten zien (`showJobs`).
- De keuzes **Jobs van iedereen** en dergelijke vragen een rol die alle jobs ziet (`showAllJobLogs` of `manageAllJobs`).
- De browser vraagt de eerste keer om toestemming; sta het toe.
- De keuzes blijven in deze browser; een keuze van vóór 7.12.0 gaat mee.
- Als de browser de site blokkeert, blijft de schakelaar uit en staat erbij hoe je het toestaat.
- De site moet op `https` staan: gewone `http` kan geen meldingen tonen.

### Goedkeuren en Afwijzen op de melding

- Chrome en Edge tonen de knoppen **Goedkeuren** en **Afwijzen** op een goedkeuringsmelding.
- Firefox en Safari tonen de melding zonder die knoppen.
- Een site met een zelfondertekend certificaat toont evenmin knoppen.

### Wanneer ze komen

- Alleen zolang er een tabblad van AnsibleForms open is, ook op de achtergrond.
- Eén keer, hoeveel tabbladen er ook open zijn.
- Niet voor de stappen van een multistep-job, alleen voor de job zelf.
- Niet voor de job die je aan het bekijken bent.
- Een goedkeuringsmelding sluit vanzelf zodra de job niet meer op jouw stem wacht (vanaf 7.12.0).
