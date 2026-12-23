---
layout: default
title: "Aankondigingen"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Aankondigingen
{: .no_toc }

Berichten onder de kopbalk voor iedereen, zoals een onderhoudsvenster, elk van het begin tot het einde ervan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: informeer alle gebruikers over een onderhoudsvenster of een incident, onder **Instellingen > Uiterlijk > Aankondigingen**.

De pagina vereist de rolinstelling `showSettings` of `showAppearanceSettings`. Vanaf 7.3.0 is het één lijst, en heeft elke aankondiging een eigen pagina en een eigen schakelaar Ingeschakeld.

---

## Waar ze verschijnen

Aankondigingen verschijnen als een regel onder de kopbalk van elke pagina, voor elke aangemelde gebruiker, elk in de kleur van het type.

Er kunnen meerdere ingeschakelde tegelijk verschijnen, de nieuwste eerst. De aanmeldpagina en een formulier dat in een andere site is ingesloten tonen er geen.

Elke aankondiging heeft een sluitknop. Een gesloten aankondiging blijft in dat browsertabblad gesloten totdat het tabblad wordt gesloten, of totdat het bericht of de einddatum verandert. Een opgeslagen aankondiging bereikt alle geopende browsers tegelijk; een aankondiging die haar start- of einddatum bereikt, verschijnt of verdwijnt daar binnen een minuut.

---

## Er een toevoegen

**Aankondiging toevoegen** opent een wizard in twee stappen. **Bericht** vraagt wat erin staat:

| Veld | Betekenis |
|---|---|
| **Bericht** | De tekst, maximaal 500 tekens. Verplicht. |
| **Type** | De kleur en het pictogram: blauw voor Info (de standaard), oranjegeel voor Waarschuwing, rood voor Gevaar |

**Wanneer** vraagt wanneer het wordt getoond:

| Veld | Betekenis |
|---|---|
| **Startdatum** | Vanaf dit moment wordt het getoond. Laat het leeg om het meteen te tonen. |
| **Einddatum** | Op dit moment verdwijnt het en wordt het verwijderd. Laat het leeg om het te bewaren totdat je het verwijdert. |

De einddatum moet na de startdatum liggen, en in de toekomst.

---

## De lijst

**Instellingen > Uiterlijk > Aankondigingen** toont elke aankondiging die nog niet is afgelopen, met deze kolommen:

| Kolom | Betekenis |
|---|---|
| **Ingeschakeld** | Of ze onder de kopbalk verschijnt van haar begin tot haar einde (vanaf 7.3.0) |
| **Bericht** | De tekst onder de kopbalk |
| **Type** | Info, Waarschuwing of Gevaar |
| **Startdatum** | Wanneer ze begint te verschijnen; `–` als ze meteen verschijnt |
| **Einddatum** | Wanneer ze eindigt; `–` als ze verschijnt totdat ze wordt verwijderd |
| **Gemaakt door** | Wie haar heeft toegevoegd |

Een klik op een rij, of **Bewerken** in het menu van de rij, opent de pagina van de aankondiging. Het menu heeft ook **Inschakelen** of **Uitschakelen**, en **Verwijderen**.

Zodra de einddatum voorbij is, wordt een aankondiging verwijderd: de lijst bewaart alleen de komende en de aankondigingen die nu verschijnen.

---

## De pagina van een aankondiging

Vanaf 7.3.0 opent elke aankondiging op een eigen pagina, op `/settings/announcements/<id>`, met één tabblad, **Details**.

Daarop staan het bericht, het type, de start- en einddatum en de schakelaar **Ingeschakeld**, allemaal vastgelegd met **Opslaan**. **Verwijderen** verwijdert de aankondiging. De titel van de pagina noemt haar bij de eerste tekens van haar bericht.

---

## Een aankondiging in- of uitschakelen

Vanaf 7.3.0 wordt elke aankondiging afzonderlijk in- of uitgeschakeld, met haar schakelaar **Ingeschakeld**.

Een nieuwe aankondiging is ingeschakeld. **Uitschakelen** in het menu van haar rij verbergt haar meteen onder de kopbalk en houdt haar in de lijst, en **Inschakelen** toont haar weer vanaf haar startdatum tot haar einddatum. De schakelaar **Ingeschakeld** op haar pagina doet hetzelfde zodra je met **Opslaan** opslaat.

---

## Aankondigingen als code

Vanaf 7.8.0 kan de [config seed](seed/) aankondigingen declareren in zijn sectie `announcements`, en kan een repository ze bevatten voor [Configuratie als code](repositories/config-as-code.html).

Daar heeft een aankondiging ook een naam, waaraan ze wordt herkend. Zie [Labels en aankondigingen](repositories/config-types.html#labels-and-announcements) voor het formaat. Een aankondiging die in de seed is gedeclareerd, blijft bewerkbaar in de app, en bij de volgende toepassing worden de waarden van de seed teruggezet waar ze afwijken.

---

## De schakelaar Aankondigingen tonen van 7.2

Tot en met 7.2 had een tabblad **Algemeen** een schakelaar **Aankondigingen tonen** die ze allemaal tegelijk in- of uitschakelde.

Vanaf 7.3.0 bestaat die schakelaar niet meer. Stond hij uit, dan schakelt de upgrade alle aankondigingen uit, zodat er geen begint te verschijnen: schakel de aankondigingen die je wilt opnieuw in.
