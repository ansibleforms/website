---
layout: default
title: "Benachrichtigungen"
parent: "Ihr Profil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Benachrichtigungen
{: .no_toc }

Desktop-Benachrichtigungen zu Ihren Jobs und welche Jobs eine auslösen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für alle, die Jobs verfolgen: auf dem Desktop von ihnen erfahren, während Sie in einem anderen Fenster arbeiten.

Ab 7.12.0 ist dies eine eigene Ansicht, **Profil > Benachrichtigungen**. Davor war es ein Tab unter **Profil > Einstellungen** (ab 7.3.0). Sie erscheint nur, wenn Sie mit Ihrer Rolle Jobs sehen dürfen (`showJobs`).

---

## Benachrichtigungen einschalten

Schalten Sie **Desktop-Benachrichtigungen** ein, wählen Sie, was eine auslöst, und klicken Sie dann auf **Speichern**. Die Auswahl erscheint unter dem Schalter, sobald er an ist.

- Der Browser fragt beim ersten Mal um Erlaubnis; erlauben Sie es.
- Die Auswahl wird in diesem Browser gespeichert, treffen Sie sie in einem anderen also erneut. Eine Auswahl von vor 7.12.0 wird übernommen.
- Blockiert der Browser die Seite, bleibt der Schalter aus und sagt das: Erlauben Sie Benachrichtigungen in den Einstellungen des Browsers für die Seite und schalten Sie ihn dann wieder ein.
- Die Seite muss auf `https` laufen: einfaches `http` kann keine Benachrichtigungen zeigen.

---

## Was eine auslöst

Jedes Ereignis hat eine eigene Auswahl und ist **Aus**, für Ihre Jobs oder für die aller Benutzer eingestellt:

| Ereignis | Wann | Auswahl | Anfangs |
|---|---|---|---|
| **Jobs enden** | Ein Job, den weder ein Zeitplan noch **Später ausführen** gestartet hat, endet, egal wie | **Meine Jobs**, **Jobs aller** | **Meine Jobs** |
| **Jobs schlagen fehl** | Ein Job, auch ein geplanter, schlägt fehl, wird abgebrochen, abgelehnt oder als verwaist beendet oder endet mit einer Warnung | **Meine Jobs**, **Jobs aller** | **Aus** |
| **Geplante Jobs starten** | Ein Zeitplan oder **Später ausführen** startet einen Job | **Meine Zeitpläne**, **Alle Zeitpläne** | **Aus** |
| **Geplante Jobs enden** | Ein Job endet, den ein Zeitplan oder **Später ausführen** gestartet hat | **Meine Zeitpläne**, **Alle Zeitpläne** | **Aus** |
| **Jobs, die auf Genehmigung warten** | Ein Job hält für eine Genehmigung an | **Von mir zu genehmigen**, **Von allen** | **Von mir zu genehmigen** |

- **Meine Zeitpläne** sind die Jobs, die Sie mit **Später ausführen** geplant haben. Wiederkehrende Zeitpläne gehören niemandem, daher schließt nur **Alle Zeitpläne** sie ein.
- **Von mir zu genehmigen** sind die Jobs, die Sie genehmigen dürfen.
- Die Auswahlen für alle Benutzer, etwa **Von allen**, erscheinen nur, wenn Ihre Rolle jeden Job sieht (`showAllJobLogs` oder `manageAllJobs`).

Ein Job, der zu mehreren Auswahlen passt, meldet sich einmal.

---

## Wann sie kommen

Die App selbst löst sie aus, sie muss also geöffnet sein:

- Nur solange ein AnsibleForms-Tab offen ist, auch im Hintergrund.
- Einmal, egal wie viele Tabs offen sind.
- Nicht für die Schritte eines Multistep-Jobs, nur für den Job selbst.
- Nicht für den Job, den Sie gerade ansehen, und nicht für die Genehmigung eines Jobs, den Sie selbst gestartet haben.

Ein Klick auf eine Benachrichtigung öffnet ihren Job; ein Klick auf eine Genehmigung öffnet die Jobs, die auf Genehmigung warten.

---

## Genehmigen und Ablehnen auf der Benachrichtigung

In Chrome und Edge hat die Benachrichtigung zu einer Genehmigung **Genehmigen** und **Ablehnen**, die sofort abstimmen, ohne Kommentar.

- Firefox und Safari zeigen die Benachrichtigung ohne sie.
- Eine Seite mit selbstsigniertem Zertifikat zeigt ebenfalls keine Schaltflächen.
- Ab 7.12.0 schließt sie sich von selbst, sobald der Job nicht mehr auf Ihre Stimme wartet.

Die anderen Wege zu antworten stehen unter [Eine Genehmigung beantworten](approvals/answering.html#where-you-can-answer).
