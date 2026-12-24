---
layout: default
title: "Docker"
parent: "Upgraden"
nav_order: 3
translated_from: 818b572b53244295c3cf35136650eae86f5f003d
---

# Docker
{: .no_toc }

Upgrade een losse container, zonder docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Een losse installatie upgrade je door de containers te vervangen: haal de nieuwe images op, verwijder de oude containers en start nieuwe met dezelfde `run`-commando's. Sinds versie 7 zijn het er twee, altijd op dezelfde release: AnsibleForms en de [runner](../rte/runner/docker.html) die de playbooks uitvoert, elke job in een eigen container. Je bestanden staan in de gekoppelde map `/app/dist/persistent` en je gegevens in MySQL, dus beide blijven behouden.

---

## Voordat je upgradet

Bereid de upgrade zo voor dat je terug kunt als er iets misgaat:

* **Maak een back-up** onder **Instellingen → Back-ups**. De nieuwe release upgradet het databaseschema bij de eerste start.
* **Lees de [changelog](../changelog)** voor de releases tussen je versie en de nieuwe.
* **Ga je naar een nieuwe hoofdversie?** Volg eerst [Upgraden naar v7](../upgrade-7.html).
* **Kom je van 6.5?** De images van 7 draaien als uid 1000 in plaats van root: maak die gebruiker één keer eigenaar van de mappen die je koppelt, bijvoorbeeld `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh`.
* **Kom je van 7.2?** De runner krijgt een eigen bestand en de app maakt verbinding met hem: zie eerst [Van 7.2 naar 7.3](#from-72-to-73).
* **Draai je de Node-runner?** Een container `rte` van `ansibleforms-rte-full` stapt in [stap 2](#2-replace-the-containers) over op de AnsibleForms-runner.

---

## Van 7.2 naar 7.3

Tot en met 7.2.0 las de Node-runner het omgevingsbestand van de app, met de instellingen van de database, en voegde hij zichzelf toe als runner vanuit `RTE_URL`. Dat is databasemodus, verouderd in 7.3.0 en verwijderd in 8.0.0. Sinds 7.3.0 maakt de app verbinding met de runner en houdt één WebSocket open (`RTE_MODE=inbound`, zie [Modi](../rte/modes.html)), en bevat de runner geen database-instellingen. Eén keer, vóór stap 2:

1. Maak `/srv/apps/ansibleforms/rte.env` aan zoals de [installatie](../installation/docker.html#prepare-the-folders) dat doet, met `RTE_MODE=inbound`, hetzelfde `RTE_TOKEN`, `RTE_FILES=local`, `PORT=8000`, `HTTPS=0`, `RTE_IMAGE` en `RTE_JOB_MOUNTS`. Geen `DB_*`, geen `ENCRYPTION_SECRET`, geen `RTE_URL`
2. Declareer de runner in die modus. Voeg ofwel de [config seed](../seed/) van de installatie toe, `persistent/seed.yaml` met de AnsibleForms-referentie (`url: http://rte:8000`, `password: ${RTE_TOKEN}`) en de runner `rte` (`rte_mode: inbound`), en voeg `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` toe aan het omgevingsbestand van de app. Of voeg, zonder seed, `CONTROLLER_URL` (het adres van de app) en `RTE_URL=http://rte:8000` toe aan `rte.env` voor de eerste start van de runner, en zet `RTE_NAME` op de naam die hij onder **Verbindingen → Runners** heeft: de runner meldt zich aan met zijn token, en AnsibleForms zet hem zelf over naar de nieuwe modus (zie [Modi](../rte/modes.html#database-deprecated))

Met de seed bevat het omgevingsbestand van de app ook `RTE_TOKEN`, hetzelfde token, omdat de seed het daaruit leest.

---

## 1. Haal de nieuwe images op

Download de nieuwste images van de tag die je draait: AnsibleForms, de runner, en de uitvoeringsomgeving waarin zijn jobs draaien (`RTE_IMAGE`). De runner haalt die alleen op als de host haar niet heeft, dus haal haar hier opnieuw op:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. Vervang de containers

Verwijder de oude containers en start nieuwe met de `run`-commando's van de [installatie](../installation/docker.html). De app leest de databaseverbinding uit zijn omgevingsbestand, met de databasegebruiker van AnsibleForms (niet root). De runner leest zijn eigen `rte.env`, zonder de instellingen van de database, koppelt de socket van de engine om de containers van de jobs te starten, en de app maakt verbinding met hem over een netwerk dat beide containers delen:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

Een container `rte` die vanuit `ansibleforms-rte-full:7` is gestart, zoals deze pagina vroeger liet zien, is de [Node-runner](../rte/run.html), verouderd en verwijderd in 8.0. Om hem naar de AnsibleForms-runner over te zetten, voeg je `RTE_IMAGE` en `RTE_JOB_MOUNTS` toe aan `rte.env` zoals de [installatie](../installation/docker.html#prepare-the-folders) laat zien, en start je hem met het commando hierboven. Om de Node-runner tot dan te houden, start je hem zoals voorheen vanuit `ansibleforms-rte-full:7`, zonder de socket, met `--stop-timeout 30` zodat zijn playbooks bij een stop kunnen eindigen.

Kom je van 6.5, dan is er nog geen runnercontainer: de commando's `stop` en `rm` vinden alleen de app. Maak het gedeelde netwerk één keer aan met `docker network create ansibleforms` (of `podman network create ansibleforms`). Zet, zoals de [installatie](../installation/docker.html#prepare-the-folders) doet, de databaseverbinding, `ENCRYPTION_SECRET`, een `RTE_TOKEN` van minstens 16 tekens en `CONFIG_SEED_PATH` in het omgevingsbestand van de app, en maak `rte.env` en de config seed aan. Gebruik je eigen mappen waar je 6.5-installatie andere koppelde. De seed voegt de runner onder **Verbindingen → Runners** toe als de standaardrunner `rte`; zie [Upgraden naar v7](../upgrade-7.html#playbooks-run-on-a-runner).

---

## 3. Controleer de upgrade

Volg het log van AnsibleForms terwijl het start. De eerste start van een nieuwe release upgradet het databaseschema:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

De runner schrijft een eigen log, dat `docker logs rte` toont. In AnsibleForms toont **Help → Over** de versie die draait, en **Observability → Overzicht → Status** de gezondheid van de database, het schema en de andere systemen waarvan AnsibleForms afhankelijk is.

---

## Terugdraaien

Teruggaan naar **7.11.0 of nieuwer** vraagt alleen de oude tag: voer stap 2 opnieuw uit met de versie die je eerder draaide, die **Help → Over** toonde, in plaats van `7`, op het image van AnsibleForms, dat van de runner en dat van de jobs (`RTE_IMAGE`).

Een **oudere release** heeft ook de back-up nodig die vóór de upgrade is gemaakt (zie [Terug naar een oudere release](index.html#going-back-to-an-older-release)):

1. Stop en verwijder beide containers, zoals stap 2 doet
2. Maak de database leeg en laad de back-up, met `<folder>` als de map van de back-up en met de databasegebruiker van AnsibleForms:

   ```bash
   cd /srv/apps/ansibleforms/persistent
   mysql -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mysql -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

3. Zet de configuratie en formulieren ervan terug, en verwijder de map `roles` die 7.11.0 heeft toegevoegd (onder 7.9.0 ook `categories` en `constants`):

   ```bash
   sudo cp backups/<folder>/config.yaml config.yaml
   sudo cp -r backups/<folder>/forms/. forms/
   sudo rm -rf roles
   ```

4. Start de containers met de tag van de oude versie

Het image van de runner heeft geen release vóór 7.8.0: start voor een oudere de [Node-runner](../rte/run.html) vanuit `ansibleforms-rte-full` met dezelfde versie. 6.5 heeft geen runner en draait als root: start alleen de app, met de map `ssh` gekoppeld op `/root/.ssh`, en haal `CONFIG_SEED_PATH` uit haar omgevingsbestand, omdat 6.5 de seed van 7 weigert. Haal ook `ENCRYPTION_SECRET` eruit als je het met 7 hebt toegevoegd.
