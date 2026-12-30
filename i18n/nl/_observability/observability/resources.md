---
layout: default
title: "Resources"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Resources
{: .no_toc }

De CPU, het geheugen, de verzoeken en de schijfruimte die de server gebruikt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vanaf 7.14.0 zijn de resources vier pagina's, elk met het gebruik nu en een geschiedenis van 90 dagen. In 7.13 waren ze één pagina, met alleen de laatste 10 minuten. De [periode, de grafiek en de tabel](./#the-period) werken op allemaal hetzelfde.

---

## Rekenkracht

De CPU van de server, elke 5 seconden gemeten. De geschiedenis bewaart haar per uur:

| Kaart | Wat ze toont |
|---|---|
| **CPU nu** | Hoeveel van zijn cores de server nu gebruikt, en het deel van AnsibleForms zelf. De tooltip toont de hoofdthread, de belasting en sinds wanneer AnsibleForms draait |
| **Gemiddelde CPU** | Het gemiddelde van de periode |
| **Hoogste CPU** | De drukste minuut van de periode |
| **Tijd boven 90%** | Hoelang de CPU zo druk was |

De hoofdthread beantwoordt elk verzoek: als die bijna op 100% zit, is AnsibleForms traag, hoeveel cores er ook vrij zijn.

In de grafiek is het blauwe deel van een staaf het gemiddelde, en loopt het grijze deel tot de hoogste waarde. De tabel heeft een rij voor elk uur, of voor elke node als er meerdere zijn.

---

## Geheugen

Het geheugen van de server, gemeten en bewaard zoals de CPU. De bestandscache van het systeem telt niet als gebruikt:

| Kaart | Wat ze toont |
|---|---|
| **Geheugen nu** | Het geheugen in gebruik, van het totaal. De tooltip toont het deel van AnsibleForms, de JavaScript-heap ervan en de swap |
| **Gemiddeld geheugen** | Het gemiddelde van de periode |
| **Hoogste geheugen** | De minuut van de periode met het meeste geheugen in gebruik |
| **Deel AnsibleForms** | Het deel van het geheugen van de server dat AnsibleForms inneemt |

De heap heeft een eigen limiet, en AnsibleForms stopt als hij vol is. De grafiek en de tabel zijn die van **Rekenkracht**.

---

## Netwerk

De HTTP-verzoeken die de server krijgt en doet. De database, LDAP en mail via SMTP zijn geen HTTP, dus die tellen niet mee:

| Kaart | Wat ze toont |
|---|---|
| **Inkomende verzoeken** | De verzoeken die AnsibleForms krijgt, zoals van een browser of een script, en hoeveel per minuut nu |
| **Uitgaande verzoeken** | Die welke AnsibleForms doet, zoals naar een runner, een secret store of een meldingskanaal |
| **Mislukte verzoeken** | Inkomende die de server met een eigen fout beantwoordde (500 en hoger), en uitgaande die werden geweigerd (400 en hoger) of geen antwoord kregen |
| **Antwoordtijd** | Hoelang de server er gemiddeld over deed om een inkomend verzoek te beantwoorden, en het traagste |

De tabel heeft een rij voor elk uur en elk pad, of elke host bij een uitgaand verzoek, met de verzoeken, de mislukte en de gemiddelde tijd. Id's in een pad staan er als `:id`, en de query van een adres wordt nooit bewaard. De tabel bevat de laatste 5000 rijen van de periode.

---

## Opslag

De schijf van de datamap, die waarop [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) staat, en de grootte van elke persistente map:

| Kaart | Wat ze toont |
|---|---|
| **Totale schijfruimte** | De grootte van de schijf |
| **Gebruikte ruimte** | Wat er op de schijf in gebruik is, waardoor dan ook |
| **Vrije ruimte** | Wat er over is |
| **Alle mappen** | Wat de persistente mappen samen innemen |

De grafiek toont hoe vol de schijf elke dag was, en een klik op een dag toont de kaarten en de mappen van die dag. Elke kaart wordt vergeleken met de laatste dag die daarvoor is gemeten.

De tabel heeft een rij voor elke map, met de grootte, het deel van de schijf, de bestanden en wanneer er voor het laatst een veranderde. De mappen worden opnieuw gemeten als je de pagina opent, hooguit elke 5 minuten, en met **Vernieuwen**.

---

## Wat er wordt gemeten

In een container met een eigen CPU- of geheugenlimiet wordt het gebruik tegen die limiet gemeten, en zonder limiet tegen de hele machine. CPU, geheugen en schijf krijgen vanaf 85% de markering **Hoog** en vanaf 95% **Zeer hoog**.

Met meerdere controllernodes gaat wat over nu wordt gezegd over de node die antwoordt. De geschiedenis van **Rekenkracht**, **Geheugen** en **Netwerk** bevat elke node.
