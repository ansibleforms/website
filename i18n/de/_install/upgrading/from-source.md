---
layout: default
title: "Aus dem Quellcode"
parent: "Aktualisieren"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# Aus dem Quellcode
{: .no_toc }

Eine aus dem Quellcode gebaute Installation aktualisieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Eine aus dem Quellcode gebaute Installation wird aktualisiert, indem man die neue Version auscheckt, sie neu baut und die Anwendung neu startet. Ihre Einstellungen, Formulare, Playbooks, Zertifikate und Protokolle liegen in `server/persistent`, das weder Git noch der Build verändern.

---

## Vor der Aktualisierung

Bereiten Sie die Aktualisierung so vor, dass Sie zurückkehren können, falls etwas schiefgeht:

* **Erstellen Sie ein Backup** unter **Einstellungen → Backups**. Die neue Version aktualisiert das Datenbankschema bei ihrem ersten Start.
* **Lesen Sie das [Changelog](../changelog)** für die Versionen zwischen Ihrer und der neuen.
* **Wechsel auf eine neue Hauptversion?** Folgen Sie zuerst [Auf v7 aktualisieren](../upgrade-7.html).
* **Prüfen Sie die Node.js-Version**, mit der die neue Version gebaut wird: `git show <version>:.nvmrc` gibt sie aus, nach dem `git fetch` von Schritt 1.
* **Installieren Sie den MariaDB-Client** (`mariadb-client`, oder `mariadb` auf RHEL), falls er fehlt: Die Backups brauchen ihn, und AnsibleForms aktualisiert die Datenbank erst, wenn es eines erstellt hat.
* **Sie kommen von 6.5?** Die Playbooks laufen auf einem eigenen Runner: siehe auch [Von 6.5 auf 7](#from-65-to-7).

---

## Von 6.5 auf 7

6.5 führte die Playbooks in der App aus; 7 führt sie auf einem Runner aus, einem zweiten Prozess. Einmalig, zusätzlich zu den Schritten unten:

1. Bevor Sie 6.5 stoppen, installieren Sie den MariaDB-Client und `sshpass`, erstellen Sie das Backup und bewahren Sie eine Kopie des ganzen Ordners `persistent` auf. Im Backup fehlen die Playbooks, die Zertifikate und `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Wechseln Sie auf die Node.js-Version der neuen Version, stoppen Sie die App mit `pm2 stop ansibleforms` und führen Sie die Schritte 1 und 2 unten aus
3. Fügen Sie vor dem ersten Start `RTE_TOKEN` und `CONFIG_SEED_PATH` zu `persistent/.env` hinzu und legen Sie den Config-Seed `persistent/seed.yaml` an, beides wie die [Installation](../installation/from-source.html#run) zeigt
4. Starten Sie anstelle von Schritt 3 unten die App und dann zum ersten Mal den Runner:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Ein Admin, der noch das Standardpasswort hat, wählt bei der nächsten Anmeldung ein neues. `ADMIN_PASSWORD` ändert keinen Admin, der schon existiert.

---

## 1. Die neue Version holen

Holen Sie die Release-Tags und checken Sie die gewünschte Version aus. Release-Tags tragen die Versionsnummer, und `git tag` listet sie auf; der Branch `main` kann Änderungen enthalten, die noch nicht veröffentlicht sind:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Neu bauen

Bauen Sie in denselben drei Schritten neu wie bei der Installation. Bauen Sie zuerst den Client neu:

```bash
cd client
npm ci
npm run build
```

Aktualisieren Sie dann die Abhängigkeiten des Servers:

```bash
cd ../server
npm ci --omit=dev
```

Kopieren Sie zuletzt den neu gebauten Client wieder in den Ordner `views` des Servers:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Vergleichen Sie `.env.example` im Wurzelverzeichnis des Repositorys mit Ihrer `persistent/.env`, um Einstellungen zu übernehmen, die die Version hinzufügt.

---

## 3. Neu starten

Starten Sie die Anwendung und ihren Runner, den [Node-Runner](../rte/run.html) (derselbe Server mit `AF_ROLE=rte`), neu, um den neuen Code zu laden. Das Datenbankschema wird beim ersten Start aktualisiert:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Wenn Sie von 7.2 kommen, lief der Runner im Datenbankmodus, mit den Datenbankeinstellungen und `RTE_URL`, in 7.3.0 als veraltet markiert und in 8.0.0 entfernt. Starten Sie ihn erneut im eingehenden Modus und deklarieren Sie ihn mit AnsibleForms-Anmeldedaten im Seed oder unter **Verbindungen → Runner**, wie die [Installation](../installation/from-source.html#run) zeigt: `pm2 delete ansibleforms-rte`, dann seinen Befehl `pm2 start`.

Wenn Sie die Anwendung ohne PM2 betreiben, stoppen Sie `npm run start` und den Prozess des Runners und starten Sie beide erneut.

---

## 4. Die Aktualisierung prüfen

Verfolgen Sie das Anwendungsprotokoll beim Start:

```bash
pm2 logs ansibleforms
```

Die Version allein sagt nicht, dass die Datenbank aktualisiert ist. Dies antwortet mit `{"status":"ready"}`, sobald sie es ist, mit der Adresse und dem Port Ihrer Installation:

```bash
curl -k https://localhost:8443/api/v2/ready
```

In AnsibleForms zeigt **Hilfe → Info** die laufende Version, und **Observability → Übersicht → Status** zeigt den Zustand der Datenbank, des Schemas und der anderen Systeme, von denen AnsibleForms abhängt.

---

## Zurücksetzen

Der Weg zurück zu **7.11.0 oder neuer** braucht nur den alten Code: Checken Sie die Version, die Sie vorher betrieben haben und die **Hilfe → Info** zeigte, mit `git checkout <version>` aus und bauen und starten Sie dann wie in den Schritten 2 und 3 neu.

Eine **ältere Version** braucht auch das vor der Aktualisierung erstellte Backup (siehe [Zurück zu einer älteren Version](index.html#going-back-to-an-older-release)):

1. Stoppen Sie beide Prozesse mit `pm2 stop ansibleforms ansibleforms-rte`, checken Sie die alte Version aus und bauen Sie sie wie in Schritt 2 neu
2. Leeren Sie die Datenbank und laden Sie das Backup, mit `<folder>` als Ordner des Backups und mit dem Datenbankbenutzer aus `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Wird ein MySQL-Server mit eigenem Zertifikat mit `self-signed certificate in certificate chain` abgelehnt, ergänzen Sie `--ssl-verify-server-cert=OFF`
3. Legen Sie seine Konfiguration und seine Formulare zurück und entfernen Sie den Ordner `roles`, den 7.11.0 hinzugefügt hat (unter 7.9.0 auch `categories` und `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Starten Sie beide Prozesse wieder mit `pm2 restart ansibleforms ansibleforms-rte`

**Zurück zu 6.5**, das keinen Runner hat und den Config-Seed von 7 ablehnt, entfernen Sie außerdem den Runner, bevor Sie die App starten: `pm2 delete ansibleforms-rte`, dann `pm2 save`. Nehmen Sie `RTE_TOKEN` und `CONFIG_SEED_PATH` aus `persistent/.env`, und auch `ENCRYPTION_SECRET`, wenn Sie es mit 7 hinzugefügt haben: Die Passwörter des Backups wurden ohne es verschlüsselt.
