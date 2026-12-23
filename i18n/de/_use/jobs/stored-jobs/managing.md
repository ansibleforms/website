---
layout: default
title: "Die Seite der gespeicherten Jobs"
parent: "Gespeicherte Jobs"
nav_order: 2
translated_from: 16e22dc0b82ec264d3b7252c3514d4fe7b552eba
---

# Die Seite der gespeicherten Jobs
{: .no_toc }

Die gespeicherten Jobs finden, ändern, öffnen und löschen
{: .fs-6 .fw-300 }

---

Für alle, deren Rolle `allowStoredJobs` hat: die Liste und was jede Zeile bietet.

**Jobs > Gespeichert** listet Ihre gespeicherten Jobs mit Formular, Benutzer, Sichtbarkeit (**Privat** oder **Geteilt**), Erstellungs- und Ablaufdatum auf. Ein Benutzer mit `showSettings` sieht die aller Benutzer. Was andere mit Ihnen geteilt haben, steht nicht hier: Sie finden es unter **Aus Speicher laden** im jeweiligen Formular.

Ab 7.6.0 öffnet `allowStoredJobs` allein **Jobs > Gespeichert** und seine Schaltfläche **Neuer gespeicherter Job**, wofür vorher auch `showSettings` oder `allowScheduledJobs` nötig war. Seine Liste **Formular** bietet die Formulare an, die Ihre Rollen öffnen; Benutzer mit `showSettings` oder `allowScheduledJobs` erhalten jedes Formular.

Ab 7.7.0 hat die Liste eine sortierbare Spalte **Zuletzt verwendet**, die genutzte gespeicherte Jobs von verwaisten abhebt.

- **Bearbeiten** öffnet die eigene Seite des gespeicherten Jobs: seine **Details** (Name, Beschreibung, Formular, Benutzer, ob er geteilt ist, wann er erstellt und zuletzt verwendet wurde und wann er entfernt wird), seine **Werte**, die gespeicherten Feldwerte als YAML, die sich dort ändern und speichern lassen, und seine **Läufe**.
- **Im Formular öffnen** öffnet sein Formular mit den gespeicherten Werten ausgefüllt; es läuft nichts, bis Sie absenden.
- **Löschen** entfernt ihn. Sie können Ihre eigenen gespeicherten Jobs ändern und löschen; Benutzer mit `showSettings` können das bei jedem.
