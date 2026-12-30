---
layout: default
title: "Docker Compose"
parent: "Actualització"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Actualitza una instal·lació feta amb el projecte de docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

El projecte de docker-compose executa tres contenidors: MySQL (`mysqldb`), AnsibleForms (`app`) i el [runner](../rte/runner/) que executa els playbooks (`rte`), que inicia cada tasca en un contenidor propi. AnsibleForms, el runner i la imatge de les tasques (`RTE_IMAGE`) fan servir l'etiqueta d'imatge `7`, que sempre apunta a la versió 7.x més nova. Una actualització torna a baixar les imatges i torna a crear els contenidors amb una imatge que ha canviat. Tot el que ha de persistir es desa a la carpeta `data` i es conserva.

---

## Abans d'actualitzar

Prepara l'actualització de manera que puguis tornar enrere si alguna cosa va malament:

* **Fes una còpia de seguretat** a **Configuració → Còpies de seguretat**. La versió nova actualitza l'esquema de la base de dades en el primer inici.
* **Desa una còpia de `docker-compose.yml`, `.env` i `data/seed.yaml`**, fora de la carpeta del projecte: una [tornada enrere](#roll-back) els necessita.
* **Llegeix el [registre de canvis](../changelog)** de les versions entre la teva i la nova.
* **Passes a una versió major nova?** Segueix primer [Actualitzar a la v7](../upgrade-7.html).
* **Vens de la 6.5?** El projecte rep un runner, paràmetres nous i un altre usuari per als seus fitxers: consulta primer [De la 6.5 a la 7](#from-65-to-7).
* **Vens de la 7.6 o d'una anterior, inclosa la 6.5?** El MySQL del projecte passa de la 8.4 a la 9.7: consulta [De la 7.6 a la 7.7](#from-76-to-77) abans d'agafar el nou `docker-compose.yml`.
* **Vens de la 7.2?** Actualitza `docker-compose.yml` i `data/seed.yaml` alhora: consulta primer [De la 7.2 a la 7.3](#from-72-to-73).
* **Vens de la 7.8 o d'una anterior?** El runner executa cada tasca en un contenidor propi: consulta [De la 7.8 a la 7.9](#from-78-to-79).
* **Vens de la 7.9, la 7.10 o la 7.11?** Agafa el nou `docker-compose.yml`: des de la 7.12.0 les tasques poden escriure a `data/ansible/roles` i `data/ansible/collections`, cosa que necessita el playbook d'exemple que instal·la des de Galaxy.

---

## De la 6.5 a la 7

El projecte 6.x, a la seva branca `release/6.x`, no té runner, s'executa com a root i es connecta a MySQL com a root. Fes aquests passos una vegada, a la carpeta del projecte, abans d'iniciar la 7:

1. Fes els passos 1 a 3 de [De la 7.6 a la 7.7](#from-76-to-77), mentre MySQL encara executa la 8.4
2. Agafa `docker-compose.yml` i `data/seed.yaml` de la branca `main` del repositori, i conserva el teu `.env` i la teva carpeta `data`. El seed declara el runner; sense ell l'aplicació es nega a iniciar-se
3. Al `.env`, canvia `HOME_DIR=/root` per `HOME_DIR=/home/node`. Els contenidors hi munten `data/ssh` i `data/git`; amb el valor antic AnsibleForms crea una clau SSH nova, i els teus servidors i repositoris la rebutgen
4. Afegeix al `.env` els paràmetres que necessita la 7: la contrasenya de root de MySQL (la que conté `MYSQLDB_PASSWORD` quan `MYSQLDB_USER` és `root`), un token d'almenys 16 caràcters i el motor del runner:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. Les imatges de la 7 s'executen amb l'uid 1000 en lloc de root. Crea les carpetes que afegeix la 7, i després dona a aquest usuari tot `data` excepte els fitxers de MySQL:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Després baixa les imatges i inicia el projecte com s'explica a sota. El primer inici passa les connexions AWX a **Connexions → Runners**, la configuració del correu a un canal de correu, i els rols, les categories i les constants de `config.yaml` a carpetes pròpies. Un administrador que encara tingui la contrasenya predeterminada en tria una de nova en el pròxim inici de sessió.

---

## De la 7.2 a la 7.3

Fins a la 7.2.0 el servei `rte`, llavors el runner de Node, rebia la configuració de la base de dades i el seu runner, declarat a `data/seed.yaml`, s'executava en mode database, obsolet a la 7.3.0 i eliminat a la 8.0.0. Des de la 7.3.0 l'aplicació truca al runner a `http://rte:8000` i hi manté un WebSocket obert (`RTE_MODE=inbound`, consulta [Modes](../rte/modes.html)), i el runner no té cap configuració de la base de dades. Agafa tots dos fitxers de la branca `main` del repositori, conservant el teu `.env`:

| Fitxer | Què canvia |
|---|---|
| `docker-compose.yml` | El servei `rte` ja no llegeix `.env`: rep `RTE_MODE=inbound`, `RTE_TOKEN` i `RTE_FILES=local`, i cap `DB_*` |
| `data/seed.yaml` | Una credencial AnsibleForms `rte`, amb `url: http://rte:8000` i `password: ${RTE_TOKEN}`, i el runner `rte` amb `rte_mode: inbound` i `credential: rte` |

Canvia'ls tots dos. Amb només el fitxer compose nou, el seed manté el runner `rte` en mode database: l'aplicació crida el runner com si fos un de la 7.2, cosa que el runner nou no respon, i no s'executa cap playbook. Un seed que hagis canviat tu mateix necessita la mateixa credencial i el mateix `rte_mode`.

Un runner que ha creat el seed continua gestionat, de només lectura a **Connexions → Runners**, fins i tot després de treure `CONFIG_SEED_PATH`: només un seed que s'aplica allibera un runner que ja no declara. Així que conserva el seed i defineix-hi `rte_mode`, en lloc de treure `CONFIG_SEED_PATH` per canviar el runner a mà.

L'[instal·lador](../installation/installer.html#upgrade) ho fa tot sol: la seva actualització substitueix `docker-compose.yml`, i `data/seed.yaml` quan és un dels que venien amb el repositori, sense canvis. Un que s'hagi canviat a mà es conserva, i el nou es desa al costat.

---

## De la 7.6 a la 7.7

Des de la 7.7.0 el `docker-compose.yml` del projecte executa MySQL 9.7, la versió LTS posterior a la 8.4. MySQL actualitza els seus fitxers al mateix lloc a la primera arrencada, un cop has fet aquests passos mentre encara executa la 8.4:

1. Fes una còpia de seguretat de la base de dades, com abans de qualsevol actualització
2. Llista els usuaris que encara inicien sessió amb `mysql_native_password`, que MySQL 9 ja no té, i passa'ls a `caching_sha2_password`, cadascun amb la seva pròpia contrasenya:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Treu la línia `mysql_native_password=ON` de `data/mysql/my.cnf`: MySQL 9 es nega a arrencar amb ella
4. Agafa el nou `docker-compose.yml`, i després baixa les imatges i arrenca com s'explica a sota

L'[instal·lador](../installation/installer.html#upgrade) fa aquests passos pel seu compte, per a root i per a l'usuari de l'aplicació.

---

## De la 7.8 a la 7.9

Des de la 7.9.0 el servei `rte` és el [runner d'AnsibleForms](../rte/runner/), en lloc del runner de Node: inicia cada tasca en un contenidor propi, des de `RTE_IMAGE`, a través del socket del motor. Agafa `docker-compose.yml` de la branca `main` del repositori, i conserva el teu `.env`:

* Afegeix `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` i `RTE_USER` al teu `.env`, com els té el `.env` del repositori
* Posa a `ENGINE_SOCKET_GID` el grup del socket del motor al teu amfitrió, no el `0` del repositori. Amb el grup equivocat totes les tasques fallen amb `permission denied` a `/run/engine.sock`. Un runner de la 7.14.0 o posterior es mostra llavors com a unhealthy, i el seu registre indica el grup que cal posar; un de més antic sembla que estigui bé:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Crea les carpetes que munten les tasques abans que s'executi la primera tasca. Docker crea com a root la que falta, i llavors les pujades de fitxers, els fitxers de variables i `pip install` fallen amb `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Una tasca veu els seus playbooks i aquests de `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` i `uploads`
* Els altres fitxers de `data` que llegeix un playbook van al seu repositori o a [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

L'[instal·lador](../installation/installer.html#upgrade) escriu el nou fitxer compose i afegeix aquests paràmetres al `.env` tot sol. Les tasques llegeixen `vars` i `uploads` però no els poden canviar, i un fitxer de `data` que els teus playbooks llegeixen fora d'aquestes carpetes encara necessita el seu repositori o `RTE_JOB_MOUNTS`.

---

## 1. Baixa les imatges noves

Baixa les imatges més noves de les etiquetes de `docker-compose.yml`:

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

## 2. Torna a crear els contenidors

Torna a iniciar el projecte; es tornen a crear els contenidors amb una imatge que ha canviat:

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

MySQL actualitza els seus fitxers quan canvia la seva versió, cosa que pot trigar minuts en un disc lent. Si mentrestant l'ordre acaba amb `container af_db is unhealthy`, segueix `sudo docker compose logs -f mysqldb` fins que estigui `ready for connections`, i després torna-la a executar.

---

## 3. Comprova l'actualització

Segueix el registre d'AnsibleForms mentre s'inicia. El primer inici d'una versió nova actualitza l'esquema de la base de dades, i l'aplicació truca al runner un cop està en marxa:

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

A AnsibleForms, **Ajuda → Quant a** mostra la versió que s'està executant, i **Observabilitat → Visió general → Estat** mostra la salut de la base de dades, de l'esquema i dels altres sistemes dels quals depèn AnsibleForms.

---

## Tornar enrere

Tornar a la **7.11.0 o a una de més nova** només demana les etiquetes antigues: fixa la versió que executaves abans, la que mostrava **Ajuda → Quant a**, a la imatge d'AnsibleForms, a la del runner i a `RTE_IMAGE` a `docker-compose.yml`, en lloc de `7`, i torna a executar el pas 2. Torna a posar les etiquetes a `7` per tornar a rebre actualitzacions.

Una **versió anterior** també necessita que tornin els seus fitxers i la còpia de seguretat (consulta [Tornar a una versió anterior](index.html#going-back-to-an-older-release)):

1. Busca la còpia de seguretat feta abans de l'actualització. La que va fer el mateix AnsibleForms té com a descripció *Before the upgrade to* i la versió nova:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Atura l'aplicació i el runner, i deixa MySQL en marxa:

   ```bash
   sudo docker compose stop app rte
   ```

3. Buida la base de dades i carrega la còpia de seguretat, on `<folder>` és la carpeta de la còpia:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Torna a posar la seva configuració i els seus formularis, i suprimeix la carpeta `roles` que va afegir la 7.11.0 (per sota de la 7.9.0, també `categories` i `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Torna a posar els `docker-compose.yml`, `.env` i `data/seed.yaml` que vas desar (el repositori també els etiqueta com a `v<version>`, des de la 7.3.0), i fixa la versió antiga en lloc de l'etiqueta de la versió major. Quan l'actualització va passar MySQL a la 9.7, canvia la imatge de MySQL del fitxer antic a `mysql:9.7`: la 8.4 no s'inicia amb els fitxers actualitzats
6. Inicia el projecte. `--remove-orphans` suprimeix el contenidor del runner quan el fitxer antic no en té cap, com a la 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

De la 7.8.0 a la 7.10.x pots conservar el que es va desar després de l'actualització: omet el pas 3. Els rols, les categories i les constants són llavors els de la còpia de seguretat. La imatge del runner no té cap versió anterior a la 7.8.0: un `docker-compose.yml` més antic executa el seu servei `rte` des d'`ansibleforms-rte-full`.

**VÍDEO**: [Com actualitzar AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
