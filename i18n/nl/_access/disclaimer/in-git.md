---
layout: default
title: "In git"
parent: "Disclaimer"
nav_order: 4
translated_from: 4e2fe204af1656830a6e4334185ea5497beedb22
---

# In git
{: .no_toc }

De versies van de disclaimer in een repository of in de seed bewaren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: de teksten kunnen vanaf 7.8.0 in git staan, gereviewd zoals elk ander bestand. Wie ze accepteerde, blijft alleen in de app.

---

## Waar je ze schrijft

Beide plaatsen nemen dezelfde items:

| Plaats | Sleutel | Meer erover |
|---|---|---|
| Een repository met `use_for_disclaimer` | `controller_disclaimer:` | [Configuratie als code](../repositories/config-as-code.html) en het type [Disclaimer](../repositories/config-types.html#disclaimer) ervan |
| De config seed | `disclaimer:`, met de versies onder `items:` | [Voorbeeld](../seed/example.html) |

Bijvoorbeeld, in een repository:

```yaml
controller_disclaimer:
  - version: 2
    title: Terms of use
    text: |
      This system is for authorised use only.
      Everything you do in it is recorded.
    checkbox_label: I have read and agree to these terms.
    enabled: true
```

---

## De velden

Een versie wordt gevonden op haar nummer, dus wijzig nooit het nummer van een versie die al in gebruik is:

| Veld | Betekenis |
|---|---|
| `version` | Het nummer, vanaf 1. Verplicht |
| `title`, `text`, `checkbox_label` | Wat het dialoogvenster toont: een titel en een label van hooguit 200 tekens, een tekst van hooguit 20000 |
| `enabled` | Of gebruikers deze versie accepteren; hoogstens één versie |
| `ask_again` | Met een gewijzigde titel, tekst of label vraagt `true` iedereen die haar accepteerde opnieuw |

---

## Een tekst in git wijzigen

Wat je schrijft, hangt af van wie het opnieuw gevraagd moet worden:

| Wat je wilt | Wat je wijzigt |
|---|---|
| Een typfout herstellen, en niemand opnieuw vragen | De tekst van de versie |
| De tekst wijzigen, en iedereen opnieuw vragen | De tekst, met `ask_again: true` |
| Nieuwe voorwaarden, met behoud van wat over de oude is vastgelegd | Voeg een item toe met de volgende `version` en `enabled: true`, en zet het oude op `enabled: false` |
