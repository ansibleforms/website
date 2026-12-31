---
layout: default
title: "Aktualisieren"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Aktualisieren
{: .no_toc }

AnsibleForms auf eine neuere Version bringen
{: .fs-6 .fw-300 }

---

Für Administratoren einer laufenden Instanz: wechseln Sie auf eine neuere Version, mit der Methode, mit der Sie installiert haben.

---

## In diesem Abschnitt

Das Vorgehen beim Aktualisieren hängt davon ab, wie Sie AnsibleForms installiert haben. Jede Methode ist auf einer eigenen Seite beschrieben:

| Seite | Inhalt |
|---|---|
| [Auf v7 aktualisieren](../upgrade-7.html) | Was Sie noch auf 6.5 ändern sollten, bevor Sie auf 7 wechseln |
| [Mit dem Installer](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, für eine Installation, die der Installer angelegt hat oder übernehmen kann: Backup, Release Notes und Rollback |
| [Docker](docker.html) | Das neue Image ziehen und den Container mit denselben Einstellungen neu erstellen |
| [Docker Compose](docker-compose.html) | Das neue Image ziehen und das Docker-Compose-Projekt neu starten |
| [Aus dem Quellcode](from-source.html) | Den neuen Code holen, neu bauen und die Anwendung neu starten |
| [Kubernetes](kubernetes.html) | Das Chart-Repository aktualisieren und `helm upgrade` mit Ihren Values ausführen |

{: .note }
> **Zuerst ein Backup** Erstellen Sie vor der Aktualisierung ein Backup (**Einstellungen → Backups**). Das Datenbankschema wird beim ersten Start der neuen Version aktualisiert, daher ist das Backup Ihr Rückkehrpunkt, falls etwas schiefgeht. Ab 7.3.0 erstellt der Worker auch selbst eines, bevor er von einer älteren Version aktualisiert, benannt nach der Version, sofern [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) nicht `0` ist.

Welche Version Sie erhalten, hängt vom Image-Tag ab, das Sie betreiben: `latest` folgt der neuesten Hauptversion, während ein Tag wie `7` bei dieser Hauptversion bleibt. Alle Tags sind unter [Image-Tags](../installation/#image-tags) aufgeführt.

---

## Von 7.13 auf 7.14

7.14.0 ordnet die Einstellungen nach ihrem Zweck, und einige sind entfallen oder werden anders gelesen. Prüfen Sie nach der Aktualisierung diese Punkte, egal mit welcher Methode:

* **Verschobene Einstellungen**: Die Einstellungen der Jobs haben eine eigene Seite, **Einstellungen > System > Jobs**, und die für Anmeldung, Token, HTTPS, Header und Ausdrücke stehen unter **Einstellungen > System > Sicherheit**. **SSH**, **Chat-Assistent** und **MCP** sind von **Verbindungen** nach **System** gewandert. Ihre Werte bleiben, wie sie sind
* **Die Protokollstufe der Konsole**: Die Konsole folgt [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Wich `LOG_CONSOLE_LEVEL` (`notice`, wenn nicht gesetzt) davon ab, zeigen `docker logs` und `kubectl logs` mehr oder weniger Zeilen als vorher
* **Der Filter der Job-Ausgabe**: Sein Standard ist das Wort `low`, nicht mehr der Text `[low]`. Ein selbst gesetzter Wert bleibt (siehe [Einen Job verfolgen](../jobs/following.html#follow-a-job))
* **Die Suche im Serverprotokoll**: Sie sucht den eingegebenen Text, nicht mehr einen regulären Ausdruck

Vier Variablen werden nicht mehr gelesen. Entfernen Sie sie aus der Umgebung: Eine noch gesetzte wird beim Start im Protokoll genannt, und eine im `controller_general:` eines Repositorys wird übergangen und in der Pull-Ausgabe genannt:

| Variable | Was jetzt gilt |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` ist auch die Stufe der Konsole |
| `JOBS_LIST_SIZE` | Die Jobliste zeigt jeden Job, auf Seiten verteilt |
| `LOG_VIEW_LINES` | Das Serverprotokoll zeigt jede Zeile, auf Seiten verteilt |
| `RTE_FILES_MAX_MB` | Die an einen Runner gesendeten Ordner haben keine Größengrenze |

Die alten Adressen der verschobenen Seiten werden nicht gefunden und leiten nicht weiter. Ändern Sie die Lesezeichen und Links, die sie verwenden:

| Bis 7.13 | Ab 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security` oder `/settings/jobs` für die Start-Validierung, die zu maskierenden Extravars und die Felder des Benutzers |
| `/settings/general/jobs` | `/settings/jobs` oder `/settings/general/folders` für die Ordner |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` und `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Zurück zu einer älteren Version

Eine ältere Version startet auf einer Datenbank, die eine neuere aktualisiert hat, und kann gesund aussehen, findet aber nicht mehr alles, was die Aktualisierung verschoben hat. Was Sie wiederherstellen, hängt von der Version ab, zu der Sie zurückkehren:

| Zurück zu | Was wiederherzustellen ist | Warum |
|---|---|---|
| 7.11.0 oder neuer | Nichts | Diese Versionen lesen dieselbe Datenbank und dieselben Dateien |
| 7.8.0 bis 7.10.x | Die `config.yaml` des Backups oder das ganze Backup | Die Rollen sind in 7.11.0 aus `config.yaml` in einen eigenen Ordner gewandert, die Kategorien und Konstanten in 7.9.0. Ohne sie gibt es keine Formulare, und kein Job läuft |
| 7.7.x oder älter | Das ganze Backup | 7.8.0 hat auch geändert, wie ein einmaliger Zeitplan seinen Zeitpunkt speichert, und 7.6.0 hat eine Spalte der Einstellungen umbenannt |
| 6.5 | Das ganze Backup | Die AWX-Verbindungen, die Mail-Einstellungen und die Datenquellen-Definitionen sind verschoben oder entfallen, und 6.5 zeigt seine Schema-Seite statt der Formulare |

Verwenden Sie ein Backup, das **vor** der Aktualisierung erstellt wurde: Ihr eigenes oder das, das AnsibleForms ab 7.3.0 selbst erstellt, bevor es die Datenbank aktualisiert, mit der Beschreibung *Before the upgrade to* und der neuen Version. Ab 7.15.0 entfernt die Aufbewahrung dieses Backup mit der Zeit; laden Sie es herunter, wenn Sie es später noch brauchen könnten. Eines, das mit der neuen Version erstellt wurde, enthält eine leere `config.yaml`. Alles, was nach dem Backup gespeichert wurde, Jobs eingeschlossen, geht bei einer vollständigen Wiederherstellung verloren.

Drei Dinge gelten für jede Methode:

* **Leeren Sie zuerst die Datenbank** und laden Sie dann das Backup: Die Tabellen, die nur die neuere Version hat, blieben sonst bestehen und würden die nächste Aktualisierung durcheinanderbringen
* **Entfernen Sie den Ordner `roles`**, sobald `config.yaml` zurück ist, wenn Sie unter 7.11.0 gehen, und unter 7.9.0 auch `categories` und `constants`, nie bei 7.9 oder 7.10, die sie verwenden: Die ältere Version ignoriert, was Sie entfernen, aber die nächste Aktualisierung würde sie statt Ihrer `config.yaml` verwenden
* **Behalten Sie MySQL auf 9.7**, wenn die Aktualisierung es dorthin gebracht hat: MySQL 8.4 verweigert den Start auf den Dateien von 9.7, während die älteren Versionen von AnsibleForms auf 9.7 laufen

Die Schritte jeder Methode stehen unter **Zurücksetzen** auf ihrer Seite: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Aus dem Quellcode](from-source.html#roll-back) und [Kubernetes](kubernetes.html#roll-back). Der [Installer](../installation/installer.html#load-a-backup-by-hand) bietet ein eigenes Zurücksetzen an, wenn die neue Version nicht antwortet, das die Datenbank wiederherstellt und, ab Installer 7.14.0, die `config.yaml` einer Version vor 7.11.0. Eine externe Datenbank auf Kubernetes müssen Sie selbst wiederherstellen.
