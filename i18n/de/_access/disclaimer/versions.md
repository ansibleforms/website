---
layout: default
title: "Versionen"
parent: "Haftungsausschluss"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versionen
{: .no_toc }

Eine Version des Haftungsausschlusses hinzufügen, aktivieren, ändern und löschen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren: Jede Version bewahrt einen Text so auf, wie ihm zugestimmt wurde, sodass Sie immer sagen können, was ein Benutzer akzeptiert hat.

---

## Die Liste der Versionen

Ab 7.3.0 listet **Einstellungen > Zugriff > Haftungsausschluss** die Versionen auf, die neueste zuerst:

| Spalte | Bedeutung |
|---|---|
| **Aktiviert** | Ob dies die Version ist, die Benutzer akzeptieren; höchstens eine ist aktiviert |
| **Version** | Ihre Nummer, ab 1 hochgezählt |
| **Titel** | Der Titel ihres Dialogs |
| **Veröffentlicht von** | Wer sie hinzugefügt hat |
| **Veröffentlicht** | Wann |
| **Zustimmungen** | Wie viele Benutzer sie akzeptiert haben |

Ein Klick auf eine Zeile oder **Bearbeiten** im Menü der Zeile öffnet die [Seite der Version](#a-versions-page). Das Menü enthält außerdem **Aktivieren** oder **Deaktivieren** sowie **Löschen**.

---

## Eine Version hinzufügen

**Hinweis hinzufügen** öffnet einen Dialog für eine neue Version mit der nächsten Nummer, die erst aktiviert ist, wenn Sie sie aktivieren:

| Feld | Bedeutung |
|---|---|
| **Titel** | Der Titel des Dialogs, etwa Nutzungsbedingungen, höchstens 200 Zeichen |
| **Text** | Der Text, dem die Benutzer zustimmen, höchstens 20000 Zeichen. Reiner Text: Zeilenumbrüche bleiben erhalten |
| **Kontrollkästchen** | Was Benutzer anhaken, bevor sie akzeptieren können, anfangs „Ich habe diese Bedingungen gelesen und stimme ihnen zu.“, höchstens 200 Zeichen |

Alle drei sind erforderlich. Die bis dahin aktivierte Version bleibt die, die Benutzer akzeptieren, sodass sich ein neuer Text im Voraus vorbereiten lässt.

---

## Die Seite einer Version

Ab 7.3.0 hat jede Version eine eigene Seite mit zwei Tabs:

| Tab | Was er enthält |
|---|---|
| **Details** | Der Titel, der Text, die Beschriftung des Kontrollkästchens und der Schalter **Aktiviert**, alle durch **Speichern** geschrieben |
| **Zustimmungen** | Wer diese Version akzeptiert hat, siehe [Zustimmungen](acceptances.html) |

**Vorschau** zeigt den Dialog so, wie Benutzer ihn sehen werden, mit Ihren Änderungen, noch bevor sie gespeichert sind. Das Suchfeld über den Tabs durchsucht beide gleichzeitig: die Felder unter **Details** und die Zeilen unter **Zustimmungen**.

---

## Eine Version aktivieren

**Aktivieren** im Menü einer Zeile oder der Schalter **Aktiviert** auf der Seite der Version macht diese Version zu der, die Benutzer akzeptieren, und schaltet die anderen aus.

Benutzer, die diese Version bereits akzeptiert haben, werden nicht erneut gefragt, sodass eine frühere Version wieder aktiviert werden kann, ohne alle zu fragen.

**Deaktivieren** bei der aktivierten Version schaltet den Haftungsausschluss aus, bis wieder eine Version aktiviert wird; die Versionen und Zustimmungen bleiben.

---

## Den Text ändern

**Speichern** bei einem geänderten Titel, Text oder Text des Kontrollkästchens, den Benutzer bereits akzeptiert haben, fragt **Alle erneut fragen?**:

| Antwort | Was passiert |
|---|---|
| **Alle erneut fragen** | Die Zustimmungen zu dieser Version werden gelöscht, und jeder Benutzer akzeptiert sie erneut |
| **Als Korrektur behalten** | Der Text wird überschrieben, etwa wegen eines Tippfehlers, und die Zustimmungen zählen weiterhin: Niemand wird erneut gefragt |

Eine Version, die noch niemand akzeptiert hat, wird ohne Rückfrage gespeichert.

Beide Antworten ersetzen den Text, dem die Benutzer zugestimmt haben. Wenn Sie ihn und den Nachweis, wer ihn akzeptiert hat, behalten müssen, [fügen Sie eine neue Version hinzu](#adding-a-version) und aktivieren Sie diese.

---

## Eine Version löschen

**Löschen**, im Zeilenmenü oder auf der Seite der Version, entfernt die Version **und den Nachweis, wer sie akzeptiert hat**. Wird die aktivierte Version gelöscht, ist der Haftungsausschluss ausgeschaltet.

Um Benutzer nicht mehr zu fragen, den Nachweis aber zu behalten, deaktivieren Sie die Version stattdessen.
