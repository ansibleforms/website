---
layout: default
title: "Voorkeuren"
parent: "Je profiel"
nav_order: 2
translated_from: 89502d773e4c3c8559cc71c6f8f4f4a1199408ec
---

# Voorkeuren
{: .no_toc }

Taal, thema, datums en menubreedte
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De voorkeuren

De weergave Voorkeuren verandert hoe AnsibleForms er voor jou uitziet. Elke keuze wordt bewaard in de browser waarin je haar maakt, dus een andere browser of computer begint met de standaardwaarden.

| Instelling | Keuzes | Ook in te stellen via |
|---|---|---|
| Taal | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (Japans), 简体中文 (vereenvoudigd Chinees) | de vlag in de kopbalk |
| Thema | Browser volgen, Licht, Donker, of Kleur (een kopbalk in een kleur naar keuze) | het zonicoon in de kopbalk |
| Weergave formulieren | Tegels of Lijst | de knop op de pagina Formulieren |
| Menubreedte | 16 tot 32 rem | de rand van een menu slepen |
| Tijdzone | UTC, de zone van deze browser, of elke zone op naam | alleen hier |
| Datumnotatie | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` of `DD.MM.YYYY` | alleen hier |

Vanaf 7.11.0 bestaat de weergave uit tabbladen, elk met een eigen adres (`/profile/preferences/<tab>`): eerst **Thema**, dan de andere in alfabetische volgorde van hun titel in jouw taal, in het Nederlands **Datum en tijd** (tijdzone en datumnotatie), **Indeling** (weergave formulieren en menubreedte, op `/profile/preferences/appearance`) en **Taal**. Het zoekvak erboven toont de instellingen die overeenkomen, onder de naam van hun tabblad. Een keuze is een concept tot **Opslaan**, en wie de weergave verlaat met een niet-opgeslagen wijziging, krijgt eerst een vraag.

**Browser volgen** wordt licht of donker zoals de browser, en verandert mee. Het is vanaf 7.3.0 het standaardthema, tenzij je beheerder een ander kiest. Beweeg je over een kleur van het thema **Kleur**, hier of in het themamenu van de kopbalk, dan zie je de app vooraf in die kleur, en het vorige thema komt terug wanneer de aanwijzer het palet verlaat; er verandert niets tot je klikt.

---

## De linkermenu's

Vanaf 7.11.0 kun je de linkermenu's van de Designer, Instellingen, Jobs en je profiel, en de categorielijst van de formulierenpagina, breder of smaller maken en verbergen.

Sleep de rechterrand van een linkermenu om het tussen 16 en 32 rem breed te maken, 21 rem tenzij je beheerder een andere standaard heeft ingesteld: alle linkermenu's krijgen de nieuwe breedte. Een dubbelklik op de rand zet de standaardbreedte terug.

De menuknop, drie streepjes voor het logo in de kopbalk, verbergt het linkermenu en toont het weer. Beweeg je erover, dan worden de streepjes een pijl die wijst waar een klik het menu heen brengt: naar links zolang het zichtbaar is, naar rechts zolang het verborgen is. De knop staat alleen op pagina's met een linkermenu, en pas vanaf tabletbreedte, want op een telefoon staat het menu boven de pagina.

De breedte, en of het menu verborgen is, worden net als de andere voorkeuren in deze browser bewaard.

---

## Bureaubladmeldingen

Vanaf 7.12.0 hebben bureaubladmeldingen een eigen weergave, **Profiel > Meldingen**, beschreven op [Meldingen](notifications.html); daarvoor waren ze een tabblad hier.

---

## Tijdzone

Datums en tijden in heel AnsibleForms worden getoond in de tijdzone die je kiest. Dat geldt ook voor de start- en eindtijden van jobs, het auditlogboek, de statuspagina, back-ups, opgeslagen jobs en het verlopen van een API-token. Eenmaal opgeslagen geldt de nieuwe tijdzone meteen op elke pagina, zonder herladen. Een tijd toont de korte naam van zijn zone erachter, zoals `2026-10-12 09:00:00 CEST`.

Tot je er een kiest, geldt de tijdzone die je beheerder voor iedereen heeft ingesteld (**Instellingen > Uiterlijk > Standaardwaarden**, zie [Uiterlijk](../appearance.html)), **UTC** tenzij gewijzigd. **Deze browser** volgt de tijdzone van je computer, en de lijst bevat elke zone op naam, zoals `Europe/Madrid`. De kaart toont de huidige tijd in de gekozen zone en notatie.

---

## Datumnotatie

De datumnotatie bepaalt hoe het datumdeel van elke datum wordt getoond, elke keuze met de datum van vandaag als voorbeeld: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` of `DD.MM.YYYY`. Tot je er een kiest, geldt de standaard datumnotatie van je beheerder, `YYYY-MM-DD` tenzij gewijzigd. Net als de andere keuzes wordt die in deze browser bewaard.

---

## Wat de tijden van de server houdt

Twee uitzonderingen houden de eigen tijden van de server:

- **Het serverlog en de joboutput** zijn tekst met de tijden die de server erin schreef.
- **Tijden die je invoert**, zoals wanneer een geplande job moet draaien, en cron-schema's, werken zoals voorheen.
