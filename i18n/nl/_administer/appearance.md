---
layout: default
title: "Uiterlijk"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Uiterlijk
{: .no_toc }

De standaardwaarden, de naam, het logo, het browserpictogram, de links in de kopbalk en de labels naast het logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: geef de instantie je eigen uiterlijk, onder **Instellingen > Uiterlijk**, met de rolinstelling `showSettings`. Alleen de rolinstelling `showAppearanceSettings` opent deze pagina's ook, aankondigingen inbegrepen, zonder de rest van de instellingen.

De pagina's van deze groep zijn **Standaardwaarden**, **Huisstijl**, **Links**, **Labels** en **Aankondigingen**; aankondigingen hebben een eigen pagina, [Aankondigingen](announcements.html). Vanaf 7.12.0 bevat **Huisstijl** de naam, het logo en het pictogram in drie tabbladen, **Naam**, **Logo** en **Pictogram**; daarvoor had elk een eigen pagina. Een opgeslagen standaardwaarde, naam, link of label verschijnt meteen in alle geopende browsers.

Deze instellingen kunnen ook worden bewaard in de [config seed](seed/) of in een repository, als [Configuratie als code](repositories/config-as-code.html). Een veld dat de seed declareert, is alleen-lezen op zijn pagina.

---

## Standaardwaarden

**Standaardwaarden** bepaalt hoe de app eruitziet voor een gebruiker die in zijn [voorkeuren](profile/preferences.html) zelf geen keuze heeft gemaakt; de eigen keuze van een gebruiker gaat altijd voor:

