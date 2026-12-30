---
layout: default
title: "Jobs"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Jobs
{: .no_toc }

Volg, breek af, herstart, keur goed en verwijder de jobs die je formulieren starten
{: .fs-6 .fw-300 }

---

Voor iedereen die formulieren start: wat een job is, waar je hem vindt en wie hem kan zien.

---

## Wat een job is

Een job is één uitvoering van een formulier: AnsibleForms legt hem vast met zijn status, extravars en uitvoer zodra het formulier wordt verzonden. Elke job bewaart:

* het **formulier** dat hij uitvoerde en de **gebruiker** die hem startte (met het type gebruiker, zoals `local` of `ldap`);
* zijn [**jobtype**](types.html) en [**status**](statuses.html), en zijn **starttijd** en **eindtijd**;
* zijn **uitvoer**, de extravars en referenties waarmee hij draaide, en de veldwaarden die in het formulier zijn ingevuld.

Een multistep-formulier maakt één job voor het formulier en één job per stap. De stappen zijn gekoppeld aan de hoofdjob en staan eronder.

Dezelfde jobs kun je ook starten, volgen en beheren via de [REST API](../api/jobs.html).

---

## De pagina Jobs

De link **Jobs** in de kopbalk opent de lijst van alle jobs, de nieuwste eerst (`/jobs/all`). De pagina en de link worden getoond aan gebruikers van wie de rol de [rolinstelling](../repositories/role-options.html) `showJobs` instelt.

![De lijst met jobs](../assets/screenshots/job-log.jpg)

Het linkermenu ordent de jobs in de tijd, met het aantal jobs bij elk item; een statusitem filtert de lijst op die status:

