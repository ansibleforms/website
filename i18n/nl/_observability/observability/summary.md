---
layout: default
title: "Samenvatting"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Samenvatting
{: .no_toc }

Wat aandacht nodig heeft, de jobs van een periode en het systeem in één oogopslag
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat aandacht nodig heeft

Deze regels staan bovenaan de pagina, alleen zolang er iets te bekijken is. Een klik op een regel opent de pagina ervan, en de × sluit ze totdat je de pagina opnieuw opent:

| Regel | Verschijnt wanneer |
|---|---|
| **Vandaag beëindigde jobs die aandacht vragen** | Een job van de periode met een waarschuwing eindigde |
| **Runners die op goedkeuring wachten** | Een runner of een builder vroeg om mee te doen |
| **Niet verbonden** | Een ingeschakelde runner of builder niet verbonden is |
| **Repository met een mislukte pull** | De laatste pull van een repository mislukte |
| **Repository met een mislukte push** | De laatste push van een repository mislukte |
| **Schijf bijna vol** | De schijf van de datamap voor 85% of meer vol is |
| **Controles met waarschuwing** | Een controle van de pagina [Status](status.html) oranje is; een rode krijgt een eigen regel |

---

## De jobs

Vanaf 7.14.0 toont de pagina de [periode](./#the-period) die naast de titel is gekozen, vandaag bij het openen. De kaarten tellen de jobs die nu gepland zijn, lopen, gepauzeerd zijn en op goedkeuring wachten, en die welke in de periode slaagden en mislukten. Een klik op een kaart opent haar tabblad op de pagina [Jobs](jobs.html). In 7.13 toonde de pagina zelf de jobs van vandaag.

Onder de kaarten staan de runs van de periode, als een grafiek naar hoe ze eindigden, met het aantal, het slagingspercentage en de mislukte. Een klik op een dag van de grafiek toont alleen die dag, ook in de kaarten en de laatste fouten. De titel leidt naar [Formulierruns](insights.html#form-runs), voor dezelfde periode.

---

## Het systeem

Vier kaarten tonen hoe het nu met de instantie gaat, ongeacht de periode. Elke kaart opent haar pagina:

| Kaart | Wat ze toont |
|---|---|
| **Runners** | Hoeveel er verbonden zijn van de ingeschakelde, met de jobs die ze draaien en die welke op een runner wachten |
| **Rekenkracht** | De CPU in gebruik |
| **Geheugen** | Het geheugen in gebruik |
| **Opslag** | Hoe vol de schijf van de datamap is |

---

## De laatste fouten

De laatste vijf jobs die in de periode mislukten, elk met de host waarop hij mislukte en de reden. Een klik op een job opent hem, en de titel leidt naar [Hostfouten](insights.html#host-failures).

---

## Hoe actueel het is

De pagina leest de jobs elke 30 seconden, en meteen wanneer een job, een runner of een repository verandert. De grafiek volgt hooguit elke minuut. De controles van de pagina **Status** bevragen andere systemen, dus die draaien minder vaak: wanneer de pagina opent, daarna elke 5 minuten, en met **Vernieuwen**.
