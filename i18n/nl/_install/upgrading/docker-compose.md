---
layout: default
title: "Docker Compose"
parent: "Upgraden"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Upgrade een installatie die met het docker-compose-project is gemaakt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Het docker-compose-project draait drie containers: MySQL (`mysqldb`), AnsibleForms (`app`) en de [runner](../rte/runner/) die de playbooks uitvoert (`rte`) en elke job in een eigen container start. AnsibleForms, de runner en het image van de jobs (`RTE_IMAGE`) gebruiken de image-tag `7`, die altijd naar de nieuwste 7.x-release wijst. Een upgrade haalt de images opnieuw op en maakt de containers waarvan het image is veranderd opnieuw aan. Alles wat bewaard moet blijven, staat in de map `data` en blijft behouden.

---

## Voordat je upgradet

Bereid de upgrade zo voor dat je terug kunt als er iets misgaat:

* **Maak een back-up** onder **Instellingen → Back-ups**. De nieuwe release upgradet het databaseschema bij de eerste start.
* **Bewaar een kopie van `docker-compose.yml`, `.env` en `data/seed.yaml`**, buiten de map van het project: je hebt ze nodig om [terug te draaien](#roll-back).
* **Lees de [changelog](../changelog)** voor de releases tussen je versie en de nieuwe.
* **Ga je naar een nieuwe hoofdversie?** Volg eerst [Upgraden naar v7](../upgrade-7.html).
* **Kom je van 6.5?** Het project krijgt een runner, nieuwe instellingen en een andere gebruiker voor zijn bestanden: zie eerst [Van 6.5 naar 7](#from-65-to-7).
* **Kom je van 7.6 of ouder, 6.5 inbegrepen?** De MySQL van het project gaat van 8.4 naar 9.7: zie [Van 7.6 naar 7.7](#from-76-to-77) voordat je de nieuwe `docker-compose.yml` overneemt.
* **Kom je van 7.2?** Werk `docker-compose.yml` en `data/seed.yaml` samen bij: zie eerst [Van 7.2 naar 7.3](#from-72-to-73).
* **Kom je van 7.8 of ouder?** De runner voert elke job uit in een eigen container: zie [Van 7.8 naar 7.9](#from-78-to-79).
* **Kom je van 7.9, 7.10 of 7.11?** Neem de nieuwe `docker-compose.yml` over: vanaf 7.12.0 mogen de jobs in `data/ansible/roles` en `data/ansible/collections` schrijven, wat het voorbeeldplaybook dat uit Galaxy installeert nodig heeft.

---

## Van 6.5 naar 7

Het 6.x-project, op de branch `release/6.x`, heeft geen runner, draait als root en maakt als root verbinding met MySQL. Doe deze stappen één keer, in de map van het project, voordat je 7 start:

1. Doe stap 1 tot en met 3 van [Van 7.6 naar 7.7](#from-76-to-77), terwijl MySQL nog 8.4 draait
2. Neem `docker-compose.yml` en `data/seed.yaml` over van de branch `main` van de repository, en houd je `.env` en je map `data`. De seed declareert de runner; zonder de seed weigert de app te starten
3. Wijzig in `.env` `HOME_DIR=/root` in `HOME_DIR=/home/node`. De containers koppelen `data/ssh` en `data/git` daar; met de oude waarde maakt AnsibleForms een nieuwe SSH-sleutel, en je servers en repository's weigeren die
4. Voeg de instellingen die 7 nodig heeft toe aan `.env`: het rootwachtwoord van MySQL (dat in `MYSQLDB_PASSWORD` staat als `MYSQLDB_USER` `root` is), een token van minstens 16 tekens, en de engine van de runner:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. De images van 7 draaien als uid 1000 in plaats van root. Maak de mappen die 7 toevoegt, en maak die gebruiker daarna eigenaar van alles in `data` behalve de MySQL-bestanden:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Pull en start daarna zoals hieronder. De eerste start verplaatst de AWX-verbindingen naar **Verbindingen → Runners**, de mailinstellingen naar een mailkanaal, en de rollen, categorieën en constanten van `config.yaml` naar eigen mappen. Een admin die nog het standaardwachtwoord heeft, kiest bij de volgende aanmelding een nieuw.

---

## Van 7.2 naar 7.3

Tot en met 7.2.0 kreeg de service `rte`, toen de Node-runner, de instellingen van de database, en zijn runner, gedeclareerd in `data/seed.yaml`, draaide in databasemodus, verouderd in 7.3.0 en verwijderd in 8.0.0. Sinds 7.3.0 maakt de app verbinding met de runner op `http://rte:8000` en houdt één WebSocket open (`RTE_MODE=inbound`, zie [Modi](../rte/modes.html)), en bevat de runner geen database-instellingen. Neem beide bestanden uit de branch `main` van de repository, en behoud je `.env`:

| Bestand | Wat er verandert |
|---|---|
| `docker-compose.yml` | De service `rte` leest `.env` niet meer: hij krijgt `RTE_MODE=inbound`, `RTE_TOKEN` en `RTE_FILES=local`, en geen `DB_*` |
| `data/seed.yaml` | Een AnsibleForms-referentie `rte`, met `url: http://rte:8000` en `password: ${RTE_TOKEN}`, en de runner `rte` met `rte_mode: inbound` en `credential: rte` |

Wijzig beide. Met alleen het nieuwe compose-bestand houdt de seed de runner `rte` in databasemodus: de app roept de runner aan als een runner van 7.2, waarop de nieuwe runner niet antwoordt, en er draait geen enkel playbook. Een seed die je zelf hebt gewijzigd, heeft dezelfde referentie en `rte_mode` nodig.

Een runner die de seed heeft gemaakt, blijft beheerd en alleen-lezen onder **Verbindingen → Runners**, ook nadat je `CONFIG_SEED_PATH` verwijdert: alleen een seed die wordt toegepast, geeft een runner vrij die hij niet meer declareert. Houd de seed dus en zet `rte_mode` daar, in plaats van `CONFIG_SEED_PATH` te verwijderen om de runner met de hand te wijzigen.

Het [installatieprogramma](../installation/installer.html#upgrade) doet dit zelf: de upgrade vervangt `docker-compose.yml`, en `data/seed.yaml` als dat een seed is die de repository meeleverde, ongewijzigd. Een met de hand gewijzigde seed blijft staan, en de nieuwe wordt ernaast opgeslagen.

---

## Van 7.6 naar 7.7

Vanaf 7.7.0 draait de `docker-compose.yml` van het project MySQL 9.7, de LTS-release na 8.4. MySQL upgradet zijn bestanden ter plaatse bij de eerste start, zodra je deze stappen hebt gedaan terwijl het nog 8.4 draait:

1. Maak een back-up van de database, zoals vóór elke upgrade
2. Zoek de gebruikers op die zich nog aanmelden met `mysql_native_password`, dat MySQL 9 niet meer heeft, en zet elk van hen met zijn eigen wachtwoord over naar `caching_sha2_password`:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Verwijder de regel `mysql_native_password=ON` uit `data/mysql/my.cnf`: MySQL 9 weigert ermee te starten
4. Neem de nieuwe `docker-compose.yml` over, en pull en start daarna zoals hieronder

Het [installatieprogramma](../installation/installer.html#upgrade) doet deze stappen zelf, voor root en de gebruiker van de app.

---

## Van 7.8 naar 7.9

Vanaf 7.9.0 is de service `rte` de [AnsibleForms-runner](../rte/runner/), in plaats van de Node-runner: hij start elke job in een eigen container, vanuit `RTE_IMAGE`, via de socket van de engine. Neem `docker-compose.yml` over van de branch `main` van de repository en houd je `.env`:

* Voeg `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` en `RTE_USER` toe aan je `.env`, zoals de `.env` van de repository ze heeft
* Zet `ENGINE_SOCKET_GID` op de groep van de socket van de engine op je host, niet op de `0` van de repository. Met de verkeerde groep mislukt elke job met `permission denied` op `/run/engine.sock`. Een runner van 7.14.0 of later wordt dan als unhealthy getoond, en zijn log noemt de in te stellen groep; een oudere ziet er gezond uit:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Maak de mappen die de jobs koppelen voordat de eerste job draait. Docker maakt een ontbrekende map aan als root, en dan mislukken uploads, variabelenbestanden en `pip install` met `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Een job ziet zijn playbooks en deze uit `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` en `uploads`
* Andere bestanden uit `data` die een playbook leest, horen in zijn repository of in [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

De [installer](../installation/installer.html#upgrade) schrijft het nieuwe compose-bestand en voegt die instellingen zelf aan `.env` toe. Jobs lezen `vars` en `uploads` maar kunnen ze niet wijzigen, en een bestand uit `data` dat je playbooks buiten die mappen lezen, heeft nog steeds zijn repository of `RTE_JOB_MOUNTS` nodig.

---

## 1. Haal de nieuwe images op

Download de nieuwste images van de tags in `docker-compose.yml`:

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

## 2. Maak de containers opnieuw aan

Start het project opnieuw; de containers waarvan het image is veranderd, worden opnieuw aangemaakt:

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

MySQL upgradet zijn bestanden wanneer zijn versie verandert, wat op een trage schijf minuten kan duren. Eindigt het commando ondertussen met `container af_db is unhealthy`, volg dan `sudo docker compose logs -f mysqldb` tot het `ready for connections` is, en voer het commando opnieuw uit.

---

## 3. Controleer de upgrade

Volg het log van AnsibleForms terwijl het start. De eerste start van een nieuwe release upgradet het databaseschema, en de app maakt verbinding met de runner zodra ze draait:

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

In AnsibleForms toont **Help → Over** de versie die draait, en **Observability → Overzicht → Status** de gezondheid van de database, het schema en de andere systemen waarvan AnsibleForms afhankelijk is.

---

## Terugdraaien

Teruggaan naar **7.11.0 of nieuwer** vraagt alleen de oude tags: pin de versie die je eerder draaide, die **Help → Over** toonde, op het image van AnsibleForms, het image van de runner en `RTE_IMAGE` in `docker-compose.yml`, in plaats van `7`, en voer stap 2 opnieuw uit. Zet de tags terug op `7` om weer updates te ontvangen.

Een **oudere release** heeft ook haar bestanden en de back-up terug nodig (zie [Terug naar een oudere release](index.html#going-back-to-an-older-release)):

1. Zoek de back-up die vóór de upgrade is gemaakt. Die welke AnsibleForms zelf heeft gemaakt, heeft als beschrijving *Before the upgrade to* en de nieuwe versie:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Stop de app en de runner, en laat MySQL draaien:

   ```bash
   sudo docker compose stop app rte
   ```

3. Maak de database leeg en laad de back-up, met `<folder>` als de map van de back-up:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Zet de configuratie en formulieren ervan terug, en verwijder de map `roles` die 7.11.0 heeft toegevoegd (onder 7.9.0 ook `categories` en `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Zet de `docker-compose.yml`, `.env` en `data/seed.yaml` terug die je hebt bewaard (de repository heeft ze vanaf 7.3.0 ook onder de tag `v<version>`), en pin de oude versie in plaats van de tag van de hoofdversie. Als de upgrade MySQL naar 9.7 heeft gebracht, wijzig dan het MySQL-image van het oude bestand in `mysql:9.7`: 8.4 start niet op de geüpgradede bestanden
6. Start het project. `--remove-orphans` verwijdert de container van de runner als het oude bestand er geen heeft, zoals bij 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

Van 7.8.0 tot en met 7.10.x kun je behouden wat na de upgrade is opgeslagen: sla stap 3 over. De rollen, categorieën en constanten zijn dan die van de back-up. Het image van de runner heeft geen release vóór 7.8.0: een oudere `docker-compose.yml` draait zijn service `rte` vanuit `ansibleforms-rte-full`.

**VIDEO**: [AnsibleForms upgraden](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
