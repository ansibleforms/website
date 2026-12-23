---
layout: default
title: "Die Seite der Zeitpläne"
parent: "Zeitpläne"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# Die Seite der Zeitpläne
{: .no_toc }

Alle Zeitpläne in einer Liste und die Seite jedes einzelnen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Benutzer mit `allowScheduledJobs`: die Zeitpläne finden, ändern, ausführen und ausschalten.

---

## Die Liste der Zeitpläne

**Jobs > Geplant** listet jeden Zeitplan auf und braucht `allowScheduledJobs`; eine Zeile öffnet die eigene Seite des Zeitplans.

| Spalte | Zeigt |
|---|---|
| **Aktiviert** | Ob der Zeitplan nach seiner eigenen Zeitsteuerung läuft |
| **Name** und **Formular** | Den Zeitplan und das Formular, das er ausführt |
| **Zeitplan** | Seine Zeitsteuerung in Klartext, etwa *At 02:00 AM*; fahren Sie mit der Maus darüber, um den Cron oder die Regel selbst zu sehen |
| **Letzter Lauf** | Wann er zuletzt lief |
| **Nächster Lauf** | Wann er als Nächstes läuft, ein Strich, wenn kein Lauf mehr ansteht |
| **Status** | Sein letzter Start: ob er einen Job gestartet hat, oder **Startet…**, während er einen startet |

Die Spalte **Zeitplan** zeigt einen einmaligen Zeitplan als **Einmaliger Lauf**. Eine rrule, die sich nicht in Klartext beschreiben lässt, wird unverändert angezeigt. Das Menü jeder Zeile bietet:

| Aktion | Was sie tut |
|---|---|
| **Bearbeiten** | Öffnet die Seite des Zeitplans |
| **Jetzt ausführen** | Führt den Zeitplan jetzt aus, ohne auf seine Zeitsteuerung zu warten |
| **Aktivieren** oder **Deaktivieren** | Schaltet den Zeitplan ein oder aus, je nachdem, was zutrifft, wie seine Spalte **Aktiviert** zeigt |
| **Löschen** | Entfernt den Zeitplan; er läuft sofort nicht mehr |

**Neuer Zeitplan** erstellt einen von Grund auf, in drei Schritten: **Details** (sein **Name**, seine **Beschreibung** und sein **Formular**), **Zeitplan** (seine Zeitsteuerung und sein Ende) und **Extra-Variablen**. **Extra-Variablen** ist YAML ohne Formular, das es füllt; fügen Sie die Werte, die das Playbook braucht, also selbst hinzu, als Dictionary (Schlüssel-Wert-Paare).

---

## Die Seite eines Zeitplans

Die Seite eines Zeitplans zeigt die Schritte seines Dialogs als Tabs, mit **Jetzt ausführen**, **Löschen** und **Speichern** oben rechts.

| Tab | Was er enthält |
|---|---|
| **Details** | **Name**, **Beschreibung**, **Formular**, dann **Letzter Start**, **Gestarteter Job**, **Letzter Lauf**, **Nächster Lauf** und **Aktiviert** |
| **Zeitplan** | Wie er gesteuert wird (siehe [Einen Zeitplan steuern](timing.html#timing-a-schedule)) und wie er endet (siehe [Das Ende eines Zeitplans](timing.html#the-end-of-a-schedule)) |
| **Extra-Variablen** | Das YAML, das der Job erhält; bei einem in Git gehaltenen Zeitplan auch die Prompts seiner Datei |
| **Läufe** | Die Jobs, die er gestartet hat, der neueste zuerst; eine Zeile öffnet den Job |

**Letzter Start** sagt als Status, wie sein letzter Start verlief: Bei einem fehlgeschlagenen steht beim Darüberfahren der Grund. **Gestarteter Job** verlinkt auf den Job, den er gestartet hat, sodass Sie ihn öffnen und sehen können, wie er endete. Der Tab **Läufe** listet die Jobs auf, die Sie sehen dürfen, mit dem Benutzer, als der sie liefen, ihrem Start, Ende, ihrer Dauer und ihrem Status; ihre Anzahl steht im Titel des Tabs.

Der Schalter **Aktiviert** pausiert einen Zeitplan, ohne ihn zu löschen, und wird mit **Speichern** gespeichert, wie jedes Feld der Seite. Ein ausgeschalteter Zeitplan bleibt mit seinen Einstellungen in der Liste, läuft aber nicht von selbst: Ein wiederkehrender überspringt seine Läufe, und ein einmaliger wartet über seinen Zeitpunkt hinaus, bis er wieder eingeschaltet wird. **Jetzt ausführen** führt ihn weiterhin bei Bedarf aus. Ein neuer Zeitplan ist eingeschaltet.
