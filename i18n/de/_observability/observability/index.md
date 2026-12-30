---
layout: default
title: "Die Seiten unter Observability"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Die Seiten unter Observability
{: .no_toc }

Wie es der Instanz gerade geht und was auf ihr passiert ist
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Seiten

Ab 7.13.0 öffnet **Observability** in der Kopfzeile die Seiten, die zeigen, wie es der Instanz geht und was auf ihr passiert ist. Eingestellt wird dort nichts: Das bleibt unter **Einstellungen**. Ab 7.14.0 sind sie in fünf Gruppen geordnet:

| Gruppe | Seite | Was sie zeigt |
|---|---|---|
| **Übersicht** | [**Zusammenfassung**](summary.html) | Was Aufmerksamkeit braucht, die Jobs eines Zeitraums und das System auf einen Blick |
| | [**Jobs**](jobs.html) | Die Jobs, die jetzt geplant sind, laufen und warten, und die in einem Zeitraum beendeten |
| | [**Topologie**](topology.html) | Die Controller-Knoten, die Runner und die Builder, und wie jeder verbunden ist |
| | [**Status**](status.html) | Der Zustand der Instanz und der Systeme, von denen sie abhängt |
| **Einblicke** | [**Formularläufe**](insights.html#form-runs) | Wie oft jedes Formular läuft, wie viele Läufe gelingen und wie lange sie dauern |
| | [**Host-Änderungen**](insights.html#host-changes) | Was die Jobs auf jedem Host geändert haben |
| | [**Host-Fehler**](insights.html#host-failures) | Was auf jedem Host fehlschlug und warum |
| | [**Genehmigungen**](insights.html#approvals) | Wie jede Genehmigung endete, wer darüber entschied und wie lange ihr Job wartete |
| **Ressourcen** | [**Rechenleistung**](resources.html#compute) | Die CPU, die der Server nutzt |
| | [**Arbeitsspeicher**](resources.html#memory) | Der Arbeitsspeicher, den der Server nutzt |
| | [**Netzwerk**](resources.html#network) | Die HTTP-Anfragen, die der Server erhält und stellt |
| | [**Speicher**](resources.html#storage) | Der Speicherplatz und die Größe jedes persistenten Ordners |
| **Verbindungen** | [**Repositories**](connections.html#repositories) | Die Pulls und Pushes und warum einige fehlschlugen |
| | [**Runner**](connections.html#runners) | Ob die Runner mit den Jobs nachkommen |
| | [**Builder**](connections.html#builders) | Dasselbe für die Builder |
| | [**Benachrichtigungen**](connections.html#notifications) | Die gesendeten Benachrichtigungen, die nicht gesendeten und warum |
| **Protokolle** | [**Audit-Protokoll**](audit-log.html) | Wer was geändert hat und ob es erlaubt war |
| | [**Serverprotokoll**](../production/logs.html#the-server-log-page) | Das eigene Protokoll des Servers, zur Fehlersuche |

In 7.13 gab es **Zusammenfassung**, **Topologie**, **Ressourcen** (eine Seite), **Status** und die beiden Protokolle. Vor 7.13.0 waren **Status**, **Audit-Protokoll** und **Serverprotokoll** unter **Einstellungen**.

---

## Wer sie sieht

Jede Seite braucht eine [Rollenoption](../repositories/role-options.html):

| Rollenoption | Was sie öffnet |
|---|---|
| `showObservability` | Jede Seite außer den beiden Protokollen |
| `showAuditLog` | **Audit-Protokoll** |
| `showLogs` | **Serverprotokoll** |

`showSettings` öffnet alle außer **Serverprotokoll**, das immer `showLogs` braucht. Ein Benutzer, der nicht die Jobs jedes Benutzers sehen darf (`showAllJobLogs`), sieht auf **Zusammenfassung**, **Jobs**, den Seiten unter Einblicke und **Benachrichtigungen** nur seine eigenen Jobs und die, die auf eine Genehmigung warten, die er erteilen darf.

---

## Der Zeitraum

Ab 7.14.0 wählt eine Auswahlliste neben dem Titel die Tage, die eine Seite zeigt. **Topologie** und **Status** haben keine, da sie den jetzigen Stand zeigen:

| Auswahl | Was sie umfasst |
|---|---|
| **Heute** | Seit Mitternacht; damit öffnet sich eine Seite |
| **Diese Woche**, **Letzte Woche** | Eine Woche beginnt am Montag |
| **Diesen Monat**, **Letzten Monat** | Ein Kalendermonat |
| **Letzte 90 Tage** | Jeder aufbewahrte Tag, daher richtet sich die Zahl danach, wie lange die Daten der Seite aufbewahrt werden, höchstens 365 Tage |

Die Tage sind die der Zeitzone in Ihren [Einstellungen](../profile/preferences.html). Nur **Serverprotokoll** zählt sie in der Zeitzone des Protokolls, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Karten, Diagramm und Tabelle

Die Seiten mit einem Zeitraum werden gleich gelesen, außer **Zusammenfassung** und **Jobs**, die einen eigenen Aufbau haben:

* **Die Karten** enthalten die Zahlen des Zeitraums, verglichen mit dem Zeitraum davor. Ein noch nicht beendeter Zeitraum wird mit demselben Teil des vorigen verglichen, also diese Woche bis jetzt mit letzter Woche bis zum selben Zeitpunkt. Ein Strich bedeutet, dass der Zeitraum davor nicht vollständig aufbewahrt ist.
* **Das Diagramm** hat einen Balken für jeden Tag oder für jede Stunde, wenn der Zeitraum ein einzelner Tag ist. Ein Klick auf einen Balken grenzt die Karten und die Tabelle darauf ein. Auf **Rechenleistung**, **Arbeitsspeicher**, **Netzwerk**, **Runner** und **Builder** zeigt ein Klick auf einen Tag auch seine Stunden, und **Alle Tage** führt zurück.
* **Eine Zeile** der Seiten unter Einblicke, von **Repositories** und von **Benachrichtigungen** lässt sich ebenfalls anklicken: Die Karten und das Diagramm zeigen dann nur diese Zeile.
* Ein zweiter Klick auf denselben Balken oder dieselbe Zeile, ein Klick daneben oder Escape zeigt wieder den ganzen Zeitraum.
* **Die Suche** sucht in jeder Spalte, und ein Klick auf die Kopfzeile einer Spalte öffnet ihr [Menü](../jobs/#the-jobs-page), zum Sortieren und Filtern.
* **Spalten** blendet Spalten aus und ein, und **CSV exportieren** speichert die Zeilen, die die Suche und die Filter übrig lassen.

Die Seiten unter Einblicke und **Benachrichtigungen** lesen höchstens die letzten 1000 Zeilen des Zeitraums und sagen es, wenn es mehr gibt: Wählen Sie für die übrigen einen kürzeren Zeitraum. **Formularläufe** hat keine solche Grenze.

---

## Wie lange die Daten aufbewahrt werden

Was die Seiten zeigen, kommt aus verschiedenen Quellen, jede mit ihrer eigenen Altersgrenze:

| Seiten | Aufbewahrt für |
|---|---|
| **Zusammenfassung**, **Jobs**, **Formularläufe**, **Host-Änderungen**, **Host-Fehler** | So lange wie die Jobs: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), standardmäßig 90 Tage |
| **Genehmigungen**, die Seiten unter Ressourcen, die Seiten unter Verbindungen | 90 Tage, erfasst ab 7.14.0 |
| **Audit-Protokoll** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), standardmäßig 365 Tage |
| **Serverprotokoll** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), standardmäßig 90 Tage |

---

## Ausschalten

Ab 7.14.0 blendet der Schalter **Observability** unter **Einstellungen > Erscheinungsbild > Links** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), standardmäßig eingeschaltet) die Seiten für alle aus, auch für Admins. Er gilt ohne Neustart.

Die beiden Protokolle bleiben für alle, die sie lesen dürfen, und der Link in der Kopfzeile heißt dann **Protokolle**. Solange er ausgeschaltet ist, kommt zum Verlauf der Genehmigungen, der Ressourcen und der Verbindungen nichts hinzu. Was vorher erfasst wurde, verschwindet trotzdem nach 90 Tagen.

---

## Für andere Werkzeuge

Ein Überwachungssystem, ein Tracing-Werkzeug oder ein SIEM bekommt seine Daten ohne diese Seiten:

| Seite | Was sie zeigt |
|---|---|
| [Überwachung](../production/monitoring.html) | Health-Probes und Prometheus-Metriken |
| [Tracing](../production/tracing.html) | Ein OpenTelemetry-Trace jedes Jobs |
| [Syslog](../production/logs.html#syslog) | Das Serverprotokoll und die Audit-Einträge, gesendet, sobald sie geschrieben werden |
