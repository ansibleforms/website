---
layout: default
title: In de app
nav_order: 5
translated_from: e50642331c035c5c0fdeccbd61a1e728ad0c54d9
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

Bureaubladmeldingen verschijnen op je computer, buiten de browser, zodat je over je jobs hoort terwijl je ergens anders werkt. Je zet ze aan voor deze browser onder **Profiel > Voorkeuren**, op het tabblad **Meldingen** (vanaf 7.3.0).

### Wat er een oproept

- **Een job die je startte, eindigt**: het formulier, hoe het ging, en hoe lang het duurde.
- **Een job wacht op je goedkeuring**: het formulier, het jobnummer en wie hem startte.

Een klik op de eerste opent die job; een klik op de tweede opent de jobs die op goedkeuring wachten.

### Voordat je begint

- Je rol moet je jobs laten zien (`showJobs`).
- De browser vraagt de eerste keer om toestemming; sta het toe.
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
