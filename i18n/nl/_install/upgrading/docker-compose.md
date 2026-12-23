---
layout: default
title: "Docker Compose"
parent: "Upgraden"
nav_order: 2
translated_from: a778c3123754252b255d7b41f57b89e90c7de4b2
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
* **Lees de [changelog](../changelog)** voor de releases tussen je versie en de nieuwe.
* **Ga je naar een nieuwe hoofdversie?** Volg eerst [Upgraden naar v7](../upgrade-7.html).
* **Kom je van 6.5?** Het 6.x-project, op de branch `release/6.x`, heeft geen container `rte`. Werk je kopie van het project bij naar de branch `main`, en behoud daarbij je `.env`-instellingen en je map `data`, zodat `docker-compose.yml` de service `rte` heeft. Dat compose-bestand zet `CONFIG_SEED_PATH`, en een 6.x-map `data` heeft geen `seed.yaml`: kopieer `data/seed.yaml` uit de repository, en voeg `RTE_TOKEN` (minstens 16 tekens) toe aan je `.env`, zoals de `.env` van de repository het heeft. Zonder die twee weigert de app te starten. De images van 7 draaien als uid 1000 in plaats van root: maak die gebruiker één keer eigenaar van de map `data`, en laat de MySQL- bestanden aan MySQL, met `sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +`. De map `data/ssh` wordt nu gekoppeld op `/home/node/.ssh` in plaats van `/root/.ssh`.
* **Kom je van 7.6 of ouder, 6.5 inbegrepen?** De MySQL van het project gaat van 8.4 naar 9.7: zie [Van 7.6 naar 7.7](#from-76-to-77) voordat je de nieuwe `docker-compose.yml` overneemt.
* **Kom je van 7.2?** Werk `docker-compose.yml` en `data/seed.yaml` samen bij: zie eerst [Van 7.2 naar 7.3](#from-72-to-73).
* **Kom je van 7.8?** De runner voert elke job uit in een eigen container: zie [Van 7.8 naar 7.9](#from-78-to-79).
* **Kom je van 7.9, 7.10 of 7.11?** Neem de nieuwe `docker-compose.yml` over: vanaf 7.12.0 mogen de jobs in `data/ansible/roles` en `data/ansible/collections` schrijven, wat het voorbeeldplaybook dat uit Galaxy installeert nodig heeft.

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

In AnsibleForms toont **Help → Over** de versie die draait, en **Instellingen → Status** de gezondheid van de database, het schema en de andere systemen waarvan AnsibleForms afhankelijk is.

---

## Terugdraaien

Om terug te gaan naar de release die je eerder draaide, de versie die **Help → Over** vóór de upgrade toonde, pin je de exacte tag daarvan in `docker-compose.yml`, op het image van AnsibleForms, het image van de runner en `RTE_IMAGE`, in plaats van `7`, en voer je stap 2 opnieuw uit. Als die release niet start op de geüpgradede database, herstel je de back-up die je onder **Instellingen → Back-ups** hebt gemaakt. Zet de tags terug op `7` om weer updates te ontvangen.

**VIDEO**: [AnsibleForms upgraden](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
