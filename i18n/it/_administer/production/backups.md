---
layout: default
title: "Backup"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Backup
{: .no_toc }

Backup notturni, cosa contengono, ripristini, e cos'altro conservare
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Di cosa fare il backup

Il backup notturno copre il database e i file locali del Designer. Il resto spetta a te copiarlo:

| Cosa | Nel backup notturno | Cosa fare |
|---|---|---|
| Il database | Sì | Niente |
| I moduli, i ruoli, le categorie, le costanti, i workflow, i file di variabili e gli inventari locali | Sì | Niente |
| Il file d'ambiente delle pagine delle impostazioni, `.env` | Sì, senza i suoi segreti principali | Conserva i segreti, come qui sotto |
| `ENCRYPTION_SECRET` e `ACCESS_TOKEN_SECRET` | Mai, per scelta progettuale | Conservali nel tuo gestore di segreti: senza il segreto di cifratura, le credenziali di un backup non si possono leggere |
| I backup stessi | No: sono sullo stesso volume dell'istanza | Copia [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) su un altro host, o [scaricali](#download-and-import) |
| I playbook locali, i file caricati, i certificati e i log | No | Fai il backup della [cartella persistente](../how-it-works.html#in-the-persistent-folder), o tieni i playbook in un repository |
| La chiave SSH e gli host conosciuti | No | Fai il backup della cartella `.ssh` di [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| I cloni dei repository git | No: si possono clonare di nuovo | Fai il **Push** di ciò che lo aspetta, perché una modifica non inviata esiste solo nel clone |

Con il progetto Docker Compose, una copia dell'intera cartella `data/` contiene tutti i file, compresi la chiave SSH, le funzioni personalizzate e i ruoli e le collection Ansible.

---

## Backup notturni

AnsibleForms fa il backup di se stesso ogni notte a mezzanotte, nel fuso orario di [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC per impostazione predefinita). Dalla 7.8.0 è l'attività di sistema **Esegui il backup del database**, di cui un admin cambia l'orario sotto **Job > Sistema** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); vedi [Attività di sistema](../jobs/system-tasks.html). Queste impostazioni lo controllano:

| Variabile | Predefinito | Significato |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Dove si scrivono i backup, ognuno in una cartella con data e ora |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Quanti backup automatici si conservano, quelli notturni e quelli prima di un aggiornamento, `0` li conserva tutti; il valore predefinito era `7` fino alla 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | Il comando che fa il dump del database |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | Il comando che riapplica un dump durante il ripristino |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Per quanto tempo possono girare il dump e il ripristino |

Gli utenti con l'opzione di ruolo `allowBackupOps` possono anche fare un backup in qualsiasi momento con **Crea backup** nella pagina **Backup**. La conservazione rimuove solo questi backup automatici, e contano solo i backup con un dump utilizzabile, così una serie di notti fallite non spinge mai fuori l'ultimo backup buono.

Prima che un aggiornamento modifichi il database, il worker fa prima un backup normale, una volta per versione, chiamato *Before the upgrade to &lt;version&gt;*. Compare nella pagina **Backup**. Dalla 7.15.0 la conservazione lo conta e lo rimuove insieme a quelli notturni; prima non veniva mai rimosso. Se non riesce (nessuno strumento di dump, `BACKUP_PATH` non scrivibile), l'aggiornamento si ferma e dice perché, così l'app non parte mai su un database aggiornato a metà. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` aggiorna senza backup.

I comandi possono essere wrapper come `docker exec <container> mysqldump`, se la loro prima parola esiste in locale. Dalla 7.3.0 girano senza shell: le virgolette e `$NAME` dall'ambiente del comando funzionano, ma `;`, `|`, `&&`, `>` e `<` vengono rifiutati.

---

## Diritti sul database

Il dump gira come [`DB_USER`](../customization/server.html#env_DB_USER), e non richiede più diritti di quelli di cui ha bisogno l'applicazione stessa:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

Il dump si fa con `--no-tablespaces`, quindi il diritto `PROCESS` a livello di server non serve, e salta le tabelle che descrivono i processi in esecuzione (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). Il ripristino lo riapplica con lo stesso utente. La pagina **Stato** mostra un avviso nel suo controllo **Utente del database** quando l'utente ha diritti su ogni database, come li ha `root`.

---

## Cosa contiene un backup

Ogni backup è una cartella sotto `BACKUP_PATH`, chiamata con la sua data e ora UTC (`YYYYMMDDHHmmss`), che contiene:

| File | Contenuto |
|------|---------|
| `ansibleforms.sql` | Il dump del database `AnsibleForms`: utenti, gruppi, credenziali, job, impostazioni, il registro di audit |
| `config.yaml` | Il file in [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), deprecato dalla 7.11.0, finché esiste |
| `forms/` | La cartella in [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Le cartelle in [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) e [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), dalla 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Le cartelle in [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) e [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), dalla 7.11.0 |
| `staging/` | La cartella in [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), dalla 7.11.0 |
| `managed.env` | Il file di ambiente che scrivono le pagine delle impostazioni, senza `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` e `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | La descrizione del backup |

Ogni cartella è accompagnata dai suoi link simbolici, elencati in `<folder>-links.json`; una cartella non impostata o assente viene omessa. La pagina dei backup mostra un campo per ogni cartella contenuta.

I playbook in [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) **non** sono in un backup: appartengono al runner e possono essere grandi. Tienili in un repository, o fai tu il backup di quella cartella o del volume persistente.

Un backup il cui dump non riesce viene rimosso di nuovo e registrato come errore. La pagina **Stato** avvisa quando non c'è nessun backup o il più recente ha più di due giorni, segnala un problema quando il più recente non ha un dump utilizzabile, e verifica che lo strumento di dump esista.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) conserva invece i punti di ripristino del designer (60 giorni per impostazione predefinita).

---

## Scaricare e importare

Un backup lascia l'host, e torna o va su un altro host, come un unico file `.tar.gz` dalla pagina **Backup**:

| Azione | Cosa fa |
|---|---|
| **Scarica** | Nel menu della riga di un backup e nella sua pagina, dalla 7.4.0. Salva la cartella del backup come `ansibleforms-backup-<folder>.tar.gz`. |
| **Importa backup** | Sopra l'elenco, dalla 7.11.0. Prende un file scaricato e una descrizione facoltativa, che sostituisce quella dell'archivio, e lo aggiunge all'elenco come nuovo backup. Non viene ancora ripristinato nulla. |

Un'importazione accetta al massimo 10 GiB, e 20 GiB una volta estratti. Un archivio che non è un backup fatto da AnsibleForms, o che non ha un dump del database, viene rifiutato. Entrambe le azioni vengono scritte nel [registro di audit](../observability/audit-log.html). Un file scaricato contiene l'intero database e il file d'ambiente con le sue altre credenziali, come `DB_PASSWORD`, quindi tienilo al sicuro quanto l'istanza stessa.

---

## Ripristinare un backup

Ripristina dalla [pagina **Backup**](../gui/administration.html#restore), con **Crea un nuovo backup prima del ripristino** spuntato. Un ripristino:

* riapplica `ansibleforms.sql`, che sostituisce l'intero database; dalla 7.3.0 un backup di una versione più vecchia viene poi aggiornato di nuovo, come all'avvio di una nuova versione, e una patch che non riesce viene segnalata. Dalla 7.14.0 le tabelle che il backup non contiene, aggiunte da una versione più recente, vengono eliminate prima di quell'aggiornamento, altrimenti il token di una connessione AWX e l'accesso del server mail potrebbero andare persi
* ricopia `config.yaml` quando il backup ne ha uno, e sostituisce ogni cartella che contiene con la sua copia: i file che non sono nel backup vengono rimossi invece di essere conservati, i link e il modo della cartella restano, e una copia non riuscita riporta la cartella allo stato precedente. Una cartella che il backup non contiene, come in un backup di prima della 7.11.0 che contiene solo i moduli, resta com'è
* **non** ripristina `managed.env`, perché descrive l'host da cui proviene il backup. Il pulsante **Ripristina ambiente** lo rimette a richiesta, conserva il file attuale come `.env.bak`, e richiede un riavvio.

Per tornare a una release più vecchia, ripristina il backup con **quella** release in esecuzione, o a mano, mai con quella più recente, che aggiorna subito di nuovo il database: vedi [Tornare a una release più vecchia](../upgrading/index.html#going-back-to-an-older-release).

Un backup senza un dump utilizzabile viene rifiutato; dalla 7.14.0 lo è anche uno il cui dump è troncato, prima di toccare qualsiasi cosa. Un ripristino che fallisce a metà lascia il database ripristinato in parte: correggi la causa ed esegui di nuovo il ripristino, prima che AnsibleForms si riavvii.

I job che erano in esecuzione quando è stato fatto il backup tornano come `abandoned`, perché nulla li segue più.

Su un nuovo host, imposta lo stesso `ENCRYPTION_SECRET` prima di ripristinare, altrimenti le credenziali salvate non si possono decifrare. Con un'altra chiave, vedi [Ripristinarlo](../security/secrets/backups-and-loss.html#restoring-it).
