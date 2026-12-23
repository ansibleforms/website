---
layout: default
title: "In de app"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# In de app
{: .no_toc }

De bel in de kopbalk en de meldingen op je bureaublad
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De bel

De bel in de kopbalk verzamelt wat op je wacht, zodat je in één oogopslag ziet of er iets voor je klaarligt. Vanaf 7.11.0 toont hij een rood getal voor alles wat wacht, en een klik opent een menu dat alleen de soorten dingen toont die wachten, elk met een eigen oranje getal. Een klik op een rij opent de pagina waar je het afhandelt.

De rijen, in de volgorde van het menu:

- **Gepauzeerde jobs**: jobs die gepauzeerd zijn en wachten om verder te gaan. Opent **Jobs > Gepauzeerd**.
- **Jobs die wachten op goedkeuring**: jobs die wachten op een goedkeuring die jij mag geven. Opent **Jobs > Wacht op goedkeuring**.
- **Runners die wachten op goedkeuring**: [runners](../runners/list.html#approving-a-runner) die vroegen om aan te sluiten. Opent **Verbindingen > Runners**.
- **Builders die wachten op goedkeuring**: [builders](../rte/builder/installing.html#joining-the-controller) die vroegen om aan te sluiten. Opent **Verbindingen > Builders**.
- **Repositories met een mislukte pull**: [repositories](../repositories/adding.html#the-repositories-page) waarvan de laatste pull mislukte. Opent **Verbindingen > Repositories**.
- **Repositories met een mislukte push**: repositories waarvan de laatste push mislukte. Opent **Verbindingen > Repositories**.

Bij de gepauzeerde jobs telt een admin die van alle gebruikers, net als een rol met `showAllJobLogs` of `manageAllJobs`; ieder ander telt zijn eigen jobs. Bij de goedkeuringen telt een admin elke wachtende job, en ieder ander de jobs die hij mag goedkeuren, ook voor een gebruiker die hij vervangt; een job waarover je al hebt gestemd, telt niet meer mee. Een multistep-job telt één keer, niet elk van zijn stappen. De jobrijen verschijnen voor gebruikers die de pagina Jobs zien; de rijen voor runners, builders en repositories voor rollen met `showSettings` of `showConnectionsSettings`. Een label volgt zijn getal, **Gepauzeerde job** voor één en **Gepauzeerde jobs** voor meer.

Een rij verdwijnt vanzelf uit het menu zodra de oorzaak is afgehandeld: de job hervat of afgebroken, de runner goedgekeurd, de volgende pull geslaagd. De getallen volgen live, zonder herladen. Wacht er niets, dan toont de bel geen getal en zegt het menu **Niets in behandeling**.

Tot en met 7.10 telde de bel alleen de jobs en runners die op goedkeuring wachtten.

---

## Bureaubladmeldingen

Bureaubladmeldingen verschijnen op je computer, buiten de browser, zodat je over je jobs hoort terwijl je ergens anders mee bezig bent: als er een eindigt of mislukt, als een planning er een start, of als er een op je goedkeuring wacht.

Elke gebruiker zet ze voor zijn eigen browser aan onder **Profiel > Meldingen**: zie [Meldingen](../profile/notifications.html) in Je profiel.
