---
layout: default
title: "Verbindingen"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Verbindingen
{: .no_toc }

Of de repositories, de runners, de builders en de meldingen werken
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Vanaf 7.14.0 tonen de pagina's van Verbindingen wat er is geworden van de systemen die onder **Instellingen > Verbindingen** zijn ingesteld. De [periode, de grafiek en de tabel](./#the-period) werken op allemaal hetzelfde.

---

## Repositories

Elke pull en push van de [repositories](../repositories/). Een clone en een reset tellen als pulls:

| Kaart | Wat ze toont |
|---|---|
| **Pulls** | De pulls, ook de mislukte |
| **Pushes** | De pushes, ook de mislukte |
| **Mislukt** | De pulls en pushes die mislukten |
| **Gemiddelde tijd** | Hoelang de geslaagde duurden |

De tabel heeft een rij voor elk ervan: de repository, wie of wat hem startte, hoelang hij duurde, of hij slaagde en, als hij mislukte, de fout van git. Wat er een start, is een gebruiker, een planning, een workflow, de start van de server of een wijziging van de instellingen. Een waarvan de node halverwege stopte, staat er als **Onderbroken**.

De kaarten en de grafiek tellen elke pull en push, en de tabel toont de laatste 1000. De geschiedenis begint bij 7.14.0 en wordt 90 dagen bewaard.

---

## Runners

Of de runners het bijhouden, of meer plaatsen nodig hebben:

| Kaart | Wat ze toont |
|---|---|
| **Nu lopend** | De lopende jobs ten opzichte van de plaatsen van alle runners, de jobs die op een plaats wachten, en hoeveel runners verbonden zijn. De kaart krijgt de markering **Niet verbonden** als er een niet verbonden is, en **Vol** als er geen plaats over is |
| **Hoogste tegelijk** | Het hoogste aantal jobs dat in de periode tegelijk draaide, en het gemiddelde |
| **Voltooide jobs** | De jobs die eindigden, en hoeveel ervan mislukten |
| **Tijd met wachtende jobs** | Hoelang er minstens één job op een plaats wachtte |

De grafiek toont de voltooide jobs naar hoe ze eindigden. De tabel heeft een rij voor elk uur en elke runner, met dezelfde cijfers en de tijd dat de runner niet verbonden was.

Wachten er vaak jobs, geef de runners dan meer plaatsen of voeg een runner toe. AWX, Jenkins en de andere externe producten hebben een eigen wachtrij die AnsibleForms niet ziet: hun jobs tellen allemaal als lopend.

De geschiedenis begint bij 7.14.0 en wordt 90 dagen bewaard. De voltooide jobs worden uit de jobs gelezen, dus de dagen daarvoor tonen die ook.

---

## Builders

Dezelfde pagina voor de [builders](../rte/builder.html), over de images die ze bouwen: de kaarten, de grafiek, de tabel en de geschiedenis zijn die van **Runners**.

---

## Meldingen

De meldingen die AnsibleForms via de [kanalen](../notification-channels.html) verstuurde, en die welke het niet verstuurde:

| Kaart | Wat ze toont |
|---|---|
| **Meldingen** | Allemaal, één voor elk kanaal |
| **Slagingspercentage** | Het deel dat werd verstuurd, van de verstuurde en de mislukte |
| **Mislukt** | Die welke niet konden worden verstuurd |
| **Overgeslagen** | Die welke niet werden geprobeerd, zoals wanneer het kanaal is uitgeschakeld of er geen mailserver is |

De tabel heeft een rij voor elke melding: het kanaal en zijn type, waar ze over ging, het formulier, de ontvangers van een mail, de uitkomst en de reden. Het nummer van de job opent de job. Het bericht zelf wordt niet bewaard.

De geschiedenis begint bij 7.14.0 en wordt 90 dagen bewaard.
