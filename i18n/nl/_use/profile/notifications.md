---
layout: default
title: "Meldingen"
parent: "Je profiel"
nav_order: 3
translated_from: 533df0ecd868c3e1420048b360d755e080281c56
---

# Meldingen
{: .no_toc }

Bureaubladmeldingen over je jobs, en welke jobs er een oproepen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor iedereen die jobs volgt: krijg er op je bureaublad bericht van terwijl je in een ander venster werkt.

Vanaf 7.12.0 is dit een eigen weergave, **Profiel > Meldingen**. Daarvoor was het een tabblad onder **Profiel > Voorkeuren** (vanaf 7.3.0). Ze verschijnt alleen als je rol je jobs laat zien (`showJobs`).

---

## Ze aanzetten

Zet **Bureaubladmeldingen** aan, kies wat er een oproept, en klik dan op **Opslaan**. De keuzes verschijnen onder de schakelaar zodra die aan staat.

- De browser vraagt de eerste keer om toestemming; sta het toe.
- De keuzes blijven in deze browser, dus stel ze in een andere opnieuw in. Een keuze van vóór 7.12.0 gaat mee.
- Als de browser de site blokkeert, blijft de schakelaar uit en staat dat erbij: sta meldingen voor de site toe in de instellingen van de browser, en zet hem dan opnieuw aan.
- De site moet op `https` staan: gewone `http` kan geen meldingen tonen.

---

## Wat er een oproept

Elke gebeurtenis heeft een eigen keuze, en staat op **Uit**, op jouw jobs, of op die van iedereen:

| Gebeurtenis | Wanneer | Keuzes | Aanvankelijk |
|---|---|---|---|
| **Jobs eindigen** | Een job die niet door een planning of **Later uitvoeren** is gestart, eindigt, hoe dan ook | **Mijn jobs**, **Jobs van iedereen** | **Mijn jobs** |
| **Jobs mislukken** | Een job, ook een geplande, mislukt, wordt afgebroken, afgewezen of verlaten, of eindigt met een waarschuwing | **Mijn jobs**, **Jobs van iedereen** | **Uit** |
| **Geplande jobs starten** | Een planning of **Later uitvoeren** start een job | **Mijn planners**, **Planners van iedereen** | **Uit** |
| **Geplande jobs eindigen** | Een job die een planning of **Later uitvoeren** startte, eindigt | **Mijn planners**, **Planners van iedereen** | **Uit** |
| **Jobs die op goedkeuring wachten** | Een job stopt voor een goedkeuring | **Door mij goed te keuren**, **Van iedereen** | **Door mij goed te keuren** |

- **Mijn planners** zijn de jobs die je met **Later uitvoeren** hebt gepland. Terugkerende planningen zijn van niemand, dus alleen **Planners van iedereen** omvat ze.
- **Door mij goed te keuren** zijn de jobs die jij mag goedkeuren.
- De keuzes **Van iedereen** verschijnen alleen als je rol alle jobs ziet (`showAllJobLogs` of `manageAllJobs`).

Een job die bij meerdere keuzes past, geeft één keer een melding.

---

## Wanneer ze komen

De app roept ze zelf op, dus die moet open zijn:

- Alleen zolang er een tabblad van AnsibleForms open is, ook op de achtergrond.
- Eén keer, hoeveel tabbladen er ook open zijn.
- Niet voor de stappen van een multistep-job, alleen voor de job zelf.
- Niet voor de job die je bekijkt, en ook niet voor de goedkeuring van een job die je zelf hebt gestart.

Een klik op een melding opent de job ervan; een klik op een goedkeuring opent de jobs die op goedkeuring wachten.

---

## Goedkeuren en Afwijzen op de melding

In Chrome en Edge heeft de melding van een goedkeuring **Goedkeuren** en **Afwijzen**, die meteen stemmen, zonder opmerking.

- Firefox en Safari tonen de melding zonder die knoppen.
- Een site met een zelfondertekend certificaat toont evenmin knoppen.
- Vanaf 7.12.0 sluit ze vanzelf zodra de job niet meer op jouw stem wacht.

De andere manieren om te antwoorden staan op [Een goedkeuring beantwoorden](approvals/answering.html#where-you-can-answer).
