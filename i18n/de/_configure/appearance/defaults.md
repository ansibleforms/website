---
layout: default
title: Standardwerte
parent: Erscheinungsbild
nav_order: 1
translated_from: 10ca7ddd084d519e1df311e9dad9d9a8943dda09
---

# Standardwerte
{: .no_toc }

Design, Sprache, Datum und Menübreite für Benutzer ohne eigene Wahl
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Standardwerte

**Standardwerte** legt fest, wie die App für einen Benutzer aussieht, der in seinen [Einstellungen](../profile/preferences.html) keine eigene Wahl getroffen hat; die eigene Wahl eines Benutzers hat immer Vorrang:

| Feld | Auswahl | Ohne Auswahl |
|---|---|---|
| **Standarddesign** | Dem Browser folgen, Hell, Dunkel oder Farbe, mit einer von 12 Farben für Farbe | Dem Browser folgen (bis 7.2 Hell) |
| **Standardsprache** | Die Sprachen der App, gespeichert in [`DEFAULT_LANGUAGE`](../customization/server.html#env_DEFAULT_LANGUAGE) | Englisch |
| **Standard-Formularansicht** | Kacheln oder Liste, für die Formularseite | Kacheln |
| **Standard-Menübreite** | 16 bis 32 rem, für die linken Menüs | 21 rem |
| **Standard-Zeitzone** | UTC, der Browser jedes Benutzers oder eine beliebige Zone nach Namen | UTC |
| **Standard-Datumsformat** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` oder `DD.MM.YYYY`, jeweils mit dem heutigen Datum angezeigt | `YYYY-MM-DD` |

Die Sprache ist eine Umgebungsvariable und gilt ohne Neustart. Ist [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT) auf `0` gesetzt, zeigt die Seite sie schreibgeschützt an.

Die Menübreite gilt für die linken Menüs von Benutzern, die keine eigene gewählt haben, per Ziehen am Rand oder in ihren [Einstellungen](../profile/preferences.html).

Ab 7.11.0 ist die Seite wie die Einstellungen im Profil in Tabs aufgeteilt: zuerst **Design**, dann die anderen alphabetisch nach ihrem Titel in der Sprache des Benutzers, auf Deutsch **Datum und Uhrzeit** (Zeitzone und Datumsformat, mit einer Vorschau der aktuellen Uhrzeit), **Layout** (Formularansicht und Menübreite) und **Sprache**. Ihr Suchfeld listet die Treffer unter dem Namen jedes Tabs auf.

---

## Dem Browser folgen

Ab 7.3.0 zeigt **Dem Browser folgen** jedem Benutzer das helle oder dunkle Design, das sein Browser verlangt, und wechselt mit ihm.

Es ist der Standard, wenn kein Standarddesign gewählt ist, daher folgt eine neue Installation dem Browser. Fährt man mit dem Mauszeiger über eine der Farben von **Farbe**, zeigt das eine Vorschau der App in dieser Farbe; das bisherige Design kehrt zurück, sobald der Zeiger sie verlässt, und nichts wird vor **Speichern** übernommen.
