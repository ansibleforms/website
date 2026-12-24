---
layout: default
title: "Disclaimer"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: f577fad02296fb204a6059b8318d6bff776d9bf4
---

# Disclaimer
{: .no_toc }

Voorwaarden die elke gebruiker één keer accepteert voordat hij de app gebruikt, vastgelegd met wie welke versie wanneer accepteerde
{: .fs-6 .fw-300 }

---

Voor beheerders: vraag elke gebruiker gebruiksvoorwaarden te accepteren, onder **Instellingen > Toegang > Disclaimer**, met de rolinstelling `showSettings` of, vanaf 7.13.0, `showAccessSettings`.

---

## Hoe het werkt

Een disclaimer is een titel, een tekst en een selectievakje, bewaard in genummerde versies:

1. Je [voegt een versie toe](disclaimer/versions.html#adding-a-version) met je tekst. Nog niemand ziet haar.
2. Je [schakelt haar in](disclaimer/versions.html#enabling-a-version). Er is hoogstens één versie ingeschakeld: degene die gebruikers accepteren.
3. Elke gebruiker [accepteert haar één keer](disclaimer/what-users-see.html), na het aanmelden, en tot dan doet de app niets anders voor hem.
4. Elke [acceptatie](disclaimer/acceptances.html) wordt vastgelegd: wie, welke versie, wanneer en vanwaar.

Zonder ingeschakelde versie wordt niemand iets gevraagd.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Wat gebruikers zien](disclaimer/what-users-see.html) | Het dialoogvenster, wanneer het terugkomt, en wat de API tot dan antwoordt |
| [Versies](disclaimer/versions.html) | Een versie toevoegen, inschakelen, wijzigen en verwijderen |
| [Acceptaties](disclaimer/acceptances.html) | Wie accepteerde, en sommige gebruikers opnieuw vragen |
| [In git](disclaimer/in-git.html) | De versies in een repository of in de seed bewaren |

Vanaf 7.3.0 toont de pagina elke versie, en heeft elke versie een eigen pagina. Tot en met 7.2 had ze in plaats daarvan drie tabbladen (**Algemeen**, **Versies** en **Acceptaties**); de upgrade behoudt elke versie.
