---
layout: default
title: "Backups"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Backups
{: .no_toc }

Nächtliche Backups, was sie enthalten, Wiederherstellungen und was sonst noch zu sichern ist
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was Sie sichern sollten

Das nächtliche Backup umfasst die Datenbank und die lokalen Dateien des Designers. Den Rest kopieren Sie selbst:

| Was | Im nächtlichen Backup | Was zu tun ist |
|---|---|---|
| Die Datenbank | Ja | Nichts |
| Die lokalen Formulare, Rollen, Kategorien, Konstanten, Workflows, Variablendateien und Inventare | Ja | Nichts |
| Die Umgebungsdatei der Einstellungsseiten, `.env` | Ja, ohne ihre Hauptschlüssel | Die Schlüssel aufbewahren, wie unten |
| `ENCRYPTION_SECRET` und `ACCESS_TOKEN_SECRET` | Nie, mit Absicht | Bewahren Sie sie in Ihrem Secret-Manager auf: Ohne den Verschlüsselungsschlüssel lassen sich die Anmeldedaten eines Backups nicht lesen |
| Die Backups selbst | Nein: Sie liegen auf demselben Volume wie die Instanz | Kopieren Sie [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) auf einen anderen Host, oder [laden Sie sie herunter](#download-and-import) |
| Die lokalen Playbooks, die Uploads, die Zertifikate und die Protokolle | Nein | Sichern Sie den [persistenten Ordner](../how-it-works.html#in-the-persistent-folder), oder bewahren Sie die Playbooks in einem Repository auf |
| Der SSH-Schlüssel und die bekannten Hosts | Nein | Sichern Sie den Ordner `.ssh` von [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Die Klone der Git-Repositories | Nein: Sie lassen sich erneut klonen | **Pushen** Sie, was darauf wartet, da eine nicht gepushte Änderung nur im Klon liegt |

Beim Docker-Compose-Projekt enthält eine Kopie des ganzen Ordners `data/` alle Dateien, auch den SSH-Schlüssel, die eigenen Funktionen und die Ansible-Rollen und -Collections.

---

## Nächtliche Backups

AnsibleForms sichert sich jede Nacht um Mitternacht selbst, in der Zeitzone von [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (standardmäßig UTC). Seit 7.8.0 ist das die Systemaufgabe **Datenbank sichern**, deren Zeit ein Administrator unter **Jobs > System** ändert ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); siehe [Systemaufgaben](../jobs/system-tasks.html). Diese Einstellungen steuern das:

| Variable | Standard | Bedeutung |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Wohin Backups geschrieben werden, jeweils ein Ordner mit Zeitstempel |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Wie viele automatische Backups aufbewahrt werden, die nächtlichen und die vor einem Upgrade, `0` behält alle; der Standard war bis 7.5 `7` |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | Der Befehl, der die Datenbank dumpt |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | Der Befehl, der bei der Wiederherstellung einen Dump einspielt |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Wie lange Dump und Wiederherstellung laufen dürfen |

Benutzer mit der Rollenoption `allowBackupOps` können mit **Backup erstellen** auf der Seite **Backups** auch jederzeit ein Backup erstellen. Nur diese automatischen Backups werden von der Aufbewahrung entfernt, und nur Backups mit einem brauchbaren Dump zählen dazu, sodass eine Reihe fehlgeschlagener Nächte nie das letzte gute Backup verdrängt.

Bevor ein Upgrade die Datenbank ändert, erstellt der Worker zuerst ein reguläres Backup, einmal pro Release, namens *Before the upgrade to &lt;version&gt;*. Es erscheint auf der Seite **Backups**. Ab 7.15.0 zählt und entfernt die Aufbewahrung es zusammen mit den nächtlichen; vorher wurde es nie entfernt. Schlägt es fehl (kein Dump-Werkzeug, `BACKUP_PATH` nicht beschreibbar), hält das Upgrade an und nennt den Grund, sodass die App nie auf einer halb aktualisierten Datenbank startet. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` führt das Upgrade ohne Backup durch.

Die Befehle können Wrapper wie `docker exec <container> mysqldump` sein, sofern ihr erstes Wort lokal existiert. Ab 7.3.0 laufen sie ohne Shell: Anführungszeichen und `$NAME` aus der Umgebung des Befehls funktionieren, aber `;`, `|`, `&&`, `>` und `<` werden abgewiesen.

---

## Datenbankrechte

Der Dump läuft als [`DB_USER`](../customization/server.html#env_DB_USER) und braucht keine weiteren Rechte als die Anwendung selbst:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

Der Dump wird mit `--no-tablespaces` erstellt, daher ist das serverweite Recht `PROCESS` nicht nötig, und er überspringt die Tabellen, die die laufenden Prozesse beschreiben (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). Die Wiederherstellung spielt ihn als derselbe Benutzer ein. Die Seite **Status** zeigt bei ihrer Prüfung **Datenbankbenutzer** eine Warnung, wenn der Benutzer Rechte auf jede Datenbank hat, wie `root`.

---

## Was ein Backup enthält

Jedes Backup ist ein Ordner unter `BACKUP_PATH`, benannt nach seinem UTC-Zeitstempel (`YYYYMMDDHHmmss`), und enthält:

| Datei | Inhalt |
|------|---------|
| `ansibleforms.sql` | Den Dump der Datenbank `AnsibleForms`: Benutzer, Gruppen, Anmeldedaten, Jobs, Einstellungen, den Audit-Trail |
| `config.yaml` | Die Datei unter [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), veraltet seit 7.11.0, solange sie da ist |
| `forms/` | Den Ordner unter [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Die Ordner unter [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) und [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), ab 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Die Ordner unter [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) und [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), ab 7.11.0 |
| `staging/` | Den Ordner unter [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), ab 7.11.0 |
| `managed.env` | Die Umgebungsdatei, die die Einstellungsseiten schreiben, ohne `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` und `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | Die Beschreibung des Backups |

Jeder Ordner kommt mit seinen symbolischen Links, aufgelistet in `<folder>-links.json`; ein nicht gesetzter oder nicht vorhandener Ordner wird ausgelassen. Die Backup-Seite zeigt ein Feld pro enthaltenem Ordner.

Die Playbooks unter [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) sind **nicht** in einem Backup: Sie gehören dem Runner und können groß sein. Halten Sie sie in einem Repository, oder sichern Sie diesen Ordner oder das persistente Volume selbst.

Ein Backup, dessen Dump fehlschlägt, wird wieder entfernt und als Fehler protokolliert. Die Seite **Status** warnt, wenn es kein Backup gibt oder das neueste älter als zwei Tage ist, zeigt ein Problem an, wenn das neueste keinen brauchbaren Dump hat, und prüft, ob das Dump-Werkzeug existiert.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) bestimmt dagegen, wie lange die Wiederherstellungspunkte des Designers aufbewahrt werden (standardmäßig 60 Tage).

---

## Herunterladen und importieren

Ein Backup verlässt den Host und kommt zurück oder geht auf einen anderen Host als eine einzige `.tar.gz`-Datei, über die Seite **Backups**:

| Aktion | Was sie tut |
|---|---|
| **Herunterladen** | Im Zeilenmenü eines Backups und auf seiner Seite, ab 7.4.0. Speichert den Backup-Ordner als `ansibleforms-backup-<folder>.tar.gz`. |
| **Backup importieren** | Über der Liste, ab 7.11.0. Nimmt eine heruntergeladene Datei und eine optionale Beschreibung entgegen, die die des Archivs ersetzt, und fügt sie der Liste als neues Backup hinzu. Wiederhergestellt wird dabei noch nichts. |

Ein Import nimmt höchstens 10 GiB an, entpackt 20 GiB. Ein Archiv, das kein von AnsibleForms erstelltes Backup ist oder keinen Datenbank-Dump hat, wird abgelehnt. Beide Aktionen werden in den [Audit-Trail](../observability/audit-log.html) geschrieben. Eine heruntergeladene Datei enthält die gesamte Datenbank und die Umgebungsdatei mit ihren übrigen Anmeldedaten, etwa `DB_PASSWORD`; bewahren Sie sie daher so sicher auf wie die Instanz selbst.

---

## Ein Backup wiederherstellen

Stellen Sie über die [Seite **Backups**](../gui/administration.html#restore) wieder her, mit angehaktem **Vor dem Wiederherstellen ein neues Backup erstellen**. Eine Wiederherstellung:

* spielt `ansibleforms.sql` ein, was die gesamte Datenbank ersetzt; ab 7.3.0 wird ein Backup eines älteren Release danach erneut aktualisiert, wie beim Start eines neuen Release, und ein fehlschlagender Patch wird gemeldet. Ab 7.14.0 werden die Tabellen, die das Backup nicht enthält, weil ein neueres Release sie hinzugefügt hat, vor dieser Aktualisierung gelöscht, sonst könnten das Token einer AWX-Verbindung und die Anmeldung des Mailservers verloren gehen
* kopiert `config.yaml` zurück, wenn das Backup eine hat, und ersetzt jeden enthaltenen Ordner durch die Kopie des Backups: Dateien, die nicht im Backup sind, werden entfernt statt behalten, die Links und der Modus des Ordners bleiben, und eine fehlgeschlagene Kopie setzt den Ordner zurück. Ein Ordner, den das Backup nicht enthält, wie in einem Backup von vor 7.11.0, das nur die Formulare enthält, bleibt, wie er ist
* stellt `managed.env` **nicht** wieder her, da sie den Host beschreibt, von dem das Backup stammt. Die Schaltfläche **Umgebung wiederherstellen** stellt sie auf Anfrage wieder her, behält die aktuelle Datei als `.env.bak` und erfordert einen Neustart.

Um zu einer älteren Version zurückzukehren, stellen Sie das Backup wieder her, während **diese** Version läuft, oder von Hand, nie mit der neueren, die die Datenbank sofort erneut aktualisiert: siehe [Zurück zu einer älteren Version](../upgrading/index.html#going-back-to-an-older-release).

Ein Backup ohne brauchbaren Dump wird abgewiesen; ab 7.14.0 auch eines, dessen Dump abgeschnitten ist, bevor etwas angetastet wird. Eine Wiederherstellung, die mittendrin fehlschlägt, lässt die Datenbank teilweise wiederhergestellt zurück: Beheben Sie die Ursache und stellen Sie erneut wieder her, bevor AnsibleForms neu startet.

Jobs, die beim Erstellen des Backups liefen, kommen als `abandoned` zurück, da ihnen nichts mehr folgt.

Setzen Sie auf einem neuen Host vor der Wiederherstellung dasselbe `ENCRYPTION_SECRET`, sonst lassen sich die gespeicherten Anmeldedaten nicht entschlüsseln. Mit einem anderen Schlüssel siehe [Wiederherstellen](../security/secrets/backups-and-loss.html#restoring-it).