| Sectie | Menu-item | Toont |
|---|---|---|
| **Verleden** | **Geslaagd** | Jobs met status `success` |
|  | **Vraagt aandacht** | Jobs met status `warning`, vanaf 7.8.0 (zie [Een job die aandacht vraagt](statuses.html#a-job-that-needs-attention)) |
| | **Mislukt** | Jobs met status `failed` |
| | **Afgebroken** | Jobs met status `aborted` |
| | **Afgewezen** | Jobs met status `rejected` |
| | **Verlaten** | Jobs met status `abandoned` |
| **Heden** | **Bezig** | Jobs met status `running` |
| | **Gepauzeerd** | Jobs met status `paused`, vanaf 7.10.0 (zie [Jobs pauzeren](pausing.html)) |
|  | **Wacht op goedkeuring** | Jobs met status `approve` |
| **Toekomst** | **Gepland** | De pagina [Planningen](schedules.html) (rolinstelling `allowScheduledJobs`) |
| | **Opgeslagen** | De pagina [Opgeslagen jobs](stored-jobs.html) (rolinstelling `allowStoredJobs`) |
| | **Systeem** | De pagina [Systeemtaken](system-tasks.html), vanaf 7.8.0 (rolinstelling `showSettings`, beheerders) |

Het aantal bij een item onder **Heden** wordt oranje zolang er een job in zit. Het menu heeft geen item voor alle jobs: de link **Jobs** in de kopbalk toont ze allemaal.

Boven de tabel, op de titelregel:

* het **zoekvak** houdt de jobs over waarvan de getoonde kolommen de tekst bevatten (niet hoofdlettergevoelig), of waarvan een stap die tekst als id of doel heeft;
* **Alle selecteren** vinkt elke job van de lijst aan die je mag verwijderen, en de gepauzeerde die je mag hervatten of afbreken, op alle pagina's, met het zoeken en de filters toegepast, en **Selectie wissen** vinkt ze weer uit;
* **Verwijderen** (met het aantal aangevinkte jobs) verwijdert de jobs die in de eerste kolom zijn aangevinkt in één keer;
* **Hervatten** en **Afbreken**, vanaf 7.10.0, werken op de gepauzeerde jobs onder de aangevinkte;
* **Kolommen** toont of verbergt de kolommen **ID**, **Formulier**, **Type**, **Starttijd**, **Eindtijd**, **Duur**, **Status** en **Gestart door**; de duur van een draaiende job telt op;
* **Vernieuwen** laadt de lijst opnieuw.

Vanaf 7.14.0 bevat de lijst elke bewaarde job, een pagina tegelijk van de server gelezen: het zoeken, de filters en de volgorde gelden voor allemaal, niet alleen voor de getoonde pagina. Het menu telt elke job die je mag zien, wat je ook zoekt of filtert. Tot en met 7.13 golden de lijst, het zoeken en de aantallen in het menu alleen voor de nieuwste jobs, `1000` tenzij `JOBS_LIST_SIZE` iets anders zei.

Een klik op de kop van een kolom sorteert erop. Vanaf 7.14.0 opent die in plaats daarvan een menu onder de kop, dat de lijst in beide richtingen sorteert en op die kolom filtert:

* **tekst**: een zoekvak en een selectievakje voor elke waarde die het zoeken en de andere filters overlaten, met **Alles selecteren**;
* **getallen**: van en tot, een duur in minuten;
* **datums**: van en tot, elk gekozen in een kalender.

Een blauwe trechter in de kop markeert een gefilterde kolom, en **Filter wissen** in het menu haalt het filter weg. De filters van meerdere kolommen gelden samen. De lijsten van de instellingen en van de recordpagina's hebben dezelfde menu's, net als het [auditlogboek](../observability/audit-log.html).

Een multistep-job heeft vlak voor zijn formulier een pijltje dat zijn stappen uitklapt; een klik op de rest van een rij opent de job, of de beoordeling ervan als hij op jouw goedkeuring wacht.

---

## De bel

De bel in de kopbalk, en wat hij telt, staat beschreven onder [In de app](../notifications/in-the-app.html#the-bell).

---

## Wie welke jobs ziet

Welke jobs een gebruiker ziet, hangt af van zijn rollen:

| Gebruiker | Ziet |
|---|---|
| Admin (rol `admin`) | Elke job |
| Rolinstelling `showAllJobLogs` | Elke job |
| Rolinstelling `manageAllJobs` (vanaf 7.3.0) | Elke job, en mag hem afbreken, verwijderen en herstarten; vanaf 7.14.0 niet een job van een formulier met `abortable: false` afbreken |
| Elke andere gebruiker | Zijn eigen jobs, en de jobs die wachten op een goedkeuring die hij mag geven: via zijn rol en, vanaf 7.12.0, via een groep, als gebruiker of als [gedelegeerde](../profile/approvals/delegating.html) |

Tot en met 7.2 kon elke gebruiker elke job openen die op goedkeuring wachtte, extravars en uitvoer inbegrepen; vanaf 7.3.0 kunnen alleen de eigenaar en de goedkeurders dat. Een job zien geeft niet elke actie erop: de job van een andere gebruiker afbreken, verwijderen en herstarten vereist een admin of `manageAllJobs`, en `showAllJobLogs` toont de jobs alleen. Vanaf 7.14.0 breekt alleen een admin de jobs van een formulier met `abortable: false` af. Verwijderen vereist daarnaast `allowJobDeletion` en herstarten `allowJobRelaunch`.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Jobstatussen](statuses.html) | Elke status die een job kan hebben, en wat je met een job in die status kunt doen |
| [Jobtypen](types.html) | De soorten jobs, en wat elke soort uitvoert |
| [Een job volgen](following.html) | Live uitvoer, extravars, filters en downloads |
| [Jobacties](actions.html) | Een job starten, afbreken, herstarten, goedkeuren of afwijzen, en verwijderen |
| [Jobs pauzeren](pausing.html) | Een lopende job tussen twee stappen stilzetten, en hem later verder laten gaan |

Verwante pagina's:

| Pagina | Wat er aan bod komt |
|---|---|
| [Planningen](schedules.html) | Een formulier later, volgens een cron of een rrule, uitvoeren, en elke planning beheren |
| [Opgeslagen jobs](stored-jobs.html) | De gegevens van een formulier bewaren om ze later weer te laden |
| [Opruimen](cleanup.html) | Jobs die door een herstart zijn afgebroken, en hoe lang afgeronde jobs bewaard blijven |
| [Systeemtaken](system-tasks.html) | De onderhoudstaken die AnsibleForms zelf uitvoert, en wanneer ze draaien |
