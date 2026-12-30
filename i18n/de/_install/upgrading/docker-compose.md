---
layout: default
title: "Docker Compose"
parent: "Aktualisieren"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Eine mit dem Docker-Compose-Projekt angelegte Installation aktualisieren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Das Docker-Compose-Projekt betreibt drei Container: MySQL (`mysqldb`), AnsibleForms (`app`) und den [Runner](../rte/runner/), der die Playbooks ausführt (`rte`) und jeden Job in einem eigenen Container startet. AnsibleForms, der Runner und das Image der Jobs (`RTE_IMAGE`) verwenden das Image-Tag `7`, das immer auf die neueste 7.x-Version zeigt. Eine Aktualisierung zieht die Images erneut und erstellt die Container neu, deren Image sich geändert hat. Alles, was erhalten bleiben muss, liegt im Ordner `data` und bleibt bewahrt.

---

## Vor der Aktualisierung

Bereiten Sie die Aktualisierung so vor, dass Sie zurückkehren können, falls etwas schiefgeht:

* **Erstellen Sie ein Backup** unter **Einstellungen → Backups**. Die neue Version aktualisiert das Datenbankschema bei ihrem ersten Start.
* **Bewahren Sie eine Kopie von `docker-compose.yml`, `.env` und `data/seed.yaml` auf**, außerhalb des Projektordners: Ein [Zurücksetzen](#roll-back) braucht sie.
* **Lesen Sie das [Changelog](../changelog)** für die Versionen zwischen Ihrer und der neuen.
* **Wechsel auf eine neue Hauptversion?** Folgen Sie zuerst [Auf v7 aktualisieren](../upgrade-7.html).
* **Sie kommen von 6.5?** Das Projekt bekommt einen Runner, neue Einstellungen und einen anderen Benutzer für seine Dateien: siehe zuerst [Von 6.5 auf 7](#from-65-to-7).
* **Kommen Sie von 7.6 oder älter, 6.5 eingeschlossen?** Das MySQL des Projekts wechselt von 8.4 auf 9.7: siehe [Von 7.6 auf 7.7](#from-76-to-77), bevor Sie die neue `docker-compose.yml` übernehmen.
* **Sie kommen von 7.2?** Aktualisieren Sie `docker-compose.yml` und `data/seed.yaml` gemeinsam: siehe zuerst [Von 7.2 auf 7.3](#from-72-to-73).
* **Sie kommen von 7.8 oder älter?** Der Runner führt jeden Job in einem eigenen Container aus: siehe [Von 7.8 auf 7.9](#from-78-to-79).
* **Kommen Sie von 7.9, 7.10 oder 7.11?** Übernehmen Sie die neue `docker-compose.yml`: Ab 7.12.0 dürfen die Jobs in `data/ansible/roles` und `data/ansible/collections` schreiben, was das Beispiel-Playbook braucht, das aus Galaxy installiert.

---

## Von 6.5 auf 7

Das 6.x-Projekt, auf seinem Branch `release/6.x`, hat keinen Runner, läuft als root und verbindet sich als root mit MySQL. Führen Sie diese Schritte einmalig im Ordner des Projekts aus, bevor Sie 7 starten:

1. Führen Sie die Schritte 1 bis 3 von [Von 7.6 auf 7.7](#from-76-to-77) aus, solange MySQL noch 8.4 ist
2. Übernehmen Sie `docker-compose.yml` und `data/seed.yaml` aus dem Branch `main` des Repositorys und behalten Sie Ihre `.env` und Ihren Ordner `data`. Der Seed deklariert den Runner; ohne ihn verweigert die App den Start
3. Ändern Sie in `.env` `HOME_DIR=/root` auf `HOME_DIR=/home/node`. Die Container hängen `data/ssh` und `data/git` dort ein; mit dem alten Wert erzeugt AnsibleForms einen neuen SSH-Schlüssel, und Ihre Server und Repositorys lehnen ihn ab
4. Fügen Sie die Einstellungen, die 7 braucht, zu `.env` hinzu: das root-Passwort von MySQL (das in `MYSQLDB_PASSWORD` steht, wenn `MYSQLDB_USER` `root` ist), ein Token mit mindestens 16 Zeichen und die Engine des Runners:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. Die 7er-Images laufen als uid 1000 statt als root. Legen Sie die Ordner an, die 7 hinzufügt, und geben Sie diesem Benutzer dann alles in `data` außer den MySQL-Dateien:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Ziehen und starten Sie dann wie unten. Der erste Start verschiebt die AWX-Verbindungen nach **Verbindungen → Runner**, die Mail-Einstellungen in einen Mailkanal und die Rollen, Kategorien und Konstanten aus `config.yaml` in eigene Ordner. Ein Admin, der noch das Standardpasswort hat, wählt bei der nächsten Anmeldung ein neues.

---

## Von 7.2 auf 7.3

Bis 7.2.0 erhielt der Dienst `rte`, damals der Node-Runner, die Einstellungen der Datenbank, und sein in `data/seed.yaml` deklarierter Runner lief im Datenbankmodus, der in 7.3.0 als veraltet markiert und in 8.0.0 entfernt wird. Seit 7.3.0 verbindet sich die App mit dem Runner auf `http://rte:8000` und hält einen WebSocket offen (`RTE_MODE=inbound`, siehe [Modi](../rte/modes.html)), und der Runner hält keine Datenbankeinstellungen. Nehmen Sie beide Dateien vom Branch `main` des Repositorys und behalten Sie Ihre `.env`:

| Datei | Was sich ändert |
|---|---|
| `docker-compose.yml` | Der Dienst `rte` liest `.env` nicht mehr: Er bekommt `RTE_MODE=inbound`, `RTE_TOKEN` und `RTE_FILES=local` und kein `DB_*` |
| `data/seed.yaml` | AnsibleForms-Anmeldedaten `rte` mit `url: http://rte:8000` und `password: ${RTE_TOKEN}` sowie der Runner `rte` mit `rte_mode: inbound` und `credential: rte` |

Ändern Sie beide. Nur mit der neuen Compose-Datei behält der Seed den Runner `rte` im Datenbankmodus: die App ruft den Runner wie einen aus 7.2 auf, worauf der neue Runner nicht antwortet, und kein Playbook läuft. Ein Seed, den Sie selbst geändert haben, braucht dieselben Anmeldedaten und dasselbe `rte_mode`.

Ein Runner, den der Seed angelegt hat, bleibt verwaltet, schreibgeschützt unter **Verbindungen → Runner**, auch nachdem Sie `CONFIG_SEED_PATH` entfernt haben: Nur ein Seed, der angewendet wird, gibt einen Runner frei, den er nicht mehr deklariert. Behalten Sie also den Seed und setzen Sie `rte_mode` dort, statt `CONFIG_SEED_PATH` zu entfernen, um den Runner von Hand zu ändern.

Der [Installer](../installation/installer.html#upgrade) erledigt das selbst: Seine Aktualisierung ersetzt `docker-compose.yml`, und `data/seed.yaml`, wenn es ein unveränderter Seed aus dem Repository ist. Ein von Hand geänderter bleibt erhalten, und der neue wird daneben gespeichert.

---

## Von 7.6 auf 7.7

Ab 7.7.0 betreibt die `docker-compose.yml` des Projekts MySQL 9.7, das LTS-Release nach 8.4. MySQL aktualisiert seine Dateien beim ersten Start an Ort und Stelle, sobald Sie diese Schritte ausgeführt haben, solange noch 8.4 läuft:

1. Sichern Sie die Datenbank, wie vor jeder Aktualisierung
2. Listen Sie die Benutzer auf, die sich noch mit `mysql_native_password` anmelden, das MySQL 9 nicht mehr hat, und stellen Sie jeden von ihnen mit seinem eigenen Passwort auf `caching_sha2_password` um:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Entfernen Sie die Zeile `mysql_native_password=ON` aus `data/mysql/my.cnf`: Mit ihr verweigert MySQL 9 den Start
4. Übernehmen Sie die neue `docker-compose.yml`, dann ziehen und starten Sie wie unten

Der [Installer](../installation/installer.html#upgrade) führt diese Schritte selbst aus, für root und den Benutzer der App.

---

## Von 7.8 auf 7.9

Ab 7.9.0 ist der Dienst `rte` der [AnsibleForms-Runner](../rte/runner/), anstelle des Node-Runners: Er startet jeden Job in einem eigenen Container aus `RTE_IMAGE`, über den Socket der Engine. Übernehmen Sie `docker-compose.yml` aus dem Branch `main` des Repositorys und behalten Sie Ihre `.env`:

* Ergänzen Sie `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` und `RTE_USER` in Ihrer `.env`, wie die `.env` des Repositorys sie hat
* Setzen Sie `ENGINE_SOCKET_GID` auf die Gruppe des Sockets der Engine auf Ihrem Host, nicht auf die `0` des Repositorys. Mit der falschen Gruppe scheitert jeder Job mit `permission denied` auf `/run/engine.sock`. Ein Runner ab 7.14.0 erscheint dann als unhealthy, und sein Protokoll nennt die Gruppe, die zu setzen ist; ein älterer sieht gesund aus:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Legen Sie die Ordner, die die Jobs einhängen, an, bevor der erste Job läuft. Docker legt einen fehlenden als root an, und dann scheitern Uploads, Variablendateien und `pip install` mit `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Ein Job sieht seine Playbooks und diese aus `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` und `uploads`
* Andere Dateien aus `data`, die ein Playbook liest, gehören in sein Repository oder in [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

Der [Installer](../installation/installer.html#upgrade) schreibt die neue Compose-Datei und ergänzt diese Einstellungen in `.env` selbst. Jobs lesen `vars` und `uploads`, können sie aber nicht ändern, und eine Datei aus `data`, die Ihre Playbooks außerhalb dieser Ordner lesen, braucht weiterhin ihr Repository oder `RTE_JOB_MOUNTS`.

---

## 1. Die neuen Images ziehen

Laden Sie die neuesten Images der Tags in `docker-compose.yml` herunter:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. Die Container neu erstellen

Starten Sie das Projekt erneut; die Container, deren Image sich geändert hat, werden neu erstellt:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

MySQL aktualisiert seine Dateien, wenn sich seine Version ändert, was auf einer langsamen Festplatte Minuten dauern kann. Endet der Befehl währenddessen mit `container af_db is unhealthy`, verfolgen Sie `sudo docker compose logs -f mysqldb`, bis es `ready for connections` ist, und führen Sie ihn dann erneut aus.

---

## 3. Die Aktualisierung prüfen

Verfolgen Sie das Protokoll von AnsibleForms beim Start. Der erste Start einer neuen Version aktualisiert das Datenbankschema, und die App verbindet sich mit dem Runner, sobald sie läuft:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

In AnsibleForms zeigt **Hilfe → Info** die laufende Version, und **Observability → Übersicht → Status** zeigt den Zustand der Datenbank, des Schemas und der anderen Systeme, von denen AnsibleForms abhängt.

---

## Zurücksetzen

Der Weg zurück zu **7.11.0 oder neuer** braucht nur die alten Tags: Fixieren Sie die Version, die Sie vorher betrieben haben und die **Hilfe → Info** zeigte, beim AnsibleForms-Image, beim Image des Runners und bei `RTE_IMAGE` in `docker-compose.yml`, anstelle von `7`, und führen Sie Schritt 2 erneut aus. Setzen Sie die Tags wieder auf `7`, um wieder Updates zu erhalten.

Eine **ältere Version** braucht auch ihre Dateien und das Backup zurück (siehe [Zurück zu einer älteren Version](index.html#going-back-to-an-older-release)):

1. Suchen Sie das Backup, das vor der Aktualisierung erstellt wurde. Das von AnsibleForms selbst erstellte hat die Beschreibung *Before the upgrade to* und die neue Version:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Stoppen Sie die App und den Runner und lassen Sie MySQL laufen:

   ```bash
   sudo docker compose stop app rte
   ```

3. Leeren Sie die Datenbank und laden Sie das Backup, mit `<folder>` als Ordner des Backups:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Legen Sie seine Konfiguration und seine Formulare zurück und entfernen Sie den Ordner `roles`, den 7.11.0 hinzugefügt hat (unter 7.9.0 auch `categories` und `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Legen Sie die `docker-compose.yml`, `.env` und `data/seed.yaml` zurück, die Sie aufbewahrt haben (das Repository hat sie ab 7.3.0 auch unter dem Tag `v<version>`), und fixieren Sie die alte Version anstelle des Tags der Hauptversion. Hat die Aktualisierung MySQL auf 9.7 gebracht, ändern Sie das MySQL-Image der alten Datei auf `mysql:9.7`: 8.4 startet nicht auf den aktualisierten Dateien
6. Starten Sie das Projekt. `--remove-orphans` entfernt den Container des Runners, wenn die alte Datei keinen hat, wie bei 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

Von 7.8.0 bis 7.10.x können Sie behalten, was nach der Aktualisierung gespeichert wurde: Überspringen Sie Schritt 3. Die Rollen, Kategorien und Konstanten sind dann die des Backups. Das Image des Runners hat keine Version vor 7.8.0: Eine ältere `docker-compose.yml` betreibt ihren Dienst `rte` aus `ansibleforms-rte-full`.

**VIDEO**: [So aktualisieren Sie AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
