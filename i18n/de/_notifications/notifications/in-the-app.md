---
layout: default
title: In der App
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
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
- **Builder warten auf Freigabe**: [Builder](../rte/builder.html#joining-the-controller), die um Aufnahme gebeten haben. Öffnet **Verbindungen > Builder**.
- **Repositories mit fehlgeschlagenem Pull**: [Repositories](../repositories/adding.html#the-repositories-page), deren letzter Pull fehlschlug. Öffnet **Verbindungen > Repositories**.
- **Repositories mit fehlgeschlagenem Push**: Repositories, deren letzter Push fehlschlug. Öffnet **Verbindungen > Repositories**.

Ein Admin zählt die Jobs aller Benutzer, ebenso eine Rolle mit `showAllJobLogs` oder `manageAllJobs`; alle anderen zählen ihre eigenen. Ein Multistep-Job zählt einmal, nicht jeder seiner Schritte. Die Job-Zeilen sehen Benutzer, die die Jobs-Seite sehen; die Runner-, Builder- und Repository-Zeilen Rollen mit `showSettings` oder `showConnectionsSettings`. Eine Beschriftung folgt ihrer Zahl, **Pausierter Job** für einen und **Pausierte Jobs** für mehrere.

Eine Zeile verlässt das Menü von selbst, sobald ihre Ursache erledigt ist: der Job fortgesetzt oder abgebrochen, der Runner freigegeben, der nächste Pull erfolgreich. Die Zahlen folgen live, ohne Neuladen. Wartet nichts, zeigt die Glocke keine Zahl, und ihr Menü sagt **Nichts ausstehend**.

Bis 7.10 zählte die Glocke nur die Jobs und Runner, die auf Freigabe warteten.

---

## Desktop-Benachrichtigungen

Desktop-Benachrichtigungen erscheinen auf Ihrem Computer, außerhalb des Browsers, sodass Sie von Ihren Jobs erfahren, während Sie anderswo arbeiten. Ab 7.12.0 haben sie eine eigene Ansicht, **Profil > Benachrichtigungen**; davor waren sie ein Tab **Benachrichtigungen** unter **Profil > Einstellungen** (ab 7.3.0).

Schalten Sie **Desktop-Benachrichtigungen** für diesen Browser ein und wählen Sie dann, was eine auslöst. Die Auswahl erscheint unter dem Schalter, sobald er an ist, und wartet auf **Speichern**.

### Was eine auslöst

- **Jobs enden**: Wenn ein Job endet, egal wie. Geplante Jobs haben eine eigene Auswahl.
- **Jobs schlagen fehl**: Wenn ein Job fehlschlägt, abgebrochen, abgelehnt wird oder mit Warnung endet.
- **Jobs, die auf Genehmigung warten**: Wenn ein Job für eine Genehmigung anhält.
- **Geplante Jobs starten**: Wenn ein Zeitplan oder Später ausführen einen Job startet.
- **Geplante Jobs enden**: Wenn ein Job endet, den ein Zeitplan oder Später ausführen gestartet hat.

Jede Auswahl ist **Aus**, Ihre oder die aller:

- **Meine Jobs**: die Jobs, die Sie gestartet haben. Das ist der Standard für **Jobs enden**.
- **Von mir zu genehmigen**: die Jobs, die Sie genehmigen dürfen, der Standard für Genehmigungen.
- **Meine Zeitpläne**: die Jobs, die Sie mit Später ausführen geplant haben.
- **Jobs aller**, **Alle Zeitpläne** und **Von allen**: die aller Benutzer, wiederkehrende Zeitpläne eingeschlossen.

Ein Job, der zu mehreren Auswahlen passt, meldet sich einmal. Ein Klick auf eine Benachrichtigung öffnet diesen Job; ein Klick auf eine Genehmigung öffnet die Jobs, die auf Genehmigung warten.

### Bevor Sie beginnen

- Ihre Rolle muss Ihnen erlauben, Jobs zu sehen (`showJobs`).
- Die Auswahlen **Jobs aller** usw. brauchen eine Rolle, die alle Jobs sieht (`showAllJobLogs` oder `manageAllJobs`).
- Der Browser fragt beim ersten Mal um Erlaubnis; erlauben Sie es.
- Die Auswahl wird in diesem Browser gespeichert; eine Auswahl von vor 7.12.0 wird übernommen.
- Blockiert der Browser die Seite, bleibt der Schalter aus und sagt, wie man es erlaubt.
- Die Seite muss auf `https` laufen: einfaches `http` kann keine Benachrichtigungen zeigen.

### Freigeben und Ablehnen in der Benachrichtigung

- Chrome und Edge zeigen in einer Genehmigungsbenachrichtigung die Schaltflächen **Freigeben** und **Ablehnen**.
- Firefox und Safari zeigen die Benachrichtigung ohne sie.
- Eine Seite mit selbstsigniertem Zertifikat zeigt ebenfalls keine Schaltflächen.

### Wann sie kommen

- Nur solange ein AnsibleForms-Tab offen ist, auch im Hintergrund.
- Einmal, egal wie viele Tabs offen sind.
- Nicht für die Schritte eines Multistep-Jobs, nur für den Job selbst.
- Nicht für den Job, den Sie gerade ansehen.
- Eine Genehmigungsbenachrichtigung schließt sich selbst, sobald der Job nicht mehr auf Ihre Stimme wartet (ab 7.12.0).
