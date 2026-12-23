---
layout: default
title: "Ankündigungen"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Ankündigungen
{: .no_toc }

Nachrichten unter der Kopfzeile für alle, etwa ein Wartungsfenster, jede von ihrem Beginn bis zu ihrem Ende
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Informieren Sie alle Benutzer über ein Wartungsfenster oder eine Störung, unter **Einstellungen > Erscheinungsbild > Ankündigungen**.

Die Seite benötigt die Rollenoption `showSettings` oder `showAppearanceSettings`. Ab 7.3.0 ist es eine einzige Liste, und jede Ankündigung hat ihre eigene Seite und ihren eigenen Schalter Aktiviert.

---

## Wo sie erscheinen

Ankündigungen erscheinen als Zeile unter der Kopfzeile jeder Seite, für jeden angemeldeten Benutzer, jede in der Farbe ihres Typs.

Mehrere aktivierte können gleichzeitig erscheinen, die neueste zuerst. Die Anmeldeseite und ein in eine andere Website eingebettetes Formular zeigen keine.

Jede hat eine Schließen-Schaltfläche. Eine geschlossene Ankündigung bleibt in diesem Browser-Tab geschlossen, bis der Tab geschlossen wird oder bis sich ihre Nachricht oder ihr Enddatum ändert. Eine gespeicherte Ankündigung erreicht sofort jeden geöffneten Browser; eine, die ihr Start- oder Enddatum erreicht, wird dort innerhalb einer Minute ein- oder ausgeblendet.

---

## Eine Ankündigung hinzufügen

**Ankündigung hinzufügen** öffnet einen Assistenten in zwei Schritten. **Nachricht** fragt, was sie sagt:

| Feld | Bedeutung |
|---|---|
| **Nachricht** | Der Text, höchstens 500 Zeichen. Erforderlich. |
| **Typ** | Ihre Farbe und ihr Symbol: blau für Info (der Standard), gelb für Warnung, rot für Gefahr |

**Wann** fragt, wann sie erscheint:

| Feld | Bedeutung |
|---|---|
| **Startdatum** | Sie erscheint ab diesem Moment. Leer lassen, um sie sofort anzuzeigen. |
| **Enddatum** | Zu diesem Moment wird sie ausgeblendet und gelöscht. Leer lassen, um sie zu behalten, bis Sie sie löschen. |

Das Enddatum muss nach dem Startdatum und in der Zukunft liegen.

---

## Die Liste

**Einstellungen > Erscheinungsbild > Ankündigungen** listet jede Ankündigung auf, die noch nicht abgelaufen ist, mit diesen Spalten:

| Spalte | Bedeutung |
|---|---|
| **Aktiviert** | Ob sie von ihrem Beginn bis zu ihrem Ende unter der Kopfzeile erscheint (ab 7.3.0) |
| **Nachricht** | Der Text unter der Kopfzeile |
| **Typ** | Info, Warnung oder Gefahr |
| **Startdatum** | Wann sie zu erscheinen beginnt; `–`, wenn sie sofort erscheint |
| **Enddatum** | Wann sie endet; `–`, wenn sie bis zum Löschen erscheint |
| **Erstellt von** | Wer sie hinzugefügt hat |

Ein Klick auf eine Zeile oder **Bearbeiten** im Menü der Zeile öffnet die Seite der Ankündigung. Das Menü enthält außerdem **Aktivieren** oder **Deaktivieren** sowie **Löschen**.

Sobald ihr Enddatum verstrichen ist, wird eine Ankündigung gelöscht: Die Liste behält nur die kommenden und die gerade angezeigten.

---

## Die Seite einer Ankündigung

Ab 7.3.0 öffnet sich jede Ankündigung auf ihrer eigenen Seite, unter `/settings/announcements/<id>`, mit einem Tab, **Details**.

Sie enthält die Nachricht, den Typ, das Start- und das Enddatum sowie den Schalter **Aktiviert**, alle durch **Speichern** geschrieben. **Löschen** entfernt die Ankündigung. Der Seitentitel benennt sie nach den ersten Zeichen ihrer Nachricht.

---

## Eine Ankündigung ein- oder ausschalten

Ab 7.3.0 wird jede Ankündigung einzeln ein- oder ausgeschaltet, mit ihrem Schalter **Aktiviert**.

Eine neue Ankündigung ist aktiviert. **Deaktivieren** im Menü ihrer Zeile blendet sie unter der Kopfzeile sofort aus und behält sie in der Liste, und **Aktivieren** zeigt sie wieder von ihrem Startdatum bis zu ihrem Enddatum an. Der Schalter **Aktiviert** auf ihrer Seite tut dasselbe, sobald er mit **Speichern** gespeichert ist.

---

## Ankündigungen als Code

Ab 7.8.0 kann der [Config-Seed](seed/) Ankündigungen in seinem Abschnitt `announcements` deklarieren, und ein Repository kann sie für [Konfiguration als Code](repositories/config-as-code.html) aufbewahren.

Dort hat eine Ankündigung außerdem einen Namen, über den sie gefunden wird. Das Format finden Sie unter [Labels und Ankündigungen](repositories/config-types.html#labels-and-announcements). Eine im Seed deklarierte bleibt in der App bearbeitbar, und das nächste Anwenden schreibt die Werte des Seeds wieder dorthin, wo sie abweichen.

---

## Der Schalter Ankündigungen anzeigen aus 7.2

Bis 7.2 hatte ein Tab **Allgemein** einen Schalter **Ankündigungen anzeigen**, der alle auf einmal ein- oder ausschaltete.

Ab 7.3.0 gibt es diesen Schalter nicht mehr. War er aus, deaktiviert das Upgrade alle Ankündigungen, damit keine plötzlich erscheint: Aktivieren Sie die gewünschten wieder.
