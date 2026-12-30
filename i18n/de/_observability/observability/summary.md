---
layout: default
title: "Zusammenfassung"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Zusammenfassung
{: .no_toc }

Was Aufmerksamkeit braucht, die Jobs eines Zeitraums und das System auf einen Blick
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was Aufmerksamkeit braucht

Diese Zeilen stehen oben auf der Seite, nur solange es etwas anzusehen gibt. Ein Klick auf eine öffnet ihre Seite, und das × schließt sie, bis Sie die Seite erneut öffnen:

| Zeile | Erscheint, wenn |
|---|---|
| **Heute beendete Jobs, die Aufmerksamkeit erfordern** | Ein Job des Zeitraums endete mit einer Warnung |
| **Runner, die auf Genehmigung warten** | Ein Runner oder ein Builder um Aufnahme bat |
| **Nicht verbunden** | Ein eingeschalteter Runner oder Builder nicht verbunden ist |
| **Repository mit fehlgeschlagenem Pull** | Der letzte Pull eines Repositorys fehlschlug |
| **Repository mit fehlgeschlagenem Push** | Der letzte Push eines Repositorys fehlschlug |
| **Festplatte fast voll** | Die Festplatte des Datenordners zu 85 % oder mehr belegt ist |
| **Prüfungen mit Warnung** | Eine Prüfung der Seite [Status](status.html) gelb ist; eine rote bekommt eine eigene Zeile |

---

## Die Jobs

Ab 7.14.0 zeigt die Seite den neben dem Titel gewählten [Zeitraum](./#the-period), beim Öffnen heute. Ihre Karten zählen die Jobs, die jetzt geplant sind, laufen, pausiert sind und auf eine Genehmigung warten, und die, die im Zeitraum erfolgreich waren und fehlschlugen. Ein Klick auf eine Karte öffnet ihren Tab auf der Seite [Jobs](jobs.html). In 7.13 listete die Seite die Jobs von heute selbst auf.

Unter den Karten stehen die Läufe des Zeitraums, als Diagramm danach, wie sie endeten, mit ihrer Anzahl, der Erfolgsquote und den fehlgeschlagenen. Ein Klick auf einen Tag des Diagramms zeigt nur diesen Tag, auch in den Karten und den letzten Fehlschlägen. Der Titel führt zu [Formularläufe](insights.html#form-runs), für denselben Zeitraum.

---

## Das System

Vier Karten zeigen, wie es der Instanz jetzt geht, unabhängig vom Zeitraum. Jede öffnet ihre Seite:

| Karte | Was sie zeigt |
|---|---|
| **Runner** | Wie viele der eingeschalteten verbunden sind, mit den Jobs, die sie ausführen, und denen, die auf einen warten |
| **Rechenleistung** | Die genutzte CPU |
| **Arbeitsspeicher** | Der belegte Arbeitsspeicher |
| **Speicher** | Wie voll die Festplatte des Datenordners ist |

---

## Die letzten Fehlschläge

Die letzten fünf Jobs, die im Zeitraum fehlgeschlagen sind, jeder mit dem Host, auf dem er fehlschlug, und dem Grund. Ein Klick auf einen öffnet den Job, und der Titel führt zu [Host-Fehler](insights.html#host-failures).

---

## Wie aktuell sie ist

Die Seite liest die Jobs alle 30 Sekunden und sofort, wenn sich ein Job, ein Runner oder ein Repository ändert. Das Diagramm folgt höchstens jede Minute. Die Prüfungen der Seite **Status** fragen andere Systeme ab, daher laufen sie seltener: beim Öffnen der Seite, danach alle 5 Minuten und mit **Aktualisieren**.
