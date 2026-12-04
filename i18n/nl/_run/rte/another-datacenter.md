---
layout: default
title: Een ander datacenter
parent: AnsibleForms-runner
nav_order: 6
translated_from: 6651d842c8804a4e2901b1d39e805d9dbc86e8ec
---

# Een runner in een ander datacenter
{: .no_toc }

Een runbook: van een kale host in een tweede datacenter tot de eerste job
{: .fs-6 .fw-300 }

* TOC
{:toc}

---

Voor beheerders: wanneer de beheerde hosts van een tweede datacenter vanuit een runner in dat datacenter moeten worden bereikt, niet vanuit het eerste.

{: .note }
> **De makkelijke weg.** Het [installatieprogramma](../installation/installer.html#a-runner) voert elke stap hieronder met één opdracht uit op de runnerhost:
> `curl -fsSL https://ansibleforms.com/install | sh -s -- install --role runner`, met `--join afj_...` om hem meteen te laten goedkeuren.
> Dit runbook doet het met de hand met de [Node-runner](run.html), met Docker of Podman, zodat je elk onderdeel kunt zien en aanpassen. De
> [Runner](runner/) in Go van het installatieprogramma start zoals [Docker en Podman](runner/docker.html) laat zien; de stappen eromheen blijven hetzelfde.

---

## Waar je mee eindigt

De controller, de worker en de database blijven waar ze zijn, in datacenter 1. Datacenter 2 krijgt een host die één runnercontainer in
uitgaande modus draait ([`RTE_MODE=outbound`](../customization/server.html#env_RTE_MODE), zie [Modi](modes.html#outbound)): hij belt de controller via
HTTPS en houdt één WebSocket open, wordt lid als eigen runner, en draait de playbooks van de formulieren die hem noemen tegen de beheerde
hosts van datacenter 2.

| Waar | Wat daar draait | Praat met |
|---|---|---|
| Datacenter 1 | De controller-nodes, de worker, de database (zoals nu) | Niets nieuws: het neemt de socket van de runner aan op zijn gebruikelijke HTTPS-adres |
| Datacenter 2, de runnerhost | Docker of Podman, en de runnercontainer | De controller op `CONTROLLER_URL` via HTTPS, en de beheerde hosts van datacenter 2 |

De runner bevat geen databasereferenties en geen `ENCRYPTION_SECRET`, alleen een eigen token. Niets maakt er verbinding mee, dus hij heeft geen open
poort, geen DNS-naam en geen certificaat nodig. De controller stuurt de playbooks en de inventories met elke job mee (`RTE_FILES=transfer`, de
standaard), dus de runner heeft er geen kopie van nodig en geen gedeelde schijf.

Elke opdracht hieronder draait in een terminal op de runnerhost, als een gebruiker met `sudo`, tenzij anders vermeld. Het duurt ongeveer 20 minuten,
waarvan het meeste wachten op de image.

---

## 0. Voordat je begint

Verzamel het volgende:

| Wat | Waar het vandaan komt |
|---|---|
| Het adres van de controller | `CONTROLLER_URL`: het adres dat mensen in een browser openen, zoals `https://forms.example.com`, met het basispad als dat er is |
| Het certificaat van de controller | Ondertekend door een publieke CA, een private CA (je hebt het certificaat ervan nodig, stap 6), of zelfondertekend |
| Een proxy | De `HTTPS_PROXY` die dit datacenter gebruikt om datacenter 1 te bereiken, als die er is |
| De naam van de runner | Zijn naam onder **Verbindingen > Runners**, die formulieren noemen met `runner:`, zoals `rte-dc2`: letters, cijfers en `_ . : @ -` |
| Een jointoken | Optioneel: een [jointoken](../runners/list.html#join-tokens) (`afj_...`) keurt de runner meteen goed. Zonder jointoken keurt een admin hem goed (stap 8) |
| De ssh-sleutel | De privésleutel die de playbooks gebruiken om de beheerde hosts te bereiken, of het recht om er een aan te maken |

De controller moet 7.3.0 of later draaien. Om een jointoken voor deze ene runner te maken, roept een admin de API één keer aan (zie
[Jointokens](../runners/list.html#join-tokens)):

```bash
curl -X POST https://forms.example.com/api/v2/runner/jointoken \
  -H "Authorization: Bearer <an admin's token>" -H "Content-Type: application/json" \
  -d '{ "name": "rte-dc2", "expiresInHours": 24, "maxUses": 1 }'
```

---

## 1. De host voorbereiden

De runner is een container, dus de host heeft een container-engine nodig en verder niets: Node.js, python en ansible zitten in de image.

| Nodig | Waarom |
|---|---|
| Linux op **x86_64** (amd64) of **aarch64** (arm64) | De RTE-images worden vanaf 7.6.0 voor beide gepubliceerd, daarvoor alleen voor amd64 |
| 2 CPU's en 4 GB geheugen, of meer | Eén runner draait tot [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks tegelijk (10), elk met zijn forks: dimensioneer hem daarvoor |
| 20 GB vrije schijfruimte | De image `-rte-full` is ongeveer 3,3 GB, plus een image tijdens updates, de jobbestanden die de controller stuurt en de tijdelijke bestanden van de jobs |
| Docker, of Podman met podman-compose | Om de image te pullen en te draaien |
| De tijd ingesteld via NTP | De tijden van de jobs worden met die van de controller vergeleken |

**Docker**, op Ubuntu of Debian (andere distributies: [docs.docker.com/engine/install](https://docs.docker.com/engine/install/)):

```bash
sudo apt-get update && sudo apt-get install -y ca-certificates curl chrony
curl -fsSL https://get.docker.com | sudo sh
sudo systemctl enable --now docker chrony
sudo usermod -aG docker $USER          # log out and in again, so docker works without sudo
docker run --rm hello-world
docker compose version
```

**Podman**, op RHEL, Rocky of Alma Linux:

```bash
sudo dnf install -y podman podman-compose chrony
sudo systemctl enable --now chronyd
podman run --rm quay.io/podman/hello
```

Schrijf met Podman in elke opdracht hieronder `podman` voor `docker` en `podman-compose` voor `docker compose`.

---

## 2. Netwerk en firewall

De runner opent elke verbinding zelf. Niets bereikt hem van buitenaf:

| Van | Naar | Poort | Waarom |
|---|---|---|---|
| De runnerhost | De controller, op `CONTROLLER_URL` (via `HTTPS_PROXY` als die is ingesteld) | De poort van de controller, `443` achter de meeste proxy's | De socket waarover de jobs, hun bestanden en hun uitvoer gaan |
| De runnerhost | De beheerde hosts van datacenter 2 | ssh (`22`), WinRM, hun API's | De playbooks draaien vanaf hier |
| De runnerhost | `ghcr.io` | `443` | Om de image te pullen, tenzij die uit je eigen registry of een bestand komt (stap 4) |

Open geen inkomende poort voor de runner. Zijn `PORT` (`8000`) bedient alleen `/live`, `/ready` en `/metrics`, voor de probes op deze host.

De runner belt `CONTROLLER_URL` met `/api/v2/rte/socket` erachter, als WebSocket. Een reverse proxy voor de controller moet de upgrade voor
dat pad doorgeven (zie [Runner-WebSockets](../production/reverse-proxy.html#runner-websockets)). Controleer vanaf hier of de controller antwoordt:

```bash
curl -sS https://forms.example.com/api/v2/version
```

---

## 3. Mappen

Alles staat onder `/opt/af-rte`. De runner draait als de gebruiker `node` (uid 1000), dus zijn gegevens horen bij die uid:

```bash
sudo mkdir -p /opt/af-rte/data/{ssh,certificates,ansible/roles,ansible/collections,git}
sudo touch /opt/af-rte/data/ansible/ansible.cfg /opt/af-rte/data/git/.gitconfig
```

| Map | In de container | Bevat |
|---|---|---|
| `data/` | `/app/dist/persistent` | De spool (`rte-spool`: de uitvoer en het einde van elke job tot de controller ze heeft opgeslagen), de jobbestanden die de controller stuurde (`rte-files`), een private CA, de python-bibliotheken die een playbook installeert |
| `data/ssh/` | `/home/node/.ssh` | De ssh-sleutel en `known_hosts` van de playbooks |
| `data/ansible/` | `/etc/ansible/...` | Een eigen `ansible.cfg`, rollen en collecties, gekoppeld in plaats van ingebouwd |

Houd `data/` op de host: een herstarte runner verstuurt dan nog wat de controller nog niet had opgeslagen, en behoudt zijn cache van jobbestanden.

**ssh-sleutel.** Kopieer de sleutel die de playbooks in datacenter 1 gebruiken, of maak er een voor dit datacenter en geef de publieke helft aan de beheerde hosts:

```bash
sudo ssh-keygen -t ed25519 -N "" -C "ansibleforms-rte-dc2" -f /opt/af-rte/data/ssh/id_ed25519
sudo cat /opt/af-rte/data/ssh/id_ed25519.pub      # add it to ~/.ssh/authorized_keys of the managed user on each host
sudo sh -c 'ssh-keyscan host1.dc2.example.com host2.dc2.example.com >> /opt/af-rte/data/ssh/known_hosts'
```

Geef daarna alles aan uid 1000, met de sleutel alleen leesbaar voor de eigenaar:

```bash
sudo chown -R 1000:1000 /opt/af-rte/data
sudo chmod 700 /opt/af-rte/data/ssh && sudo chmod 600 /opt/af-rte/data/ssh/id_*
```

---

## 4. De image

Kies een van de twee.

### Optie A: de officiële image
{: .no_toc }

De gepubliceerde images staan in de GitHub Container Registry, openbaar, zonder aanmelding (zie [Images](images.html) voor de drie lagen).
Neem dezelfde laag als in datacenter 1. `:7` volgt de nieuwste release van 7, zoals de `:7` van de controller:

```bash
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

Een host zonder internettoegang haalt de image van een host die dat wel heeft:

```bash
# on a host with internet
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
docker save ghcr.io/ansibleforms/ansibleforms-rte-full:7 | gzip > rte-full-7.tar.gz
# copy the file to the runner host, then there
docker load < rte-full-7.tar.gz
```

Of push haar één keer naar je eigen registry (`docker tag` en `docker push`), en gebruik die naam in de volgende stappen.

### Optie B: je eigen image
{: .no_toc }

Als de playbooks van datacenter 2 collecties of python-bibliotheken nodig hebben die de officiële image mist (bijvoorbeeld die van VMware voor de vCenter van dit
datacenter), bouw dan op `ansibleforms-rte-core`:

```bash
sudo mkdir -p /opt/af-rte/build
sudo tee /opt/af-rte/build/Dockerfile >/dev/null <<'EOF'
FROM ghcr.io/ansibleforms/ansibleforms-rte-core:7
# the collections and python libraries these playbooks use : no root needed, both belong to node
RUN ansible-galaxy collection install community.vmware -p /usr/share/ansible/collections \
 && pip install --no-cache-dir pyvmomi
EOF
docker build --pull -t af-rte-dc2 /opt/af-rte/build
```

Bouw haar opnieuw bij elke nieuwe release van de controller (zie [Je eigen RTE bouwen](images.html#build-your-own-rte)). Bouw met meerdere runnerhosts
één keer en push naar je eigen registry. Offline doe je `docker save` en `docker load` met de gebouwde image zoals in optie A.

---

## 5. Instellingen

Een nieuw eigen [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN), minstens 16 tekens. Het is het wachtwoord van deze runner: de controller
bewaart het in de RTE-referentie van de runner, en verzegelt er de geheimen van elke job mee.

```bash
openssl rand -base64 24
```

```bash
sudo tee /opt/af-rte/rte.env >/dev/null <<'EOF'
RTE_MODE=outbound
CONTROLLER_URL=https://forms.example.com
RTE_NAME=rte-dc2
RTE_TOKEN=<the new token>
# optional, the first time only : approved at once instead of waiting for an admin
RTE_JOIN_TOKEN=<afj_..., or remove this line>
PORT=8000
PYTHONPATH=/app/dist/persistent/python/lib
EOF
sudo chmod 600 /opt/af-rte/rte.env
```

| Variabele | Betekenis |
|---|---|
| [`RTE_MODE`](../customization/server.html#env_RTE_MODE) | `outbound`: de runner belt de controller. Zonder deze variabele start de runner in de verouderde databasemodus |
| [`CONTROLLER_URL`](../customization/server.html#env_CONTROLLER_URL) | Het adres van de controller, `http://` of `https://`, met het basispad als dat er is |
| [`RTE_NAME`](../customization/server.html#env_RTE_NAME) | De naam van zijn runner. Niet ingesteld: zijn node-id, `rte-<hostname>-<port>`, dat met de container verandert |
| [`RTE_TOKEN`](../customization/server.html#env_RTE_TOKEN) | Zijn eigen token, minstens 16 tekens. Bewaar het: de runner meldt zich er vanaf nu mee aan |
| [`RTE_JOIN_TOKEN`](../customization/server.html#env_RTE_JOIN_TOKEN) | Optioneel: een jointoken, alleen gebruikt zolang zijn runner nog niet bestaat of op goedkeuring wacht |

Een runner ouder dan 7.8.0 leest `APP_URL` in plaats van `CONTROLLER_URL`, en `APP_TLS_VERIFY` in plaats van `CONTROLLER_TLS_VERIFY`.

Voeg deze toe als het netwerk ze nodig heeft:

| Variabele | Wanneer |
|---|---|
| `HTTPS_PROXY`, `NO_PROXY` | De runner bereikt de controller via een proxy: `HTTPS_PROXY=http://proxy.dc2.example.com:3128`. Een host die in `NO_PROXY` staat (kommagescheiden, `.example.com` voor een domein) wordt rechtstreeks gebeld |
| `NODE_EXTRA_CA_CERTS` | Het certificaat van de controller komt van een private CA: zet het certificaat van de CA in `/opt/af-rte/data/certificates/ca.pem` en stel `NODE_EXTRA_CA_CERTS=/app/dist/persistent/certificates/ca.pem` in |
| [`CONTROLLER_TLS_VERIFY`](../customization/server.html#env_CONTROLLER_TLS_VERIFY) | `0` accepteert elk certificaat van de controller, ook een zelfondertekend. Alleen binnen één vertrouwd netwerk: gebruik liever `NODE_EXTRA_CA_CERTS` |
| [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | `transfer` (standaard) krijgt de playbooks en inventories met elke job mee. Laat het zo, tenzij je ze zelf op de runner koppelt (`local`) |

De andere instellingen die een Node-runner leest, staan op [De Node-runner](run.html#settings). `RTE_MAX_JOBS`, `RTE_CACHE_MB`, `RTE_FILES` en
`RTE_DRAIN_SECONDS` kunnen later ook op zijn runnerpagina worden ingesteld, wat voorgaat op de variabele (zie
[Het tabblad Instellingen](../runners/runner-page.html#the-settings-tab)).

---

## 6. Hem starten

Een compose-bestand houdt de hele definitie op één plek, naast de instellingen. Zet de image van stap 4 in `image:`:

```bash
sudo tee /opt/af-rte/compose.yml >/dev/null <<'EOF'
services:
  rte:
    image: ghcr.io/ansibleforms/ansibleforms-rte-full:7   # or af-rte-dc2, the image you built
    container_name: af_rte_dc2
    restart: unless-stopped
    # the running playbooks get RTE_DRAIN_SECONDS (25) to finish when the container stops
    stop_grace_period: 40s
    env_file: rte.env
    # the probes, on this host only : nothing connects to an outbound runner
    ports:
      - "127.0.0.1:8000:8000"
    healthcheck:
      test: ["CMD", "node", "./healthcheck.js"]
      interval: 10s
      timeout: 5s
      retries: 30
      start_period: 30s
    volumes:
      - ./data:/app/dist/persistent
      - ./data/ssh:/home/node/.ssh
      - ./data/git/.gitconfig:/home/node/.gitconfig
      - ./data/ansible/ansible.cfg:/etc/ansible/ansible.cfg
      - ./data/ansible/roles:/etc/ansible/roles
      - ./data/ansible/collections:/etc/ansible/collections
EOF
cd /opt/af-rte && docker compose up -d
```

Docker start hem na een herstart van de host opnieuw (`unless-stopped`). Podman heeft geen daemon die dat doet: schakel `podman-restart.service` in
(`sudo systemctl enable --now podman-restart`), of draai de container als systemd-service met een Quadlet-bestand. Voeg op een host met SELinux
in enforcing-modus `:Z` toe aan elk volume (`./data:/app/dist/persistent:Z`).

Zonder compose, dezelfde container in één opdracht:

```bash
docker run -d --name af_rte_dc2 --restart unless-stopped --stop-timeout 40 \
  --env-file /opt/af-rte/rte.env -p 127.0.0.1:8000:8000 \
  -v /opt/af-rte/data:/app/dist/persistent \
  -v /opt/af-rte/data/ssh:/home/node/.ssh \
  -v /opt/af-rte/data/git/.gitconfig:/home/node/.gitconfig \
  -v /opt/af-rte/data/ansible/ansible.cfg:/etc/ansible/ansible.cfg \
  -v /opt/af-rte/data/ansible/roles:/etc/ansible/roles \
  -v /opt/af-rte/data/ansible/collections:/etc/ansible/collections \
  ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

---

## 7. Controleren op de host

```bash
docker ps --filter name=af_rte_dc2        # STATUS ends in (healthy): the process listens
docker logs -f af_rte_dc2                 # Ctrl+C to stop following
curl -s http://127.0.0.1:8000/ready       # {"status":"ready"} once the socket to the controller is open
```

Het log toont hoe de runner start, de controller belt en verbinding maakt:

```
Runner 'rte-dc2' 7.3.0 (outbound, files transfer) listening on http port 8000, token fingerprint abcd-ef12
Runner 'rte-dc2': dialing the controller at wss://forms.example.com/api/v2/rte/socket
Runner 'rte-dc2': connected to the controller (node af-app1-8000)
```

Zonder jointoken zegt nog een regel dat hij wacht:
`Runner 'rte-dc2': waiting for an admin to approve it under Connections > Runners (fingerprint abcd-ef12)`. Noteer de vingerafdruk.

`/ready` antwoordt `503` met `not connected to the controller` totdat de socket open is. De healthcheck zegt alleen dat het proces luistert.

---

## 8. Hem goedkeuren

Zonder jointoken heeft de runner gevraagd om lid te worden: **Verbindingen > Runners** toont een oranje melding boven de lijst,
**1 Runner wacht op goedkeuring**. Open die, controleer dat de **Vingerafdruk** die uit het log van de runner is en dat **Modus**
Uitgaand zegt, en klik dan op **Goedkeuren** (zie [Een runner goedkeuren](../runners/list.html#approving-a-runner)). Alleen een admin keurt goed. Een aanvraag
die niemand binnen 24 uur afhandelt, wordt verwijderd, en de runner vraagt het opnieuw wanneer hij de controller de volgende keer belt.

Met een jointoken wordt de runner meteen goedgekeurd en noemt de beschrijving het jointoken. In beide gevallen bewaart de controller het token van de runner
in een nieuwe AnsibleForms-referentie, `rte-dc2-rte`, en meldt de runner zich vanaf dan aan met zijn eigen `RTE_TOKEN`: `RTE_JOIN_TOKEN` wordt niet meer
gebruikt, en je kunt het uit `rte.env` verwijderen.

---

## 9. Controleren in AnsibleForms

1. **Verbindingen > Runners** toont de runner `rte-dc2`, type AnsibleForms. Zet **Kolommen > Verbinding** aan om **Verbonden** in de lijst te zien
2. Open hem. Het tabblad **Instellingen** toont **Modus** Uitgaand en de badge **Verbinding** **Verbonden**; bij aanwijzen noemt die de controller-node die
   de socket vasthoudt, de release van de runner en hoeveel van zijn jobs draaien
3. Klik op **Verbinding testen**: dat zegt **Runner connection is OK**. Het roept niets aan: het leest welke controller-node de socket van de runner vasthoudt
   (`runner_leases`) en controleert het contract dat de runner sprak toen hij verbinding maakte
4. Geef hem een beschrijving, zoals *Datacenter 2*
5. Laat **Standaard** aan bij de runner van datacenter 1, tenzij elk playbookformulier zonder `runner:` in datacenter 2 moet draaien

De pagina **Status** toont de nieuwe runner met zijn versie, naast de andere.

---

## 10. Een eerste job

Bewijs het hele pad met een playbook dat niets wijzigt. Voeg in de playbooks van de controller (de playbookmap of -repository, zoals in
datacenter 1) `ping-dc2.yaml` toe:

```yaml
- name: Reach the hosts of datacenter 2
  hosts: all
  gather_facts: false
  tasks:
    - name: Ping
      ansible.builtin.ping:
```

Voeg daarna in de designer een formulier toe dat de nieuwe runner noemt:

```yaml
name: Ping datacenter 2
type: ansible
playbook: ping-dc2.yaml
runner: rte-dc2
inventory: <an inventory with the hosts of datacenter 2>
roles:
  - admin
categories:
  - Default
fields: []
```

Start het. De controller stuurt de playbookmap en de inventory met de job mee, en de runner bewaart ze op hun hash, zodat een ongewijzigde
map nooit twee keer wordt verstuurd. De uitvoer begint met `Running on runner rte-dc2 (outbound)`, toont `pong` voor elke host, en de job
eindigt met succes. Een map die groter is dan [`RTE_FILES_MAX_MB`](../customization/server.html#env_RTE_FILES_MAX_MB) (standaard 512) wordt niet
verstuurd: de job mislukt en zegt dat.

---

## 11. De formulieren ernaartoe sturen

Een formulier draait op de runner die het noemt, dus voeg dezelfde regel toe aan elk formulier voor datacenter 2:

```yaml
runner: rte-dc2
```

Zie [Runners](../runners.html) voor de standaardrunner en de andere typen runners.

---

## Als er iets misgaat

De runner schrijft naar `docker logs` vanaf `notice`. Een verbinding die mislukt voordat de socket opengaat (een DNS-naam, een geweigerde poort, een
certificaat) verschijnt alleen als `Runner: dialing the controller again in <n> seconds`, op `info`: stel
[`LOG_CONSOLE_LEVEL=debug`](../customization/logging.html#env_LOG_CONSOLE_LEVEL) in `rte.env` in en herstart hem om
`Runner: socket to wss://...: <the error>` te zien.

| Wat je ziet | Waar | Wat te doen |
|---|---|---|
| `runner: set RTE_TOKEN (at least 16 characters) ; refusing to start` | `docker logs` | `RTE_TOKEN` ontbreekt of is te kort in `rte.env` |
| `runner: RTE_MODE=outbound needs CONTROLLER_URL, the controller's address (https://forms.example.com) ; refusing to start` | `docker logs` | Stel `CONTROLLER_URL` in `rte.env` in |
| `runner: CONTROLLER_URL must be an http or https address, not ... ; refusing to start` | `docker logs` | `CONTROLLER_URL` begint met `https://` (of `http://`) |
| `[DEPRECATED] This runner runs in database mode (RTE_MODE is not set)` | `docker logs` | `RTE_MODE=outbound` ontbreekt in `rte.env` |
| Geen regel `connected to the controller`, `/ready` blijft `503` | `docker logs`, `/ready` | Het netwerk van stap 2: `curl` de controller vanaf deze host, de proxy (`HTTPS_PROXY`, `NO_PROXY`), het certificaat van de controller (`NODE_EXTRA_CA_CERTS`, stap 5). Stel `LOG_CONSOLE_LEVEL=debug` in om de fout te zien |
| `no runner socket at this address (HTTP 404 ...)`, of `the runner refused the socket` met een andere status dan 401, 403 en 409 | `docker logs` | Een reverse proxy geeft de WebSocket op `/api/v2/rte/socket` niet door, of `CONTROLLER_URL` mist het basispad van de controller |
| `the controller refused this runner's token (HTTP 401: the token of runner 'rte-dc2' is not the one stored for its runner: check its RTE_TOKEN)` | `docker logs` | Er bestaat een runner `rte-dc2` met een ander token. Geef de runner dat token (het wachtwoord van de referentie van de runner), of verwijder de runner zodat hij vraagt om lid te worden |
| `the controller refused this runner's token (HTTP 401: the join token (RTE_JOIN_TOKEN) is unknown, revoked, expired or used up)` | `docker logs` | Maak een nieuw jointoken, of verwijder `RTE_JOIN_TOKEN` en keur de runner goed (stap 8) |
| `the controller refused this runner (HTTP 409: runner 'rte-dc2' exists and is approved: a join token cannot give it a new token ...)` | `docker logs` | De runner is opnieuw geïnstalleerd met een nieuw token: gebruik het token van de referentie van zijn runner, of laat een admin het wijzigen |
| `the controller refused this runner (401): dialing again in 10 minutes, or restart it once an admin acted` | `docker logs` | Volgt op een weigering. Los de oorzaak op, en doe dan `docker restart af_rte_dc2` in plaats van te wachten |
| `waiting for an admin to approve it under Connections > Runners` | `docker logs` | Keur hem goed (stap 8). Hij is verbonden, maar krijgt tot dan geen job |
| `the controller speaks another contract (an upgrade in progress?): dialing again in 60 seconds` | `docker logs` | De controller en de runner draaien releases van een ander [contract](images.html#the-contract): werk de runner bij naar de release van de controller (zie Bijwerken) |
| **Niet verbonden**, of **Verbinding testen** zegt *the runner 'rte-dc2' (outbound) is not connected: it has not dialed the controller* | De controller | Geen enkele controller-node houdt zijn socket vast: de runner is gestopt, of kan de controller niet bereiken. Lees zijn `docker logs` |
| Een job wacht, en mislukt dan met *no controller node holds a socket to runner 'rte-dc2' and it took no job for 60 minutes (RTE_QUEUE_MINUTES): is it connected?* | De uitvoer van de job | De runner was niet verbonden terwijl de job wachtte |
| `Permission denied` op de ssh-sleutel | De uitvoer van de job | De bestanden van `data/` moeten bij uid 1000 horen (stap 3) |
| `UNREACHABLE` voor de beheerde hosts | De uitvoer van de job | ssh vanaf deze host: de sleutel, `known_hosts`, en de firewall naar de hosts |

Aan de kant van de controller verschijnt een geweigerde runner in het log van de controller als `Refused a runner socket from <address>: <why>`.

---

## Bijwerken

Als de controller naar een nieuwe release gaat, volg die dan ook op deze host. Een runner met hetzelfde contract blijft in de tussentijd werken; als een release
het contract wijzigt, zeggen de release notes dat (zie [Het contract](images.html#the-contract)). Met `:7` in `compose.yml`, of in de
`FROM` van je Dockerfile:

```bash
cd /opt/af-rte
docker compose pull                 # option A; for option B: docker build --pull -t af-rte-dc2 build
docker compose up -d
docker image prune -f               # removes the image it no longer uses
```

Werk hem bij als er geen playbook op draait: een stop wacht `RTE_DRAIN_SECONDS` (25) op de lopende playbooks, en de playbooks die dan nog draaien,
eindigen als verlaten. Wat ze vóór de stop hebben afgedrukt, wordt in de spool bewaard en verstuurd zodra de runner terug is. Doe offline eerst `docker load`
met de nieuwe image (stap 4) vóór `docker compose up -d`.

---

## Terugdraaien

```bash
cd /opt/af-rte && docker compose down     # or: docker rm -f af_rte_dc2
```

De socket sluit, en de runner toont meteen **Niet verbonden**: geen enkele controller-node houdt zijn socket nog vast (`runner_leases`). Een host
die verdwijnt zonder hem te sluiten, toont binnen ongeveer een minuut **Niet verbonden**, zodra de controller-node niets meer op de socket hoort. De
runner blijft: een runner die via een socket lid is geworden, wordt nooit vanzelf verwijderd. Verwijder hem onder **Verbindingen > Runners**, en zijn
referentie `rte-dc2-rte` onder **Verbindingen > Inloggegevens**. Verwijder eerst de regel `runner:` uit de formulieren die hem noemden: tot
dan wachten hun jobs op de runner, tot `RTE_QUEUE_MINUTES`, en mislukken ze.

---

## Meer capaciteit in datacenter 2

Herhaal stap 1 tot en met 9 op meer hosts van datacenter 2, elk met een eigen `RTE_NAME` en `RTE_TOKEN`, zoals `rte-dc2-b`: elk wordt lid als
eigen runner en neemt tot [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) playbooks. Een formulier kiest er een met
`runner:`. Twee runners met dezelfde `RTE_NAME` delen het werk niet: de tweede neemt de socket van de eerste over (zie
[Meerdere runners](several.html#several-runners)).

---

## Een runner in databasemodus

Vóór 7.3.0 zette dit runbook een runner in databasemodus op: die bevatte de referenties van de database (`DB_*`, `ENCRYPTION_SECRET`), maakte via poort `3306`
verbinding met de database van datacenter 1, en de controller riep hem aan op zijn poort `8000`. Die modus is sinds 7.3.0 verouderd en wordt
in 8.0.0 verwijderd. Om zo'n runner naar uitgaand te verplaatsen zonder nieuw item, stel je `RTE_MODE=outbound`, `CONTROLLER_URL` en `RTE_NAME` (de naam van
zijn runner) erop in, behoud je zijn `RTE_TOKEN`, en verwijder je `DB_*`, `ENCRYPTION_SECRET` en `RTE_REGISTER`: zie
[Database (verouderd)](modes.html#database-deprecated). Sluit daarna poort `8000` en de databasepoort die hij niet meer nodig heeft.
