---
layout: default
title: "Haftungsausschluss"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# Haftungsausschluss
{: .no_toc }

Bedingungen, die jeder Benutzer einmal akzeptiert, bevor er die App verwendet, samt Aufzeichnung, wer welche Version wann akzeptiert hat
{: .fs-6 .fw-300 }

---

Für Administratoren: Lassen Sie jeden Benutzer Nutzungsbedingungen akzeptieren, unter **Einstellungen > Zugriff > Haftungsausschluss**, mit der Rollenoption `showSettings` oder, ab 7.13.0, `showAccessSettings`.

---

## Funktionsweise

Ein Haftungsausschluss besteht aus einem Titel, einem Text und einem Kontrollkästchen, aufbewahrt in nummerierten Versionen:

1. Sie [fügen eine Version hinzu](disclaimer/versions.html#adding-a-version), mit Ihrem Text. Noch sieht sie niemand.
2. Sie [aktivieren sie](disclaimer/versions.html#enabling-a-version). Höchstens eine Version ist aktiviert: die, die Benutzer akzeptieren.
3. Jeder Benutzer [akzeptiert sie einmal](disclaimer/what-users-see.html), nach der Anmeldung, und bis dahin tut die App nichts anderes für ihn.
4. Jede [Zustimmung](disclaimer/acceptances.html) wird festgehalten: wer, welche Version, wann und von wo.

Ist keine Version aktiviert, wird niemand etwas gefragt.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Was Benutzer sehen](disclaimer/what-users-see.html) | Der Dialog, wann er wiederkommt und was die API bis dahin antwortet |
| [Versionen](disclaimer/versions.html) | Eine Version hinzufügen, aktivieren, ändern und löschen |
| [Zustimmungen](disclaimer/acceptances.html) | Wer zugestimmt hat, und einige Benutzer erneut fragen |
| [In Git](disclaimer/in-git.html) | Die Versionen in einem Repository oder im Seed aufbewahren |

Ab 7.3.0 listet die Seite jede Version auf, und jede Version hat eine eigene Seite. Bis 7.2 hatte sie stattdessen drei Tabs (**Allgemein**, **Versionen** und **Zustimmungen**); das Upgrade behält jede Version.
