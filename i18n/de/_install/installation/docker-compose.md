---
layout: default
title: "Docker Compose"
parent: "Installation"
nav_order: 2
translated_from: dc19ce588a718ac2899c0178f42e78bc24561742
---

# Docker Compose
{: .no_toc }

AnsibleForms, sein Runner und MySQL gemeinsam mit einem Compose-Werkzeug
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Das [Docker-Compose-Projekt](https://github.com/ansibleforms/docker) betreibt drei Container: MySQL, die AnsibleForms-App und den [Runner](../rte/runner/), der jeden Job in einem eigenen Container ausführt. Es enthält ihre Einstellungen, Beispielformulare und Playbooks, daher ist die einzige weitere Voraussetzung Docker oder Podman mit dem zugehörigen Compose-Werkzeug.

Der [Installer](installer.html) lädt dieses Projekt herunter, füllt seine Einstellungen und Secrets aus und startet es mit einem Befehl. Diese Seite richtet es von Hand ein.

---

## Voraussetzungen

Bevor Sie beginnen, benötigen Sie:

* **Linux-Rechner** : eine beliebige Distribution, mit bescheidener CPU und wenig Arbeitsspeicher
* **Zugriff auf GitHub** : um das Docker-Compose-Projekt von GitHub herunterzuladen oder zu klonen
* **Docker oder Podman** : eine Container-Engine, deren Installation weiter unten beschrieben ist
* **Ein Compose-Werkzeug** : Docker Compose oder podman-compose, um die drei Container aus wenigen Konfigurationsdateien zu starten

**VIDEO**: [So installieren Sie AnsibleForms](https://www.youtube.com/watch?v=IHGIggmtTuA)

---

## Einen Installationsort wählen

Legen Sie einen Ordner für das Projekt an; die Beispiele verwenden `/srv/apps`:

```bash
sudo mkdir /srv/apps
cd /srv/apps
```

---

## Das Docker-Compose-Projekt klonen

Installieren Sie Git:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

```bash
sudo apt-get install -y git
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

```bash
sudo apt-get install -y git
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

```bash
sudo dnf install -y git
```

</div>
</div>

Klonen Sie dann das Docker-Compose-Projekt in diesen Ordner:

```bash
sudo git clone https://github.com/ansibleforms/docker.git ansibleforms-docker
cd ansibleforms-docker
```

---

## Die richtigen Berechtigungen setzen

Die App und der Runner laufen als Benutzer `node` (uid 1000), geben Sie diesem Benutzer daher den Ordner `data`:

```bash
sudo chown -R 1000:1000 ./data
```

Wenn Sie von 6 kommen, dessen Container als root lief, führen Sie dasselbe `chown` einmal aus, bevor Sie 7 starten. MySQL holt sich beim Start seinen eigenen Ordner zurück.

---

## Eine Container-Engine installieren

Installieren Sie Docker oder Podman, jeweils mit dem zugehörigen Compose-Werkzeug:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

Installieren Sie Docker Engine mit dem Compose-Plugin aus dem Repository von Docker (siehe die [Docker-Installationsanleitungen](https://docs.docker.com/engine/install)):

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

```bash
# Docker's own apt repository
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

```bash
# Docker's own apt repository
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

```bash
# Docker's own dnf repository (Rocky / Alma : use .../linux/centos/docker-ce.repo)
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

</div>
</div>

Sorgen Sie dann dafür, dass Namen innerhalb der Container aufgelöst werden, und starten Sie Docker als Dienst:

```bash
sudo mkdir -p /etc/docker
echo "{\"dns-opts\":[\"ndots:15\"]}" | sudo tee /etc/docker/daemon.json
sudo systemctl enable --now docker
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Podman braucht keinen Dienst, der Runner braucht aber seinen API-Socket, der unten gestartet wird. Installieren Sie Podman zusammen mit podman-compose:

<div class="af-tabs" data-tab-group="linux">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="ubuntu" aria-selected="true">Ubuntu</button>
<button type="button" role="tab" class="af-tab" data-tab="debian" aria-selected="false">Debian</button>
<button type="button" role="tab" class="af-tab" data-tab="rhel" aria-selected="false">RHEL / Rocky / Alma</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="ubuntu" markdown="1">

```bash
sudo apt-get install -y podman podman-compose
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="debian" markdown="1" hidden>

```bash
sudo apt-get install -y podman podman-compose
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="rhel" markdown="1" hidden>

```bash
sudo dnf install -y podman
# podman-compose comes from EPEL (on RHEL, enable EPEL as Red Hat documents it)
sudo dnf install -y epel-release
sudo dnf install -y podman-compose
```

</div>
</div>

Starten Sie dann den Socket von Podman (rootless: `systemctl --user enable --now podman.socket`):

```bash
sudo systemctl enable --now podman.socket
```

</div>
</div>

---

## Anpassen

Prüfen Sie die Variablen in den Dateien `.env` und `docker-compose.yml` und ändern Sie jedes Passwort: `MYSQLDB_ROOT_PASSWORD`, `MYSQLDB_PASSWORD`, `ADMIN_PASSWORD` und `RTE_TOKEN`. [Mehr über die Umgebungsvariablen](../customization). Die App verbindet sich mit MySQL als `ansibleforms` (`MYSQLDB_USER`), mit allen Rechten auf dem Schema `AnsibleForms` und keinen anderswo; root ist nur für MySQL selbst da. MySQL legt diesen Benutzer nur bei seinem ersten Start an: Eine Installation, die sich bisher als root verbunden hat, legt ihn einmalig an, mit dem Passwort aus `MYSQLDB_PASSWORD`, bevor sie mit dieser `.env` startet:

```bash
sudo docker compose up -d mysqldb
sudo docker compose exec mysqldb mysql -uroot -p -e "CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<MYSQLDB_PASSWORD>';
  GRANT ALL PRIVILEGES ON AnsibleForms.* TO 'ansibleforms'@'%';"
```

Setzen Sie vor dem ersten Start auch diese beiden, die in `.env` auskommentiert sind:

| Variable | Was sie bewirkt |
|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Verschlüsselt die in der Datenbank gespeicherten Passwörter und Tokens: eine Zufallszeichenfolge aus 32 Zeichen. Ohne sie gilt ein Standardschlüssel, der im Quellcode öffentlich ist |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Signiert die Sitzungen: eine lange Zufallszeichenfolge. Ohne sie melden sich alle nach jedem Neustart erneut an |

Der Runner startet jeden Job über den Socket der Engine in einem eigenen Container; geben Sie ihm daher an, welche Engine und welchen Socket er verwenden soll:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

Der Runner tritt der Gruppe des Docker-Sockets bei. Setzen Sie diese Gruppe in `.env`:

```bash
cd /srv/apps/ansibleforms-docker
sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

Ändern Sie diese Einstellungen in `.env`:

| Einstellung | Podman als root | Rootless Podman |
|---|---|---|
| `RTE_ENGINE` | `podman` | `podman` |
| `ENGINE_SOCKET` | `/run/podman/podman.sock` | `/run/user/<uid>/podman/podman.sock` |
| `ENGINE_SOCKET_GID` | Die Gruppe des Sockets: `sudo stat -c %g /run/podman/podman.sock` | `0` |
| `RTE_USER` | `1000` | `0` |

</div>
</div>

Der Dienst `rte` ist der [Runner](../rte/runner/) und wird nicht auf dem Host veröffentlicht. Die App verbindet sich mit `RTE_TOKEN` auf `http://rte:8000` und hält einen WebSocket offen (`RTE_MODE=inbound`, siehe [Modi](../rte/modes.html)): Der Runner erhält keine Datenbankeinstellungen und nicht die Geheimnisse der `.env`. Der Config-Seed `data/seed.yaml` legt AnsibleForms-Anmeldedaten mit dem Token und dieser Adresse an sowie den Standard-Runner `rte` im Modus inbound, der sich damit anmeldet. Seit 7.9.0 startet der Runner jeden Job in einem eigenen Container aus `ansibleforms-rte-full` (`RTE_IMAGE`), mit den Dateien des Jobs aus demselben Ordner `data` (`RTE_FILES=local`), und hängt `data/ansible`, den SSH-Schlüssel, die pip-Bibliotheken sowie die Variablendateien und Uploads (schreibgeschützt) in jeden ein (`RTE_JOB_MOUNTS`). Er startet sie über den Socket der Engine, der ihm deren volle Rechte auf dem Host gibt: Reservieren Sie diesen Server für AnsibleForms. Brauchen Ihre Playbooks weitere Collections oder Python-Bibliotheken, bauen Sie ein eigenes Image und tragen es als `RTE_IMAGE` ein (siehe [Ein eigenes Image bauen](../rte/images.html#build-your-own-rte)).

---

## Das Docker-Compose-Projekt starten

Starten Sie die drei Container im Hintergrund. Die App wartet, bis MySQL gesund ist, und verbindet sich dann mit dem Runner:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
# with the older standalone tool : sudo docker-compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose up -d
# podman is service-less : you can run it as any user, with or without sudo
```

</div>
</div>

---

## Die Anwendung testen

Sobald die Container laufen, öffnen Sie AnsibleForms im Browser:

* Öffnen Sie `https://your_ip` (Port 443, siehe `WEBAPP_LOCAL_PORT` in der .env-Datei)
* Melden Sie sich als `admin` mit dem `ADMIN_PASSWORD` aus der `.env`-Datei an; solange es noch das Standardpasswort `AnsibleForms!123` ist, wählen Sie ein neues Passwort
* Prüfen Sie unter **Verbindungen > Runner**, dass der Runner als `rte` aufgeführt ist, der Standard-Runner, und dass seine Seite seine **Verbindung** als **Verbunden** zeigt
* Nächste Schritte:
  * Erstellen Sie Formulare, indem Sie YAML-Dateien in den Ordner data/forms/ legen oder den eingebauten Designer verwenden
  * Legen Sie Ihre Playbooks in den Ordner data/playbooks/
  * Fügen Sie eine LDAP-Verbindung hinzu
  * Fügen Sie Benutzer und Gruppen hinzu
  * Fügen Sie Runner für Vorlagenformulare hinzu: AWX, AAP oder Ascender, Semaphore, Rundeck oder Jenkins
  * Fügen Sie Anmeldedaten für externe Verbindungen hinzu, etwa andere MySQL-Server oder REST-APIs, oder um sie an Ansible-Playbooks zu übergeben
  * Verbinden Sie Git-Repositories und legen Sie fest, ob Ihre Formulare und/oder Playbooks mit einem Repository synchronisiert werden

---

## Dateistruktur

Das Docker-Compose-Projekt hat folgende Ordnerstruktur:

```bash
.
├── docker-compose.yml # the mysqldb, app and rte containers
├── .env # the settings, see the variables below
└── data # everything that must survive an upgrade, mounted in the app and the rte
    ├── ansible # given to each job (RTE_JOB_MOUNTS)
    │   ├── ansible.cfg # ansible settings
    │   ├── roles # roles you install
    │   └── collections # collections you install
    ├── forms # 1 or more yaml files with forms
    ├── functions # custom javascript functions and jq definitions
    ├── git # .gitconfig for repository connections
    ├── mysql
    │   ├── my.cnf # MySQL settings
    │   └── db # the database files (created at first start)
    ├── playbooks # your ansible playbooks, with sample maintenance playbooks
    ├── repositories # local clones of your git repositories
    ├── ssh # the client sshkey (created at first start)
    ├── python # die Python-Bibliotheken, die das Playbook pip install hinzufügt, an jeden Job übergeben
    ├── roles # die Rollen, die kein Repository enthält
    ├── categories # the categories no repository holds
    ├── constants # die Konstanten, die kein Repository enthält (bei Bedarf angelegt)
    ├── vars # Variablendateien, an jeden Job übergeben
    ├── uploads # in Formularen hochgeladene Dateien, an jeden Job übergeben
    ├── seed.yaml # the config seed: registers the runner rte as the default one
    ├── certificates # self-signed certificates (created at first start) - replace with your own
    ├── logs # the logfiles (created at first start)
    ├── backups # database backups (created when needed)
    └── forms_backups # form backups (created when needed)
```
