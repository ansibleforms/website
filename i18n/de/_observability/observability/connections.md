---
layout: default
title: "Verbindungen"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Verbindungen
{: .no_toc }

Ob die Repositories, die Runner, die Builder und die Benachrichtigungen funktionieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ab 7.14.0 zeigen die Seiten unter Verbindungen, was aus den unter **Einstellungen > Verbindungen** eingerichteten Systemen geworden ist. Der [Zeitraum, das Diagramm und die Tabelle](./#the-period) funktionieren auf allen gleich.

---

## Repositories

Jeder Pull und Push der [Repositories](../repositories/). Ein Clone und ein Reset zählen als Pulls:

| Karte | Was sie zeigt |
|---|---|
| **Pulls** | Die Pulls, auch die fehlgeschlagenen |
| **Pushes** | Die Pushes, auch die fehlgeschlagenen |
| **Fehlgeschlagen** | Die Pulls und Pushes, die fehlgeschlagen sind |
| **Mittlere Dauer** | Wie lange die erfolgreichen gedauert haben |

Die Tabelle hat für jeden eine Zeile: das Repository, wer oder was ihn gestartet hat, wie lange er dauerte, ob er gelang, und wenn er fehlschlug, die Fehlermeldung von Git. Gestartet wird einer von einem Benutzer, einem Zeitplan, einem Workflow, dem Start des Servers oder einer Änderung der Einstellungen. Einer, dessen Knoten mittendrin stoppte, erscheint als **Unterbrochen**.

Die Karten und das Diagramm zählen jeden Pull und Push, und die Tabelle listet die letzten 1000 auf. Der Verlauf beginnt mit 7.14.0 und wird 90 Tage aufbewahrt.

---

## Runner

Ob die Runner nachkommen oder mehr Plätze brauchen:

| Karte | Was sie zeigt |
|---|---|
| **Jetzt laufend** | Die laufenden Jobs von den Plätzen aller Runner, die auf einen Platz wartenden und wie viele Runner verbunden sind. Sie trägt den Hinweis **Getrennt**, wenn einer es nicht ist, und **Voll**, wenn kein Platz frei ist |
| **Höchstens gleichzeitig** | Die meisten Jobs, die im Zeitraum gleichzeitig liefen, und der Durchschnitt |
| **Beendete Jobs** | Die Jobs, die endeten, und wie viele davon fehlschlugen |
| **Zeit mit wartenden Jobs** | Wie lange mindestens ein Job auf einen Platz wartete |

Das Diagramm zeigt die beendeten Jobs danach, wie sie endeten. Die Tabelle hat eine Zeile für jede Stunde und jeden Runner, mit denselben Zahlen und der Zeit, die der Runner getrennt war.

Wenn Jobs oft warten, geben Sie den Runnern mehr Plätze oder fügen Sie einen Runner hinzu. AWX, Jenkins und die anderen externen Produkte haben eine eigene Warteschlange, die AnsibleForms nicht sieht: Ihre Jobs zählen alle als laufend.

Der Verlauf beginnt mit 7.14.0 und wird 90 Tage aufbewahrt. Die beendeten Jobs werden aus den Jobs gelesen, daher zeigen auch die Tage davor diese.

---

## Builder

Dieselbe Seite für die [Builder](../rte/builder.html), über die Images, die sie bauen: Die Karten, das Diagramm, die Tabelle und der Verlauf sind die von **Runner**.

---

## Benachrichtigungen

Die Benachrichtigungen, die AnsibleForms über die [Kanäle](../notification-channels.html) gesendet hat, und die nicht gesendeten:

| Karte | Was sie zeigt |
|---|---|
| **Benachrichtigungen** | Alle, eine für jeden Kanal |
| **Erfolgsquote** | Der Anteil der gesendeten an den gesendeten und fehlgeschlagenen |
| **Fehlgeschlagen** | Die, die nicht gesendet werden konnten |
| **Übersprungen** | Die nicht versuchten, etwa wenn der Kanal ausgeschaltet ist oder es keinen Mailserver gibt |

Die Tabelle hat für jede eine Zeile: den Kanal und seinen Typ, worum es ging, das Formular, die Empfänger einer Mail, das Ergebnis und den Grund. Die Nummer des Jobs öffnet den Job. Die Nachricht selbst wird nicht aufbewahrt.

Der Verlauf beginnt mit 7.14.0 und wird 90 Tage aufbewahrt.
