---
layout: default
title: "Dai sorgenti"
parent: "Aggiornamento"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# Dai sorgenti
{: .no_toc }

Aggiorna un'installazione compilata dai sorgenti
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Un'installazione compilata dai sorgenti si aggiorna facendo il checkout della nuova release, ricompilandola e riavviando l'applicazione. Le tue impostazioni, moduli, playbook, certificati e log sono salvati in `server/persistent`, che Git e la build non modificano.

---

## Prima di aggiornare

Prepara l'aggiornamento in modo da poter tornare indietro se qualcosa va storto:

* **Fai un backup** in **Impostazioni → Backup**. La nuova release aggiorna lo schema del database al suo primo avvio.
* **Leggi il [changelog](../changelog)** delle release tra la tua versione e quella nuova.
* **Passi a una nuova major?** Segui prima [Aggiornare alla v7](../upgrade-7.html).
* **Controlla la versione di Node.js** con cui è compilata la nuova release: `git show <version>:.nvmrc` la stampa, dopo il `git fetch` del passo 1.
* **Installa il client MariaDB** (`mariadb-client`, o `mariadb` su RHEL) se manca: serve ai backup, e AnsibleForms non aggiorna il database prima di averne fatto uno.
* **Arrivi dalla 6.5?** I playbook vengono eseguiti su un runner a sé: vedi anche [Dalla 6.5 alla 7](#from-65-to-7).

---

## Dalla 6.5 alla 7

La 6.5 eseguiva i playbook dentro l'app; la 7 li esegue su un runner, un secondo processo. Una volta, in aggiunta ai passi qui sotto:

1. Prima di fermare la 6.5, installa il client MariaDB e `sshpass`, fai il backup, e conserva una copia dell'intera cartella `persistent`. Il backup lascia fuori i playbook, i certificati e `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Passa alla versione di Node.js della nuova release, ferma l'app con `pm2 stop ansibleforms`, ed esegui i passi 1 e 2 qui sotto
3. Prima del primo avvio, aggiungi `RTE_TOKEN` e `CONFIG_SEED_PATH` a `persistent/.env`, e crea il config seed `persistent/seed.yaml`, entrambi come mostra l'[installazione](../installation/from-source.html#run)
4. Al posto del passo 3 qui sotto, avvia l'app, poi il runner per la prima volta:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Un amministratore che ha ancora la password predefinita ne sceglie una nuova al prossimo accesso. `ADMIN_PASSWORD` non cambia un amministratore che esiste già.

---

## 1. Ottieni la nuova release

Scarica i tag delle release e fai il checkout della release che vuoi. I tag delle release riportano il numero di versione, e `git tag` li elenca; il branch `main` può contenere modifiche non ancora rilasciate:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Ricompila

Ricompila con gli stessi tre passi dell'installazione. Prima ricompila il client:

```bash
cd client
npm ci
npm run build
```

Poi aggiorna le dipendenze del server:

```bash
cd ../server
npm ci --omit=dev
```

Infine copia di nuovo il client ricompilato nella cartella `views` del server:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Confronta `.env.example`, nella radice del repository, con il tuo `persistent/.env` per riprendere le eventuali impostazioni che la release aggiunge.

---

## 3. Riavvia

Riavvia l'applicazione e il suo runner, il [runner Node](../rte/run.html) (lo stesso server con `AF_ROLE=rte`), per caricare il nuovo codice. Lo schema del database viene aggiornato al primo avvio:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Se arrivi dalla 7.2, il runner girava in modalità database, con le impostazioni del database e `RTE_URL`, deprecata nella 7.3.0 e rimossa nella 8.0.0. Avvialo di nuovo in modalità inbound, e dichiaralo con una credenziale AnsibleForms nel seed o in **Connessioni → Runner**, come mostra l'[installazione](../installation/from-source.html#run): `pm2 delete ansibleforms-rte`, poi il suo comando `pm2 start`.

Se esegui l'applicazione senza PM2, ferma `npm run start` e il processo del runner, e avviali di nuovo.

---

## 4. Controlla l'aggiornamento

Segui il log dell'applicazione mentre si avvia:

```bash
pm2 logs ansibleforms
```

La sola versione non dice che il database è aggiornato. Questo comando risponde `{"status":"ready"}` quando lo è, con l'indirizzo e la porta della tua installazione:

```bash
curl -k https://localhost:8443/api/v2/ready
```

In AnsibleForms, **Aiuto → Informazioni** mostra la versione in esecuzione, e **Osservabilità → Panoramica → Stato** mostra lo stato di salute del database, dello schema e degli altri sistemi da cui dipende AnsibleForms.

---

## Tornare indietro

Tornare alla **7.11.0 o a una più recente** richiede solo il vecchio codice: fai il checkout della versione che eseguivi prima, quella che **Aiuto → Informazioni** mostrava, con `git checkout <version>`, poi ricompila e riavvia come nei passi 2 e 3.

Una **release più vecchia** ha bisogno anche del backup fatto prima dell'aggiornamento (vedi [Tornare a una release più vecchia](index.html#going-back-to-an-older-release)):

1. Ferma entrambi i processi con `pm2 stop ansibleforms ansibleforms-rte`, fai il checkout della vecchia versione e ricompilala come nel passo 2
2. Svuota il database e carica il backup, dove `<folder>` è la cartella del backup, con l'utente del database di `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Quando un server MySQL con un proprio certificato viene rifiutato con `self-signed certificate in certificate chain`, aggiungi `--ssl-verify-server-cert=OFF`
3. Rimetti la sua configurazione e i suoi moduli, e rimuovi la cartella `roles` aggiunta dalla 7.11.0 (sotto la 7.9.0 anche `categories` e `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Avvia di nuovo entrambi i processi con `pm2 restart ansibleforms ansibleforms-rte`

**Per tornare alla 6.5**, che non ha un runner e rifiuta il config seed della 7, rimuovi anche il runner prima di avviare l'app: `pm2 delete ansibleforms-rte`, poi `pm2 save`. Togli `RTE_TOKEN` e `CONFIG_SEED_PATH` da `persistent/.env`, e anche `ENCRYPTION_SECRET` se l'hai aggiunto con la 7: le password del backup sono state cifrate senza di esso.
