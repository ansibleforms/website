---
layout: default
title: "Topologie"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologie
{: .no_toc }

De controllernodes, de runners en de builders, en hoe elk verbonden is
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De graaf

De controllernodes staan links, de builders rechts en de runners eronder. De lijn naar elk is doorgetrokken zolang hij verbonden is en anders gestreept. Je kunt de graaf slepen, zoomen en op volledig scherm openen. Hij ververst elke 10 seconden, en **Vernieuwen** vraagt elke runner opnieuw. Het zoekvak behoudt de runners en de builders waarvan de kaart de tekst bevat, zoals een naam of een status.

---

## De details van een kaart

Een klik op een kaart toont wat erover bekend is:

* De status, en de reden wanneer hij niet verbonden is
* De versie, gemarkeerd wanneer die ouder is dan die van de controller
* De jobs die er nu op draaien
* **Ingeschakeld** voor een runner of een builder, waarmee je hem meteen in- of uitschakelt; een die in de [config seed](../seed/) is gedeclareerd, wordt daar gewijzigd
* **Verbinding testen** en een knop naar de pagina ervan, voor een gebruiker die die pagina mag openen

Een runner of een builder die op goedkeuring wacht, wordt daar goedgekeurd of afgewezen, door een gebruiker die dat mag.

---

## Een runner of builder toevoegen

Een admin kan vanaf deze pagina een runner toevoegen, en een gebruiker met de rolinstelling `manageBuilders` een builder. Vanaf 7.14.0 heeft die laatste ook toegang tot de verbindingsinstellingen (`showConnectionsSettings`) nodig. De dialogen zijn die van **Instellingen > Verbindingen**.
