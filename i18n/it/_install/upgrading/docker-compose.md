---
layout: default
title: "Docker Compose"
parent: "Aggiornamento"
nav_order: 2
translated_from: 10e2c253e5dce90efd9a02e9093f626bcff17364
---

# Docker Compose
{: .no_toc }

Aggiorna un'installazione fatta con il progetto docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Il progetto docker-compose esegue tre container: MySQL (`mysqldb`), AnsibleForms (`app`) e il [runner](../rte/runner/) che esegue i playbook (`rte`), che avvia ogni job in un container tutto suo. AnsibleForms, il runner e l'immagine dei job (`RTE_IMAGE`) usano il tag dell'immagine `7`, che punta sempre all'ultima release 7.x. Un aggiornamento scarica di nuovo le immagini e ricrea i container la cui immagine è cambiata. Tutto ciò che deve persistere è salvato nella cartella `data` e viene conservato.

---

## Prima di aggiornare

Prepara l'aggiornamento in modo da poter tornare indietro se qualcosa va storto:

* **Fai un backup** in **Impostazioni → Backup**. La nuova release aggiorna lo schema del database al suo primo avvio.
* **Conserva una copia di `docker-compose.yml`, `.env` e `data/seed.yaml`**, fuori dalla cartella del progetto: servono per [tornare indietro](#roll-back).
* **Leggi il [changelog](../changelog)** delle release tra la tua versione e quella nuova.
* **Passi a una nuova major?** Segui prima [Aggiornare alla v7](../upgrade-7.html).
* **Arrivi dalla 6.5?** Il progetto riceve un runner, nuove impostazioni e un altro utente per i suoi file: vedi prima [Dalla 6.5 alla 7](#from-65-to-7).
* **Arrivi dalla 7.6 o precedente, 6.5 compresa?** Il MySQL del progetto passa dalla 8.4 alla 9.7: vedi [Dalla 7.6 alla 7.7](#from-76-to-77) prima di prendere il nuovo `docker-compose.yml`.
* **Arrivi dalla 7.2?** Aggiorna insieme `docker-compose.yml` e `data/seed.yaml`: vedi prima [Dalla 7.2 alla 7.3](#from-72-to-73).
* **Arrivi dalla 7.8 o precedente?** Il runner esegue ogni job in un container tutto suo: vedi [Dalla 7.8 alla 7.9](#from-78-to-79).
* **Arrivi dalla 7.9, 7.10 o 7.11?** Prendi il nuovo `docker-compose.yml`: dalla 7.12.0 i job possono scrivere in `data/ansible/roles` e `data/ansible/collections`, cosa necessaria al playbook di esempio che installa da Galaxy.

---

## Dalla 6.5 alla 7

Il progetto 6.x, sul suo branch `release/6.x`, non ha un runner, gira come root e si connette a MySQL come root. Esegui questi passi una volta, nella cartella del progetto, prima di avviare la 7:

1. Esegui i passi da 1 a 3 di [Dalla 7.6 alla 7.7](#from-76-to-77), mentre MySQL gira ancora con la 8.4
2. Prendi `docker-compose.yml` e `data/seed.yaml` dal branch `main` del repository, e mantieni il tuo `.env` e la tua cartella `data`. Il seed dichiara il runner; senza di esso l'app si rifiuta di partire
3. In `.env`, cambia `HOME_DIR=/root` in `HOME_DIR=/home/node`. I container montano lì `data/ssh` e `data/git`; con il vecchio valore AnsibleForms crea una nuova chiave SSH, e i tuoi server e repository la rifiutano
4. Aggiungi a `.env` le impostazioni di cui la 7 ha bisogno: la password di root di MySQL (quella contenuta in `MYSQLDB_PASSWORD` quando `MYSQLDB_USER` è `root`), un token di almeno 16 caratteri, e il motore del runner:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. Le immagini 7 girano come uid 1000 invece che come root. Crea le cartelle che la 7 aggiunge, poi assegna a quell'utente tutta `data` tranne i file di MySQL:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Poi fai il pull e avvia come descritto sotto. Il primo avvio sposta le connessioni AWX in **Connessioni → Runner**, le impostazioni mail in un canale mail, e i ruoli, le categorie e le costanti di `config.yaml` in cartelle proprie. Un amministratore che ha ancora la password predefinita ne sceglie una nuova al prossimo accesso.

---

## Dalla 7.2 alla 7.3

Fino alla 7.2.0 il servizio `rte`, allora il runner Node, riceveva le impostazioni del database e il suo runner, dichiarato in `data/seed.yaml`, girava in modalità database, deprecata nella 7.3.0 e rimossa nella 8.0.0. Dalla 7.3.0 l'app contatta il runner su `http://rte:8000` e tiene aperto un WebSocket (`RTE_MODE=inbound`, vedi [Modalità](../rte/modes.html)), e il runner non contiene impostazioni del database. Prendi entrambi i file dal branch `main` del repository, mantenendo il tuo `.env`:

| File | Cosa cambia |
|---|---|
| `docker-compose.yml` | Il servizio `rte` non legge più `.env`: riceve `RTE_MODE=inbound`, `RTE_TOKEN` e `RTE_FILES=local`, e nessun `DB_*` |
| `data/seed.yaml` | Una credenziale AnsibleForms `rte`, con `url: http://rte:8000` e `password: ${RTE_TOKEN}`, e il runner `rte` con `rte_mode: inbound` e `credential: rte` |

Cambiali entrambi. Con solo il nuovo file compose, il seed mantiene il runner `rte` in modalità database: l'app chiama il runner come uno della 7.2, a cui il nuovo runner non risponde, e nessun playbook viene eseguito. Un seed che hai modificato tu ha bisogno della stessa credenziale e dello stesso `rte_mode`.

Un runner creato dal seed resta gestito, in sola lettura in **Connessioni → Runner**, anche dopo che hai rimosso `CONFIG_SEED_PATH`: solo un seed applicato rilascia un runner che non dichiara più. Quindi mantieni il seed e imposta lì `rte_mode`, invece di rimuovere `CONFIG_SEED_PATH` per modificare il runner a mano.

L'[installer](../installation/installer.html#upgrade) lo fa da solo: il suo aggiornamento sostituisce `docker-compose.yml`, e `data/seed.yaml` quando è uno fornito dal repository, non modificato. Uno modificato a mano viene mantenuto, e quello nuovo viene salvato accanto.

---

## Dalla 7.6 alla 7.7

Dalla 7.7.0 il `docker-compose.yml` del progetto esegue MySQL 9.7, la release LTS successiva alla 8.4. MySQL aggiorna i suoi file sul posto al suo primo avvio, una volta che hai eseguito questi passi mentre gira ancora la 8.4:

1. Fai il backup del database, come prima di ogni aggiornamento
2. Elenca gli utenti che accedono ancora con `mysql_native_password`, che MySQL 9 non ha più, e porta ciascuno a `caching_sha2_password` con la sua password:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Rimuovi la riga `mysql_native_password=ON` da `data/mysql/my.cnf`: con essa MySQL 9 si rifiuta di avviarsi
4. Prendi il nuovo `docker-compose.yml`, poi fai il pull e avvia come descritto sotto

L'[installer](../installation/installer.html#upgrade) esegue questi passi da solo, per root e per l'utente dell'app.

---

## Dalla 7.8 alla 7.9

Dalla 7.9.0 il servizio `rte` è il [runner AnsibleForms](../rte/runner/), al posto del runner Node: avvia ogni job in un container tutto suo, da `RTE_IMAGE`, tramite il socket del motore. Prendi `docker-compose.yml` dal branch `main` del repository, mantenendo il tuo `.env`:

* Aggiungi `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` e `RTE_USER` al tuo `.env`, come li ha il `.env` del repository
* Imposta `ENGINE_SOCKET_GID` sul gruppo del socket del motore sul tuo host, non sullo `0` del repository. Con il gruppo sbagliato ogni job fallisce con `permission denied` su `/run/engine.sock`. Un runner 7.14.0 o successivo risulta allora non in buona salute (unhealthy), e il suo log indica il gruppo da impostare; uno più vecchio sembra in buona salute:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Crea le cartelle che i job montano prima che venga eseguito il primo job. Docker crea come root una cartella mancante, e allora i caricamenti, i file di variabili e `pip install` falliscono con `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

* Un job vede i suoi playbook e questi di `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` e `uploads`
* Gli altri file di `data` che un playbook legge vanno nel suo repository o in [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

L'[installer](../installation/installer.html#upgrade) scrive il nuovo file compose e aggiunge da solo queste impostazioni al `.env`. I job leggono `vars` e `uploads` ma non possono modificarli, e un file di `data` che i tuoi playbook leggono fuori da queste cartelle ha ancora bisogno del suo repository o di `RTE_JOB_MOUNTS`.

---

## 1. Scarica le nuove immagini

Scarica le immagini più recenti dei tag in `docker-compose.yml`:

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

## 2. Ricrea i container

Avvia di nuovo il progetto; i container la cui immagine è cambiata vengono ricreati:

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

MySQL aggiorna i suoi file quando la sua versione cambia, cosa che su un disco lento può richiedere minuti. Se nel frattempo il comando termina con `container af_db is unhealthy`, segui `sudo docker compose logs -f mysqldb` finché non è `ready for connections`, poi eseguilo di nuovo.

---

## 3. Controlla l'aggiornamento

Segui il log di AnsibleForms mentre si avvia. Il primo avvio di una nuova release aggiorna lo schema del database, e l'app contatta il runner una volta avviata:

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

In AnsibleForms, **Aiuto → Informazioni** mostra la versione in esecuzione, e **Osservabilità → Panoramica → Stato** mostra lo stato di salute del database, dello schema e degli altri sistemi da cui dipende AnsibleForms.

---

## Tornare indietro

Tornare alla **7.11.0 o a una più recente** richiede solo i vecchi tag: fissa la versione che eseguivi prima, quella che **Aiuto → Informazioni** mostrava, sull'immagine di AnsibleForms, sull'immagine del runner e su `RTE_IMAGE` in `docker-compose.yml`, al posto di `7`, ed esegui di nuovo il passo 2. Rimetti i tag su `7` per ricevere di nuovo gli aggiornamenti.

Una **release più vecchia** ha bisogno anche dei suoi file e del backup (vedi [Tornare a una release più vecchia](index.html#going-back-to-an-older-release)):

1. Trova il backup fatto prima dell'aggiornamento. Quello che AnsibleForms ha fatto da sé è descritto come *Before the upgrade to* e la nuova versione:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Ferma l'app e il runner, e lascia MySQL in esecuzione:

   ```bash
   sudo docker compose stop app rte
   ```

3. Svuota il database e carica il backup, dove `<folder>` è la cartella del backup:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Rimetti la sua configurazione e i suoi moduli, e rimuovi la cartella `roles` aggiunta dalla 7.11.0 (sotto la 7.9.0 anche `categories` e `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Rimetti il `docker-compose.yml`, il `.env` e il `data/seed.yaml` che hai conservato (il repository li contrassegna anche con il tag `v<version>`, dalla 7.3.0), e fissa la vecchia versione al posto del tag della major. Quando l'aggiornamento ha portato MySQL alla 9.7, cambia l'immagine MySQL del vecchio file in `mysql:9.7`: la 8.4 non si avvia sui file aggiornati
6. Avvia il progetto. `--remove-orphans` rimuove il container del runner quando il vecchio file non ne ha uno, come nella 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

Dalla 7.8.0 alla 7.10.x puoi mantenere ciò che è stato salvato dopo l'aggiornamento: salta il passo 3. I ruoli, le categorie e le costanti sono allora quelli del backup. L'immagine del runner non ha release precedenti alla 7.8.0: un `docker-compose.yml` più vecchio esegue il suo servizio `rte` da `ansibleforms-rte-full`.

**VIDEO**: [Come aggiornare AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
