---
layout: default
title: "Jobs"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Jobs
{: .no_toc }

Die Jobs, die Ihre Formulare starten, verfolgen, abbrechen, neu starten, genehmigen und löschen
{: .fs-6 .fw-300 }

---

Für alle, die Formulare starten: was ein Job ist, wo Sie ihn finden und wer ihn sehen kann.

---

## Was ein Job ist

Ein Job ist ein Lauf eines Formulars: AnsibleForms zeichnet ihn mit Status, Extravars und Ausgabe auf, sobald das Formular abgesendet wird. Jeder Job enthält:

* das **Formular**, das er ausgeführt hat, und den **Benutzer**, der ihn gestartet hat (mit dem Benutzertyp, etwa `local` oder `ldap`);
* seinen [**Job-Typ**](types.html) und [**Status**](statuses.html) sowie seine **Startzeit** und **Endzeit**;
* seine **Ausgabe**, die Extravars und Anmeldedaten, mit denen er lief, und die im Formular eingegebenen Feldwerte.

Ein Multistep-Formular erstellt einen Job für das Formular und einen Job pro Schritt. Die Schritte sind mit dem Hauptjob verknüpft und werden darunter aufgelistet.

Dieselben Jobs lassen sich über die [REST-API](../api/jobs.html) starten, verfolgen und verwalten.

---

## Die Seite Jobs

Der Link **Jobs** im Kopfbereich öffnet die Liste aller Jobs, die neuesten zuerst (`/jobs/all`). Die Seite und ihr Link werden Benutzern angezeigt, deren Rolle die [Rollenoption](../repositories/role-options.html) `showJobs` setzt.

![Die Jobliste](../assets/screenshots/job-log.jpg)

Das linke Menü ordnet die Jobs zeitlich, mit der Anzahl der Jobs in jedem Eintrag; ein Statuseintrag filtert die Liste nach diesem Status:

| Abschnitt | Menüeintrag | Zeigt |
|---|---|---|
| **Vergangenheit** | **Erfolgreich** | Jobs mit Status `success` |
|  | **Erfordert Aufmerksamkeit** | Jobs mit Status `warning`, ab 7.8.0 (siehe [Ein Job, der Aufmerksamkeit erfordert](statuses.html#a-job-that-needs-attention)) |
| | **Fehlgeschlagen** | Jobs mit Status `failed` |
| | **Abgebrochen** | Jobs mit Status `aborted` |
| | **Abgelehnt** | Jobs mit Status `rejected` |
| | **Verwaist** | Jobs mit Status `abandoned` |
| **Gegenwart** | **Läuft** | Jobs mit Status `running` |
| | **Pausiert** | Jobs mit Status `paused`, ab 7.10.0 (siehe [Jobs pausieren](pausing.html)) |
|  | **Wartet auf Genehmigung** | Jobs mit Status `approve` |
| **Zukunft** | **Geplant** | Die Seite [Zeitpläne](schedules.html) (Rollenoption `allowScheduledJobs`) |
| | **Gespeichert** | Die Seite [Gespeicherte Jobs](stored-jobs.html) (Rollenoption `allowStoredJobs`) |
| | **System** | Die Seite [Systemaufgaben](system-tasks.html), ab 7.8.0 (Rollenoption `showSettings`, Administratoren) |

Die Zahl eines Eintrags unter **Gegenwart** wird orange, solange er einen Job enthält. Das Menü hat keinen Eintrag für alle Jobs: Der Link **Jobs** in der Kopfzeile zeigt sie alle.

Über der Tabelle, in der Titelzeile:

* das **Suchfeld** behält die Jobs, deren angezeigte Spalten den Text enthalten (ohne Beachtung der Groß- und Kleinschreibung), oder bei denen einer der Schritte ihn als ID oder Ziel hat;
* **Alle auswählen** wählt jeden Job der Liste aus, den Sie löschen dürfen, und die pausierten, die Sie fortsetzen oder abbrechen dürfen, auf allen Seiten und mit der angewendeten Suche und den Filtern, und **Auswahl aufheben** hebt das wieder auf;
* **Löschen** (mit der Anzahl der markierten Jobs) löscht die in der ersten Spalte markierten Jobs gemeinsam;
* **Fortsetzen** und **Abbrechen**, ab 7.10.0, wirken auf die pausierten unter den ausgewählten Jobs;
* **Spalten** blendet die Spalten **ID**, **Formular**, **Job-Typ**, **Startzeit**, **Endzeit**, **Dauer**, **Status** und **Gestartet von** ein oder aus; die Dauer eines laufenden Jobs zählt hoch;
* **Aktualisieren** lädt die Liste neu.

Ab 7.14.0 enthält die Liste jeden aufbewahrten Job, seitenweise vom Server gelesen: Ihre Suche, ihre Filter und ihre Reihenfolge gelten für alle, nicht nur für die angezeigte Seite. Das Menü zählt jeden Job, den Sie sehen dürfen, egal was gesucht oder gefiltert wird. Bis 7.13 bezogen sich die Liste, ihre Suche und die Zahlen im Menü nur auf die neuesten Jobs, `1000`, sofern `JOBS_LIST_SIZE` nichts anderes sagte.

Ein Klick auf die Überschrift einer Spalte sortiert nach ihr. Ab 7.14.0 öffnet er stattdessen ein Menü unter der Überschrift, das die Liste in beide Richtungen sortiert und nach dieser Spalte filtert:

* **Text**: ein Suchfeld und ein Kontrollkästchen für jeden Wert, den die Suche und die anderen Filter übrig lassen, mit **Alle auswählen**;
* **Zahlen**: von und bis, eine Dauer in Minuten;
* **Datumsangaben**: von und bis, jeweils in einem Kalender gewählt.

Ein blauer Trichter in der Überschrift kennzeichnet eine gefilterte Spalte, und **Filter löschen** in ihrem Menü hebt den Filter auf. Die Filter mehrerer Spalten gelten zusammen. Die Listen der Einstellungen und der Datensatzseiten haben dieselben Menüs, ebenso das [Audit-Protokoll](../observability/audit-log.html).

Ein Multistep-Job hat direkt vor seinem Formular einen Pfeil, der seine Schritte aufklappt; ein Klick auf den Rest einer Zeile öffnet den Job, oder seine Prüfung, wenn er auf Ihre Genehmigung wartet.

---

## Die Glocke

Die Glocke im Kopfbereich und was sie zählt, steht unter [In der App](../notifications/in-the-app.html#the-bell).

---

## Wer welche Jobs sieht

Welche Jobs ein Benutzer sieht, hängt von seinen Rollen ab:

| Benutzer | Sieht |
|---|---|
| Admin (Rolle `admin`) | Jeden Job |
| Rollenoption `showAllJobLogs` | Jeden Job |
| Rollenoption `manageAllJobs` (ab 7.3.0) | Jeden Job, und darf ihn abbrechen, löschen und neu starten; ab 7.14.0 keinen eines Formulars mit `abortable: false` abbrechen |
| Jeder andere Benutzer | Ihre eigenen Jobs und die Jobs, die auf eine Genehmigung warten, die sie erteilen dürfen: über ihre Rolle und ab 7.12.0 über eine Gruppe, als Benutzer oder als [Vertreter](../profile/approvals/delegating.html) |

Bis 7.2 konnte jeder Benutzer jeden Job öffnen, der auf eine Genehmigung wartete, einschließlich Extravars und Ausgabe; ab 7.3.0 können das nur sein Besitzer und seine Genehmiger. Einen Job zu sehen, erlaubt nicht jede Aktion darauf: Den Job eines anderen Benutzers abzubrechen, zu löschen und neu zu starten, erfordert einen Admin oder `manageAllJobs`, und `showAllJobLogs` zeigt die Jobs nur an. Ab 7.14.0 bricht nur ein Admin die Jobs eines Formulars mit `abortable: false` ab. Löschen braucht außerdem `allowJobDeletion` und Neustarten `allowJobRelaunch`.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Jobstatus](statuses.html) | Jeder Status, den ein Job haben kann, und was Sie mit einem Job darin tun können |
| [Job-Typen](types.html) | Die Arten von Jobs und was jede ausführt |
| [Einen Job verfolgen](following.html) | Live-Ausgabe, Extravars, Filter und Downloads |
| [Job-Aktionen](actions.html) | Einen Job starten, abbrechen, neu starten, genehmigen oder ablehnen und löschen |
| [Jobs pausieren](pausing.html) | Einen laufenden Job zwischen zwei Schritten anhalten und später fortsetzen |

Verwandte Seiten:

| Seite | Inhalt |
|---|---|
| [Zeitpläne](schedules.html) | Ein Formular später, nach einem Cron oder einer rrule ausführen, und alle Zeitpläne verwalten |
| [Gespeicherte Jobs](stored-jobs.html) | Die Daten eines Formulars aufbewahren, um sie später wieder zu laden |
| [Bereinigung](cleanup.html) | Durch einen Neustart abgeschnittene Jobs, und wie lange beendete Jobs aufbewahrt werden |
| [Systemaufgaben](system-tasks.html) | Die Wartungsaufgaben, die AnsibleForms selbst ausführt, und wann sie laufen |
