---
layout: default
title: "Was Benutzer sehen"
parent: "Haftungsausschluss"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Was Benutzer sehen
{: .no_toc }

Der Dialog, wann er wiederkommt und was die API bis dahin antwortet
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: was ein aktivierter Haftungsausschluss für Benutzer und für Skripte ändert.

---

## Der Dialog

Ist eine Version aktiviert, erhält jeder Benutzer, der sich anmeldet, sie vor allem anderen in einem Dialog, Admins eingeschlossen:

1. Er liest ihren Titel und ihren Text.
2. Er setzt das Häkchen im Kontrollkästchen und klickt dann auf **Akzeptieren**. **Ablehnen**, in Rot, meldet ihn stattdessen ab.

Ab 7.3.0 ist die Seite hinter dem Dialog unscharf, bis er antwortet.

---

## Wann Benutzer erneut gefragt werden

Ein Benutzer akzeptiert jede Version einmal, die nächste Anmeldung fragt also nicht erneut. Diese Aktionen schon:

| Was ein Admin tut | Wer erneut gefragt wird |
|---|---|
| Aktiviert [eine andere Version](versions.html#enabling-a-version) | Jeder Benutzer, der diese nicht akzeptiert hat |
| Speichert einen [geänderten Text](versions.html#changing-the-text) mit **Alle erneut fragen** | Jeder Benutzer |
| Verwendet [**Erneut anfragen**](acceptances.html#asking-users-again) bei Zustimmungen | Diese Benutzer |

Sie erhalten den Dialog bei ihrer nächsten Seite oder Aktion, ohne sich neu anzumelden.

---

## Was die API antwortet

Bis der Benutzer zustimmt, beantwortet die API die Aufrufe seiner Sitzung mit dem Status `403` und dem Code `disclaimer_required`. Drei Dinge funktionieren weiterhin:

- `/api/v2/disclaimer`, um ihn zu lesen, anzunehmen oder abzulehnen.
- `/api/v2/profile`, das eigene Profil des Benutzers.
- Die Live-Ereignisse, denen der Browser folgt.

Ein [API-Token](../profile/api-token.html) wird nie gefragt, da in einem Skript niemand klicken kann.
