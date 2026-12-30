---
layout: default
title: "Inzichten"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Inzichten
{: .no_toc }

Wat de laatste dagen opleverden: de runs, de wijzigingen, de fouten en de goedkeuringen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vanaf 7.14.0 tellen de pagina's van Inzichten de jobs van een periode op. De [periode, de grafiek en de tabel](./#the-period) werken op allemaal hetzelfde.

---

## Formulierruns

Hoe vaak elk formulier draait, hoeveel runs slagen en hoelang ze duren. Een run is een job die is geëindigd; de stappen van een multistep-formulier of een workflow tellen niet apart:

| Kaart | Wat ze toont |
|---|---|
| **Runs** | De jobs die eindigden, hoe dan ook |
| **Slagingspercentage** | Het deel dat slaagde, van de geslaagde en de mislukte. Een job die met een waarschuwing eindigde, telt als geslaagd |
| **Mislukte runs** | De jobs die mislukten |
| **Gemiddelde duur** | Hoelang de geslaagde runs duurden, zonder de tijd dat ze gepauzeerd waren |
| **Gemiddelde wachttijd** | Hoelang de jobs op een runner wachtten |

De grafiek toont de runs naar hoe ze eindigden: geslaagd, mislukt, afgebroken, afgewezen of verlaten. De tabel heeft een rij voor elk formulier, met dezelfde cijfers, de langste run, hoeveel gebruikers het draaiden, wie het het vaakst draaide en de laatste run.

De pagina omvat elke job die nog wordt bewaard, ook die van vóór 7.14.0. Alleen de wachttijd wordt pas vanaf 7.14.0 vastgelegd.

---

## Hostwijzigingen

Wat de jobs op elke host wijzigden. De kaarten tellen de wijzigingen, en de hosts, de jobs en de formulieren waar ze vandaan komen. Een wijziging is een taak die Ansible als gewijzigd meldt, en een job in [check-modus](../jobs/actions.html#check-mode) heeft er geen.

De tabel heeft een rij voor elke job en host: de taken die iets wijzigden, het formulier, wie de job startte en wie hem goedkeurde. Het pijltje van een rij toont haar taken één voor één, en het nummer van de job opent de job. De pagina omvat elke job die nog wordt bewaard.

---

## Hostfouten

Wat er op elke host mislukte, en waarom. De kaarten tellen de fouten, en de hosts, de jobs en de formulieren waar ze vandaan komen. De grafiek onderscheidt de mislukte taken van de hosts die **Onbereikbaar** waren.

De tabel is die van **Hostwijzigingen**, met de fout van elke taak in plaats van de goedkeurders. Wat een playbook negeert of opvangt (rescue), is geen fout, en een job die mislukte voordat hij een host bereikte, staat hier niet: zoek hem op de pagina [Jobs](jobs.html). De pagina omvat elke job die nog wordt bewaard.

---

## Goedkeuringen

Hoe elke [goedkeuring](../forms/approval.html) eindigde. Een goedkeuring met meerdere fasen telt één keer voor elke fase:

| Kaart | Wat ze toont |
|---|---|
| **Goedgekeurd** | De goedkeuringen die iemand goedkeurde |
| **Afgewezen** | Die welke iemand afwees |
| **Verlopen** | Die waarover niemand op tijd besliste, of de job daarna nu doorging of werd afgewezen |
| **Gemiddelde wachttijd** | Hoelang de jobs op de beslissing wachtten |

De tabel heeft een rij voor elke goedkeuring: het formulier, de goedkeuring, wie besliste en namens wie, hoelang de job wachtte, de uitkomst en de opmerking. Het nummer van de job opent de job.

De geschiedenis begint bij 7.14.0 en wordt 90 dagen bewaard. De upgrade vult haar met de stemmen van de 90 dagen daarvoor, zonder hoelang de jobs wachtten en zonder de goedkeuringen die verliepen.
