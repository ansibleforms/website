---
layout: default
title: In der App
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# In der App
{: .no_toc }

Die Glocke im Kopfbereich und die Benachrichtigungen Ihres Desktops
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Glocke

Ab 7.12.0 sammelt die Glocke im Kopfbereich, was auf Sie wartet, mit einer roten Zahl für die Summe.

Ein Klick öffnet immer ihr Menü: nur die Zeilen, bei denen etwas wartet, jede mit einer orangen Zahl, in dieser Reihenfolge:

| Zeile | Zählt | Sichtbar für | Ein Klick öffnet |
|---|---|---|---|
| **Pausierte Jobs** | Die pausierten Jobs, die Sie unter **Pausiert** sehen: alle für einen Administrator oder eine Rolle mit `showAllJobLogs` oder `manageAllJobs`, sonst Ihre eigenen. Ein Multistep-Job zählt einmal, nicht seine Schritte | Benutzer, die die Seite Jobs sehen | **Jobs > Pausiert** |
| **Jobs warten auf Freigabe** | Die Jobs, die auf eine Genehmigung warten, die eine Ihrer Rollen erteilen darf, alle für einen Administrator | Benutzer, die die Seite Jobs sehen | **Jobs > Wartet auf Genehmigung** |
| **Runner warten auf Freigabe** | Die [Runner, die beitreten wollen](../runners/list.html#approving-a-runner) | Rollen mit `showSettings` oder `showConnectionsSettings` | **Verbindungen > Runner** |
| **Builder warten auf Freigabe** | Die [Builder, die beitreten wollen](../rte/builder.html#joining-the-controller) | Dieselben | **Verbindungen > Builder** |
| **Repositories mit fehlgeschlagenem Pull** | Die [Repositories](../repositories/adding.html#the-repositories-page), deren letzter Pull fehlschlug | Dieselben | **Verbindungen > Repositories** |
| **Repositories mit fehlgeschlagenem Push** | Die Repositories, deren letzter Push fehlschlug | Dieselben | **Verbindungen > Repositories** |

Die Bezeichnung einer Zeile folgt ihrer Zahl: **Pausierter Job** bei einem, **Pausierte Jobs** bei mehreren, und so für jede Zeile.

Eine Zeile verschwindet von selbst aus dem Menü, sobald ihr Anlass erledigt ist: der Job fortgesetzt oder abgebrochen, der Job, Runner oder Builder genehmigt oder abgelehnt, der nächste Pull oder Push erfolgreich. Die Zahlen folgen live, ohne Neuladen.

Wartet nichts, zeigt die Glocke keine Zahl, und ihr Menü zeigt eine einzige graue Zeile mit einem Haken, **Nichts ausstehend**.

Bis 7.11 zählte die Glocke nur die Jobs und Runner, die auf Freigabe warteten, und öffnete deren Liste, wenn nur eine Art wartete.

---

## Desktop-Benachrichtigungen

Desktop-Benachrichtigungen werden unter **Profil > Einstellungen** eingeschaltet.

Ab 7.3.0 schaltet der Tab **Benachrichtigungen** Desktop-Benachrichtigungen in diesem Browser ein, für Benutzer, deren Rolle `showJobs` setzt.

Der Browser fragt beim ersten Mal nach seiner Erlaubnis. Blockiert er Benachrichtigungen für die Website, bleibt der Schalter aus und sagt, wie man sie erlaubt, und eine Website über reines `http` kann sie gar nicht anzeigen. Einmal eingeschaltet, kommt eine Benachrichtigung:

| Wann | Sie sagt | Ein Klick darauf |
|---|---|---|
| Ein Job, den Sie gestartet haben, endet | Das Formular und sein Ergebnis, etwa *Patch Linux servers: Erfolgreich*, mit Jobnummer und Dauer | Holt den Tab mit diesem Job in den Vordergrund |
| Ein Job wartet auf Ihre Genehmigung | Das Formular, die Jobnummer und wer ihn gestartet hat, mit den Schaltflächen **Freigeben** und **Ablehnen** | Öffnet die Jobs, die auf Genehmigung warten |

Die Schaltflächen **Freigeben** und **Ablehnen** erscheinen in Chrome und Edge; Firefox und Safari zeigen die Benachrichtigung ohne sie, ebenso eine Website mit selbstsigniertem Zertifikat, da die Schaltflächen einen Service Worker brauchen. Benachrichtigungen kommen nur, solange ein AnsibleForms-Tab geöffnet ist, auch im Hintergrund: Sobald jeder Tab geschlossen ist, wird nichts mehr gesendet. Jede erscheint einmal, egal wie viele Tabs geöffnet sind, und die Schritte eines Multistep-Jobs sowie der Job, den Sie gerade ansehen, bleiben still.
