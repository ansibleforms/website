---
layout: default
title: "Een formulier starten"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Een formulier starten
{: .no_toc }

Zoek een formulier, vul het in, en start de job nu of later
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor iedereen die formulieren gebruikt: van de pagina met formulieren tot een draaiende job.

---

## Zoek het formulier

**Formulieren**, in de kopbalk, toont elk formulier dat je mag uitvoeren. Wat je ziet, hangt af van je [rollen](profile/permissions.html), dus een collega kan andere formulieren zien.

![De pagina met formulieren](assets/screenshots/dashboard.jpg)

- **Categorieën**: het menu links groepeert de formulieren; **Alle formulieren** toont ze allemaal.
- **Zoeken**: het vak boven de formulieren filtert ze op naam.
- **Favorieten**: vanaf 7.11.0 voegt de ster op een formulier, of **Favoriet** op de pagina ervan, het toe aan je favorieten, en **Favorieten** toont daarna alleen die. Ze volgen je naar elke browser.
- **Tegels** of **Lijst**: wisselt hoe de formulieren worden getoond.

Verwacht je een formulier dat je niet ziet, dan ligt dat meestal aan de rollen: zie [Een formulier ontbreekt op het dashboard](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Vul het in

Open het formulier en vul de velden in. Een veld kan van een ander afhangen: een lijst kan zich vullen nadat je erboven een waarde kiest, en een veld kan onderweg verschijnen of verdwijnen.

![Een formulier](assets/screenshots/form.jpg)

- **Verplichte velden** moeten een waarde hebben, en een waarde die een regel schendt, wordt gemarkeerd met de reden.
- **Pagina's**: een [wizard](forms/wizard.html) vraagt zijn velden stap voor stap.
- **Zoeken**, boven de velden, markeert de velden waarvan de naam de getypte tekst bevat; **Enter** gaat naar het volgende.
- **Laden uit opslag**, boven de velden als je rol het heeft, vult het formulier met waarden die je eerder hebt [opgeslagen](jobs/stored-jobs.html).
- **Geschiedenis** toont hoe lang het formulier meestal duurt, hoe vaak het slaagt en de laatste uitvoeringen, vanaf 7.14.0 (zie [Geschiedenis van het formulier](jobs/actions.html#form-history)).
- **Extravars**, als je rol het heeft, laat vooraf zien wat de job zal ontvangen.
- **Een link met waarden**: `/form/<name>?field=value` opent het formulier met dat veld ingevuld, in plaats van de standaardwaarde ervan. Combineer er meerdere met `&`, en herhaal een veld dat meerdere waarden aanneemt: `?env=dev&env=test`.
- **Het waarschuwingenpaneel**: een oranje driehoek boven de velden geeft aan dat het formulier een probleem heeft, zoals een query die mislukt of een verwijzing naar een onbekend veld; klik erop om ze te lezen.
- **De debugknoppen**, met de [rolinstelling](repositories/role-options.html) `showDebugButtons`: het vergrootglas boven de velden toont de verborgen velden, dat naast een veld de expressie ervan, en het oog de ruwe waarde.

---

## Start het

**Verzenden** start de job. Het pijltje ernaast bevat de andere keuzes, elk zichtbaar als je rol die toestaat:

| Keuze | Wat er gebeurt |
|---|---|
| **Verzenden** | De job start nu |
| **Later uitvoeren (eenmalig)** | De job draait één keer, op de datum en tijd die je kiest |
| **Schedule (terugkerend)** | Het formulier draait telkens opnieuw, volgens een planning |
| **Store** | Er draait niets: de waarden worden bewaard, om ze later weer te laden |

De tweede en derde staan beschreven op [Planningen](jobs/schedules.html), de laatste op [Opgeslagen jobs](jobs/stored-jobs.html).

---

## Na de start

De uitvoer van de job verschijnt onder het formulier en volgt de job tot hij eindigt. Je kunt de pagina verlaten: de job gaat door, en je vindt hem terug onder **Jobs**.

- **Hij wacht op een goedkeuring**: iemand moet eerst akkoord gaan, zie [Goedkeuringen](profile/approvals.html).
- **Hij draait**: volg zijn uitvoer, of stop hem met **Afbreken**, zie [Een job volgen](jobs/following.html).
- **Hij is geëindigd**: **Uitvoer sluiten** gaat terug naar het formulier met zijn waarden. Vanaf 7.10.0 heeft het pijltje naast de status een menu om die waarden te plannen, later uit te voeren of op te slaan.
- **Hij is mislukt**: lees de uitvoer, en [start hem opnieuw](jobs/actions.html#relaunch-a-job) als je rol dat toestaat.

Wat de server bij een start controleert, en de andere manieren om een job te starten, staan beschreven onder [Een job starten](jobs/actions.html#launch-a-job).
