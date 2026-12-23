---
layout: default
title: "De pagina met planningen"
parent: "Planningen"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# De pagina met planningen
{: .no_toc }

Alle planningen in één lijst, en de pagina van elke planning
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor gebruikers met `allowScheduledJobs`: de planningen vinden, wijzigen, uitvoeren en uitschakelen.

---

## De lijst van planningen

**Jobs > Gepland** toont elke planning en vereist `allowScheduledJobs`; een rij opent de eigen pagina van de planning.

| Kolom | Toont |
|---|---|
| **Ingeschakeld** | Of de planning volgens haar eigen timing draait |
| **Naam** en **Formulier** | De planning, en het formulier dat ze uitvoert |
| **Planning** | Haar timing in gewone taal, zoals *At 02:00 AM*; ga erover met de muis om de cron of de regel zelf te zien |
| **Laatste uitvoering** | Wanneer ze het laatst draaide |
| **Volgende run** | Wanneer ze de volgende keer draait, een streepje als er geen run meer komt |
| **Status** | Haar laatste start: of ze een job startte, of **Wordt gestart…** terwijl ze er een start |

De kolom **Planning** toont een eenmalige planning als **Eenmalige uitvoering**. Een rrule die gewone taal niet kan beschrijven, wordt getoond zoals ze is. Het menu van elke rij biedt:

| Actie | Wat het doet |
|---|---|
| **Bewerken** | Opent de pagina van de planning |
| **Nu uitvoeren** | Voert de planning nu uit, zonder op haar timing te wachten |
| **Inschakelen** of **Uitschakelen** | Zet de planning aan of uit, afhankelijk van wat van toepassing is, zoals haar kolom **Ingeschakeld** toont |
| **Verwijderen** | Verwijdert de planning; ze stopt meteen met draaien |

**Nieuwe planner** maakt er een vanaf nul, in drie stappen: **Details** (haar **Naam**, **Beschrijving** en **Formulier**), **Planning** (haar timing en haar einde) en **Extra vars**. **Extra vars** is YAML zonder formulier dat het vult, dus voeg de waarden die het playbook nodig heeft zelf toe, als dictionary (paren sleutel: waarde).

---

## De pagina van een planning

De pagina van een planning bevat de stappen van haar dialoog als tabbladen, met **Nu uitvoeren**, **Verwijderen** en **Opslaan** rechtsboven.

| Tabblad | Wat het bevat |
|---|---|
| **Details** | **Naam**, **Beschrijving**, **Formulier**, dan **Laatste start**, **Gestarte job**, **Laatste uitvoering**, **Volgende run** en **Ingeschakeld** |
| **Planning** | Hoe ze getimed is (zie [Een planning timen](timing.html#timing-a-schedule)) en hoe ze eindigt (zie [Het einde van een planning](timing.html#the-end-of-a-schedule)) |
| **Extra vars** | De YAML die de job krijgt; voor een planning in git ook de prompts van haar bestand |
| **Runs** | De jobs die ze startte, de nieuwste eerst; een rij opent de job |

**Laatste start** zegt hoe haar laatste start verliep, als status: een mislukte zegt waarom als je er met de muis over gaat. **Gestarte job** linkt naar de job die ze startte, zodat je hem kunt openen en zien hoe hij eindigde. Het tabblad **Runs** toont de jobs die je mag zien, met als wie ze draaiden, hun start, einde, duur en status; hun aantal staat in de titel van het tabblad.

De schakelaar **Ingeschakeld** pauzeert een planning zonder haar te verwijderen, en wordt met **Opslaan** bewaard, zoals elk veld van de pagina. Een uitgezette planning blijft in de lijst staan met haar instellingen, maar draait niet vanzelf: een terugkerende planning slaat haar runs over, en een eenmalige wacht voorbij haar moment tot ze weer wordt aangezet. **Nu uitvoeren** voert haar nog steeds op verzoek uit. Een nieuwe planning staat aan.
