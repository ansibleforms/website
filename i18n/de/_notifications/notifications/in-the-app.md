---
layout: default
title: "In der App"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# In der App
{: .no_toc }

Die Glocke in der Kopfzeile und die Benachrichtigungen Ihres Desktops
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Glocke

Die Glocke in der Kopfzeile sammelt, was auf Sie wartet, sodass Sie auf einen Blick sehen, ob etwas Sie braucht. Ab 7.11.0 zeigt sie eine rote Zahl für alles Wartende, und ein Klick öffnet ein Menü, das nur die Arten von Dingen listet, die warten, jede mit ihrer eigenen orangen Zahl. Ein Klick auf eine Zeile öffnet die Seite, auf der Sie es erledigen.

Die Zeilen, in der Reihenfolge des Menüs:

- **Pausierte Jobs**: pausierte Jobs, die auf ihre Fortsetzung warten. Öffnet **Jobs > Pausiert**.
- **Jobs warten auf Freigabe**: Jobs, die auf eine Genehmigung warten, die Sie geben dürfen. Öffnet **Jobs > Wartet auf Genehmigung**.
- **Runner warten auf Freigabe**: [Runner](../runners/list.html#approving-a-runner), die um Aufnahme gebeten haben. Öffnet **Verbindungen > Runner**.
- **Builder warten auf Freigabe**: [Builder](../rte/builder/installing.html#joining-the-controller), die um Aufnahme gebeten haben. Öffnet **Verbindungen > Builder**.
- **Repositories mit fehlgeschlagenem Pull**: [Repositories](../repositories/adding.html#the-repositories-page), deren letzter Pull fehlschlug. Öffnet **Verbindungen > Repositories**.
- **Repositories mit fehlgeschlagenem Push**: Repositories, deren letzter Push fehlschlug. Öffnet **Verbindungen > Repositories**.

Bei den pausierten Jobs zählen für einen Admin die aller Benutzer, ebenso für eine Rolle mit `showAllJobLogs` oder `manageAllJobs`; für alle anderen nur die eigenen. Bei den Genehmigungen zählt für einen Admin jeder wartende Job, für alle anderen die, die sie genehmigen dürfen, auch für einen Benutzer, den sie vertreten; ein Job, über den Sie bereits abgestimmt haben, zählt nicht mehr. Ein Multistep-Job zählt einmal, nicht jeder seiner Schritte. Die Job-Zeilen sehen Benutzer, die die Jobs-Seite sehen; die Runner-, Builder- und Repository-Zeilen Rollen mit `showSettings` oder `showConnectionsSettings`. Eine Beschriftung folgt ihrer Zahl, **Pausierter Job** für einen und **Pausierte Jobs** für mehrere.

Eine Zeile verlässt das Menü von selbst, sobald ihre Ursache erledigt ist: der Job fortgesetzt oder abgebrochen, der Runner freigegeben, der nächste Pull erfolgreich. Die Zahlen folgen live, ohne Neuladen. Wartet nichts, zeigt die Glocke keine Zahl, und ihr Menü sagt **Nichts ausstehend**.

Bis 7.10 zählte die Glocke nur die Jobs und Runner, die auf Freigabe warteten.

---

## Desktop-Benachrichtigungen

Desktop-Benachrichtigungen erscheinen auf Ihrem Computer, außerhalb des Browsers, damit Sie von Ihren Jobs erfahren, während Sie anderswo arbeiten: wenn einer endet oder fehlschlägt, wenn ein Zeitplan einen startet oder wenn einer auf Ihre Genehmigung wartet.

Jeder Benutzer schaltet sie für seinen eigenen Browser unter **Profil > Benachrichtigungen** ein: siehe [Benachrichtigungen](../profile/notifications.html) im Abschnitt Ihr Profil.
