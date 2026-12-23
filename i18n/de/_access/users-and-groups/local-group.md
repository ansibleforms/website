---
layout: default
title: "Lokale Gruppen"
parent: "Benutzer und Gruppen"
nav_order: 2
translated_from: f0cae634a85840cbd926079e5c82ecf181a87d8c
---

# Lokale Gruppen
{: .no_toc }

Eine Gruppe hinzufügen, ihre Benutzer und ihre Rollen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: mehreren lokalen Benutzern auf einmal dieselben Rollen geben.

---

## Eine Gruppe hinzufügen

Ab 7.8.0 öffnet **Gruppe hinzufügen** den Assistenten **Neue Gruppe** in drei Schritten: **Details** (der Name und die Beschreibung), **Benutzer** (die lokalen Benutzer, die in die Gruppe kommen) und **Rollen** (die Rollen, die sie erhält, damit ihre Benutzer sie haben). Nur der Name ist erforderlich. **Speichern** im letzten Schritt erstellt die Gruppe, fügt dann die Benutzer hinzu und vergibt die Rollen: Was dabei fehlschlägt, wird in einer Meldung genannt, und die Gruppe bleibt bestehen.

---

## Die Seite einer Gruppe

Die Seite einer Gruppe, `/settings/groups/<id>`, hat diese Tabs:

| Tab | Was er zeigt |
|---|---|
| **Details** | Den Namen und die Beschreibung |
| **Benutzer** | Die Benutzer in der Gruppe; **Benutzer hinzufügen** fügt einen hinzu, das Menü einer Zeile oder die Kontrollkästchen entfernen einen |
| **Rollen** | Die Rollen, die die Gruppe nennen; **Rolle hinzufügen** gibt ihr eine, **Aus Rolle entfernen** nimmt sie ihr wieder |
| **Formulare** | Die Formulare, die diese Rollen öffnen |

Eine Gruppe mit Benutzern kann nicht gelöscht werden: Entfernen Sie zuerst ihre Benutzer. Die Gruppe `admins` kann nie gelöscht oder umbenannt werden.
