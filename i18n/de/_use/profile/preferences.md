---
layout: default
title: "Einstellungen"
parent: "Ihr Profil"
nav_order: 2
translated_from: 89502d773e4c3c8559cc71c6f8f4f4a1199408ec
---

# Einstellungen
{: .no_toc }

Sprache, Design, Datum und Menübreite
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Einstellungen

Die Ansicht Einstellungen ändert, wie AnsibleForms für Sie aussieht. Jede Auswahl wird in dem Browser gespeichert, in dem Sie sie treffen, sodass ein anderer Browser oder Computer mit den Standardwerten beginnt.

| Einstellung | Auswahl | Auch einstellbar über |
|---|---|---|
| Sprache | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (Japanisch), 简体中文 (vereinfachtes Chinesisch) | die Flagge in der Kopfzeile |
| Design | Dem Browser folgen, Hell, Dunkel oder Farbe (eine Kopfzeile in einer Farbe Ihrer Wahl) | das Sonnensymbol in der Kopfzeile |
| Formularansicht | Kacheln oder Liste | die Schaltfläche auf der Seite Formulare |
| Menübreite | 16 bis 32 rem | Ziehen am Rand eines Menüs |
| Zeitzone | UTC, die Zone dieses Browsers oder jede Zone nach Namen | nur hier |
| Datumsformat | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` oder `DD.MM.YYYY` | nur hier |

Ab 7.11.0 ist die Ansicht in Tabs gegliedert, jeder unter seiner eigenen Adresse (`/profile/preferences/<tab>`): zuerst **Design**, dann die anderen alphabetisch nach ihrem Titel in Ihrer Sprache, auf Deutsch **Datum und Uhrzeit** (Zeitzone und Datumsformat), **Layout** (Formularansicht und Menübreite, unter `/profile/preferences/appearance`) und **Sprache**. Das Suchfeld darüber listet die passenden Einstellungen unter dem Namen ihres Tabs auf. Eine Auswahl ist ein Entwurf bis **Speichern**, und wer die Ansicht mit einer ungespeicherten Änderung verlässt, wird zuerst gefragt.

**Dem Browser folgen** wechselt zwischen hell und dunkel wie der Browser und ändert sich mit ihm. Es ist ab 7.3.0 das Standarddesign, sofern Ihr Administrator kein anderes wählt. Das Darüberfahren über eine Farbe des Designs **Farbe**, hier oder im Designmenü der Kopfzeile, zeigt die App in dieser Farbe als Vorschau, und das vorherige Design kehrt zurück, wenn der Zeiger die Palette verlässt; es ändert sich nichts bis zu einem Klick.

---

## Die linken Menüs

Ab 7.11.0 lassen sich die linken Menüs des Designers, der Einstellungen, der Jobs und Ihres Profils sowie die Kategorienliste der Formularseite in der Breite ändern und ausblenden.

Ziehen Sie den rechten Rand eines linken Menüs, um es zwischen 16 und 32 rem breit zu machen, standardmäßig 21 rem, sofern Ihr Administrator nichts anderes festgelegt hat: Alle linken Menüs übernehmen die neue Breite. Ein Doppelklick auf den Rand stellt die Standardbreite wieder her.

Die Menüschaltfläche, drei Striche vor dem Logo in der Kopfzeile, blendet das linke Menü aus und wieder ein. Beim Darüberfahren werden ihre Striche zu einem Pfeil, der zeigt, wohin ein Klick das Menü bringt: nach links, solange es sichtbar ist, nach rechts, solange es ausgeblendet ist. Die Schaltfläche erscheint nur auf Seiten mit einem linken Menü und erst ab Tablet-Breite, denn auf einem Smartphone steht das Menü über der Seite.

Die Breite und ob das Menü ausgeblendet ist, werden wie die anderen Einstellungen in diesem Browser gespeichert.

---

## Desktop-Benachrichtigungen

Ab 7.12.0 haben Desktop-Benachrichtigungen eine eigene Ansicht, **Profil > Benachrichtigungen**, beschrieben unter [Benachrichtigungen](notifications.html); davor waren sie ein Tab hier.

---

## Zeitzone

Datum und Uhrzeit werden in ganz AnsibleForms in der Zeitzone angezeigt, die Sie wählen. Das umfasst Start- und Endzeiten von Jobs, das Audit-Protokoll, die Statusseite, Backups, gespeicherte Jobs und den Ablauf eines API-Token. Einmal gespeichert, gilt die neue Zeitzone sofort auf jeder Seite, ohne Neuladen. Hinter einer Uhrzeit steht der Kurzname ihrer Zeitzone, etwa `2026-10-12 09:00:00 CEST`.

Solange Sie keine wählen, gilt die Zeitzone, die Ihr Administrator für alle festgelegt hat (**Einstellungen > Erscheinungsbild > Standardwerte**, siehe [Erscheinungsbild](../appearance.html)), **UTC**, sofern nicht geändert. **Dieser Browser** folgt der Zeitzone Ihres Computers, und die Liste enthält jede Zone nach Namen, etwa `Europe/Madrid`. Die Karte zeigt die aktuelle Uhrzeit in der gewählten Zone und im gewählten Format.

---

## Datumsformat

Das Datumsformat legt fest, wie der Datumsteil jedes Datums aussieht, jede Auswahl mit dem heutigen Datum angezeigt: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` oder `DD.MM.YYYY`. Solange Sie keines wählen, gilt das Standard-Datumsformat Ihres Administrators, `YYYY-MM-DD`, sofern nicht geändert. Wie die anderen Auswahlen wird es in diesem Browser gespeichert.

---

## Was die Zeiten des Servers behält

Zwei Ausnahmen behalten die eigenen Zeiten des Servers:

- **Das Serverprotokoll und die Jobausgabe** sind Text mit den Zeiten, die der Server hineingeschrieben hat.
- **Zeiten, die Sie eingeben**, etwa wann ein geplanter Job laufen soll, und Cron-Zeitpläne funktionieren wie bisher.
