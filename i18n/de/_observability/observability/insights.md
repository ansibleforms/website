---
layout: default
title: "Einblicke"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Einblicke
{: .no_toc }

Was die letzten Tage ergeben haben: die Läufe, die Änderungen, die Fehler und die Genehmigungen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ab 7.14.0 fassen die Seiten unter Einblicke die Jobs eines Zeitraums zusammen. Der [Zeitraum, das Diagramm und die Tabelle](./#the-period) funktionieren auf allen gleich.

---

## Formularläufe

Wie oft jedes Formular läuft, wie viele Läufe gelingen und wie lange sie dauern. Ein Lauf ist ein beendeter Job; die Schritte eines Multistep-Formulars oder eines Workflows zählen nicht einzeln:

| Karte | Was sie zeigt |
|---|---|
| **Läufe** | Die beendeten Jobs, egal wie sie endeten |
| **Erfolgsquote** | Der Anteil der erfolgreichen an den erfolgreichen und fehlgeschlagenen. Ein Job, der mit einer Warnung endete, zählt als erfolgreich |
| **Fehlgeschlagene Läufe** | Die Jobs, die fehlgeschlagen sind |
| **Mittlere Dauer** | Wie lange die erfolgreichen Läufe dauerten, ohne die Zeit, in der sie pausiert waren |
| **Mittlere Wartezeit** | Wie lange die Jobs auf einen Runner warteten |

Das Diagramm zeigt die Läufe danach, wie sie endeten: erfolgreich, fehlgeschlagen, abgebrochen, abgelehnt oder verwaist. Die Tabelle hat eine Zeile für jedes Formular, mit denselben Zahlen, seinem längsten Lauf, wie viele Benutzer es ausgeführt haben, wer es am häufigsten ausgeführt hat und seinem letzten Lauf.

Die Seite umfasst jeden noch aufbewahrten Job, auch die aus der Zeit vor 7.14.0. Nur die Wartezeit wird erst ab 7.14.0 erfasst.

---

## Host-Änderungen

Was die Jobs auf jedem Host geändert haben. Die Karten zählen die Änderungen sowie die Hosts, die Jobs und die Formulare, von denen sie stammen. Eine Änderung ist ein Task, den Ansible als changed meldet, und ein Job im [Check-Modus](../jobs/actions.html#check-mode) hat keine.

Die Tabelle hat eine Zeile für jeden Job und Host: die Tasks, die etwas geändert haben, das Formular, wer es gestartet und wer es genehmigt hat. Der Pfeil einer Zeile listet ihre Tasks einzeln auf, und die Nummer des Jobs öffnet den Job. Die Seite umfasst jeden noch aufbewahrten Job.

---

## Host-Fehler

Was auf jedem Host fehlschlug und warum. Die Karten zählen die Fehler sowie die Hosts, die Jobs und die Formulare, von denen sie stammen. Das Diagramm unterscheidet die fehlgeschlagenen Tasks von den Hosts, die **Nicht erreichbar** waren.

Die Tabelle ist die von **Host-Änderungen**, mit der Fehlermeldung jedes Tasks statt der Genehmiger. Was ein Playbook ignoriert oder mit rescue abfängt, ist kein Fehler, und ein Job, der fehlschlug, bevor er einen Host erreichte, steht nicht hier: Sie finden ihn auf der Seite [Jobs](jobs.html). Die Seite umfasst jeden noch aufbewahrten Job.

---

## Genehmigungen

Wie jede [Genehmigung](../forms/approval.html) endete. Eine Genehmigung mit mehreren Stufen zählt einmal für jede Stufe:

| Karte | Was sie zeigt |
|---|---|
| **Genehmigt** | Die Genehmigungen, die jemand erteilt hat |
| **Abgelehnt** | Die, die jemand abgelehnt hat |
| **Abgelaufen** | Die, über die niemand rechtzeitig entschieden hat, egal ob der Job dann weiterlief oder abgelehnt wurde |
| **Mittlere Wartezeit** | Wie lange die Jobs auf die Entscheidung warteten |

Die Tabelle hat für jede eine Zeile: das Formular, die Genehmigung, wer darüber entschieden hat und in wessen Auftrag, wie lange der Job wartete, das Ergebnis und den Kommentar. Die Nummer des Jobs öffnet den Job.

Der Verlauf beginnt mit 7.14.0 und wird 90 Tage aufbewahrt. Die Aktualisierung füllt ihn mit den Stimmen der 90 Tage davor, ohne die Wartezeit der Jobs und ohne die abgelaufenen Genehmigungen.
