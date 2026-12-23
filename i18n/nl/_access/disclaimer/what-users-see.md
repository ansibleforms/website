---
layout: default
title: "Wat gebruikers zien"
parent: "Disclaimer"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Wat gebruikers zien
{: .no_toc }

Het dialoogvenster, wanneer het terugkomt, en wat de API tot dan antwoordt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders: wat een ingeschakelde disclaimer verandert voor gebruikers en voor scripts.

---

## Het dialoogvenster

Met een ingeschakelde versie krijgt elke gebruiker die zich aanmeldt haar vóór al het andere in een dialoogvenster, admins inbegrepen:

1. Ze lezen de titel en de tekst.
2. Ze vinken het selectievakje aan en klikken op **Accepteren**. **Weigeren**, in rood, meldt ze in plaats daarvan af.

Vanaf 7.3.0 is de pagina achter het dialoogvenster vervaagd totdat ze antwoorden.

---

## Wanneer gebruikers opnieuw worden gevraagd

Een gebruiker accepteert elke versie één keer, dus bij de volgende aanmelding wordt het niet opnieuw gevraagd. In deze gevallen wel:

| Wat een admin doet | Wie opnieuw wordt gevraagd |
|---|---|
| Schakelt [een andere versie](versions.html#enabling-a-version) in | Elke gebruiker die die versie nog niet accepteerde |
| Slaat een [gewijzigde tekst](versions.html#changing-the-text) op met **Iedereen opnieuw vragen** | Elke gebruiker |
| Gebruikt [**Opnieuw vragen**](acceptances.html#asking-users-again) op acceptaties | Die gebruikers |

Ze krijgen het dialoogvenster bij hun volgende pagina of actie, zonder zich opnieuw aan te melden.

---

## Wat de API antwoordt

Totdat de gebruiker accepteert, beantwoordt de API de aanroepen van zijn sessie met status `403` en de code `disclaimer_required`. Drie dingen blijven werken:

- `/api/v2/disclaimer`, om haar te lezen, te accepteren of te weigeren.
- `/api/v2/profile`, het eigen profiel van de gebruiker.
- De live events die de browser volgt.

Een [API-token](../profile/api-token.html) wordt het nooit gevraagd, omdat een script niemand heeft die kan klikken.
