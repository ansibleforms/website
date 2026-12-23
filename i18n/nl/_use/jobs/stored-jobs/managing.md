---
layout: default
title: "De pagina met opgeslagen jobs"
parent: "Opgeslagen jobs"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# De pagina met opgeslagen jobs
{: .no_toc }

De opgeslagen jobs vinden, wijzigen, openen en verwijderen
{: .fs-6 .fw-300 }

---

Voor iedereen van wie de rol `allowStoredJobs` heeft: de lijst, en wat elke rij biedt.

**Jobs > Opgeslagen** toont je opgeslagen jobs met hun formulier, gebruiker, zichtbaarheid (**Privé** of **Gedeeld**), aanmaakdatum en vervaldatum. Een gebruiker met `showSettings` ziet die van iedereen. Wat anderen met je hebben gedeeld, staat hier niet: dat vind je onder **Laden uit opslag** op het formulier zelf.

Vanaf 7.6.0 opent `allowStoredJobs` alleen al **Jobs > Opgeslagen** en de knop **Nieuwe opgeslagen invoer** daar, waarvoor eerder ook `showSettings` of `allowScheduledJobs` nodig was. De lijst **Formulier** biedt de formulieren die je rollen mogen openen; gebruikers met `showSettings` of `allowScheduledJobs` krijgen daar elk formulier te zien.

Vanaf 7.7.0 heeft de lijst een sorteerbare kolom **Laatst gebruikt**, die opgeslagen jobs in gebruik scheidt van vergeten jobs.

- **Bewerken** opent de eigen pagina van de opgeslagen job: de **Details** (naam, beschrijving, formulier, gebruiker, of hij gedeeld is, wanneer hij is aangemaakt en laatst gebruikt, en wanneer hij verwijderd wordt), de **Waarden**, de opgeslagen veldwaarden als YAML, die je daar kunt wijzigen en opslaan, en de **Uitvoeringen**.
- **Openen in formulier** opent het formulier met de opgeslagen waarden ingevuld; er draait niets tot je verzendt.
- **Verwijderen** verwijdert hem. Je kunt je eigen opgeslagen jobs wijzigen en verwijderen; gebruikers met `showSettings` kunnen dat met elke opgeslagen job.