| Veld | Keuzes | Zonder keuze |
|---|---|---|
| **Standaardthema** | Browser volgen, Licht, Donker of Kleur, met een van 12 kleuren voor Kleur | Browser volgen (Licht tot en met 7.2) |
| **Standaardtaal** | De talen van de app, bewaard in [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Engels |
| **Standaard formulierweergave** | Tegels of Lijst, voor de formulierenpagina | Tegels |
| **Standaard menubreedte** | 16 tot 32 rem, voor de linkermenu's | 21 rem |
| **Standaard tijdzone** | UTC, de browser van elke gebruiker, of een willekeurige zone op naam | UTC |
| **Standaard datumnotatie** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` of `DD.MM.YYYY`, getoond met de datum van vandaag | `YYYY-MM-DD` |

De taal is een omgevingsvariabele en geldt zonder herstart. Met [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) op `0` toont de pagina haar alleen-lezen.

De menubreedte geldt voor de linkermenu's van gebruikers die zelf geen breedte kozen, door een rand te slepen of in hun [voorkeuren](profile/preferences.html).

Vanaf 7.11.0 staat de pagina in de tabbladen van de profielvoorkeuren: eerst **Thema**, dan de andere in alfabetische volgorde van hun titel in de taal van de gebruiker, in het Nederlands **Datum en tijd** (tijdzone en datumnotatie, met een voorbeeld van de huidige tijd), **Indeling** (formulierweergave en menubreedte) en **Taal**. Het zoekvak toont de treffers onder de naam van elk tabblad.

### De browser volgen

Vanaf 7.3.0 toont **Browser volgen** elke gebruiker het lichte of donkere thema waar zijn browser om vraagt, en wisselt mee.

Het is de standaard als er geen standaardthema is gekozen, dus een nieuwe installatie volgt de browser. Als je met de muis over een van de kleuren van **Kleur** gaat, zie je een voorbeeld van de app in die kleur; het thema dat je had komt terug zodra de aanwijzer weggaat, en er wordt niets bewaard tot **Opslaan**.

---

## Naam

**Huisstijl > Naam** bevat de **Applicatienaam**, getoond in het browsertabblad en op de aanmeldpagina. Leeg toont het browsertabblad `AnsibleForms` en toont de aanmeldpagina geen naam.

---

## Logo

**Huisstijl > Logo** vervangt het AnsibleForms-logo in de kopbalk door je eigen afbeelding, getoond in elk thema:

| Regel | Waarde |
|---|---|
| Typen | PNG, JPEG, WEBP, GIF en SVG |
| Grootste bestand | 900 KB |
| Grootte in de kopbalk | Maximaal 200 × 33 px, met behoud van verhoudingen |

Kies een bestand, bekijk het voorbeeld onder **Nieuw logo** en klik dan op **Uploaden**. **Huidig logo** toont het logo dat in gebruik is en de grootte waarop de kopbalk het toont. **Eigen logo verwijderen** zet het standaardlogo terug, dat het thema volgt.

---

## Pictogram

**Huisstijl > Pictogram** vervangt het pictogram van AnsibleForms in het browsertabblad en in bladwijzers:

| Regel | Waarde |
|---|---|
| Typen | PNG, ICO, SVG, WEBP, GIF en JPEG |
| Grootste bestand | 256 KB |
| Beste resultaat | Een vierkante afbeelding van minstens 64 × 64 px, of een SVG |

Kies een bestand, bekijk het voorbeeld onder **Nieuw pictogram** en klik dan op **Uploaden**; **Eigen pictogram verwijderen** zet het standaardpictogram terug.

---

## Links

**Links** stelt de links in de kopbalk in, voor elke aangemelde gebruiker, in twee tabbladen.

**Ingebouwd** heeft de schakelaar **Designer**, bewaard in [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) en toegepast zonder herstart. Uitgeschakeld is de designer voor iedereen verdwenen: de link, de pagina en de API.

Vanaf 7.14.0 heeft het ook de schakelaar **Observability**, bewaard in [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), standaard aan en ook toegepast zonder herstart. Uitgeschakeld:

- De [observability-pagina's](observability/) zijn voor iedereen verdwenen, ook voor admins, en hun adressen worden niet gevonden.
- Het [auditlogboek](observability/audit-log.html) en het [serverlog](production/logs.html) blijven voor wie ze mag lezen, en de link in de kopbalk heet dan **Logs**.
- Er wordt niets toegevoegd aan de geschiedenis die deze pagina's bewaren. Wat eerder is bewaard, wordt na 90 dagen verwijderd.
- De API blijft antwoorden aan wie de rolinstelling heeft.

**Eigen** bevat je eigen links, zoals een wiki, een runbook of een supportportaal. **Link toevoegen** voegt een rij toe met deze velden:

| Veld | Betekenis |
|---|---|
| **Pictogram** | Het pictogram voor het label, gekozen uit een lijst |
| **Label** | De tekst van de link, hooguit 30 tekens |
| **Adres** | Een site (`https://…`) of een pagina van de app (`/forms/all`) |
| **Nieuw tabblad** | Opent de link in een nieuw browsertabblad |

De knoppen van een rij verplaatsen hem: **→** zet de link in de link erboven, die dan als menu in de kopbalk opent, **←** haalt hem er weer uit naar de kopbalk, en de pijlen omhoog en omlaag verplaatsen hem (een menu met de links erin). Een menu heeft geen eigen adres nodig.

De kopbalk bevat maximaal 5 van je links na de ingebouwde, en maximaal 10 in elk menu.

---

## Labels

Labels naast het logo geven aan welke instantie dit is, zoals PRODUCTION of EU.

### De lijst met labels

Vanaf 7.3.0 bevat **Instellingen > Uiterlijk > Labels** meerdere labels naast het logo in de kopbalk, zoals PRODUCTION en EU:

| Kolom | Betekenis |
|---|---|
| **Ingeschakeld** | Of het label naast het logo en op de aanmeldpagina verschijnt |
| **Label** | De tekst ervan, getoond als het gekleurde pilletje in de kopbalk |

De rijen staan in de volgorde van de kopbalk. Een klik op een rij, of **Bewerken** in het menu van de rij, opent de pagina van het label; het menu van de rij heeft ook **Inschakelen** of **Uitschakelen**, afhankelijk van wat van toepassing is, **Omhoog** en **Omlaag** om de volgorde te wijzigen, en **Verwijderen**.

De kopbalk en de aanmeldpagina tonen de ingeschakelde labels in hun volgorde. Boven de drie bevat een grijze **+N** de overige in zijn tooltip, en een telefoon toont het eerste label en de **+N**. Een opgeslagen label verschijnt meteen in alle geopende browsers.

### Een label toevoegen

**Label toevoegen** opent een dialoogvenster met de twee velden van het label, beide verplicht:

| Veld | Betekenis |
|---|---|
| **Label** | De tekst van het label, zoals PRODUCTION, hooguit 40 tekens |
| **Kleur** | Blauw, groen, oranjegeel, oranje, rood of grijs, als ronde stalen; eerst rood |

Een voorbeeld toont de kopbalk met alle ingeschakelde labels en het nieuwe terwijl het wordt getypt. Een nieuw label is ingeschakeld en komt na de andere. De pagina ervan heeft één tabblad, **Details**, met dezelfde velden, de **Volgorde** onder de labels (laagste eerst), de schakelaar **Ingeschakeld** en het voorbeeld, allemaal vastgelegd met **Opslaan**.

### Het omgevingslabel van 7.2

Tot en met 7.2 stelde **Instellingen > Uiterlijk > Omgeving** één label naast het logo in.

Met één label lezen PRODUCTION EU en PRODUCTION US allebei PRODUCTION wanneer meerdere instanties naast elkaar open staan. Vanaf 7.3.0 maakt de upgrade van dat label het eerste van de lijst, met zijn tekst, zijn kleur en of het werd getoond, en tot en met 7.13 opent het oude adres **Omgeving** de lijst.

### Labels in de config seed

Vanaf 7.3.0 declareert de [config seed](seed/) labels in zijn sectie `labels`, elk met de tekst en optioneel de kleur:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` is een van `blue`, `green`, `amber`, `orange`, `red` of `grey`, en `position` bepaalt de volgorde, laagste eerst. Een label dat in de seed is gedeclareerd, is op zijn pagina alleen-lezen, zoals elk [beheerd object](seed/managed-objects.html).
