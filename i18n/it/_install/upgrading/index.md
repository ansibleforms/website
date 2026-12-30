---
layout: default
title: "Aggiornamento"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Aggiornamento
{: .no_toc }

Porta AnsibleForms a una release più recente
{: .fs-6 .fw-300 }

---

Per gli amministratori di un'istanza in esecuzione: passa a una release più recente, con il metodo con cui l'hai installata.

---

## In questa sezione

La procedura di aggiornamento dipende da come hai installato AnsibleForms. Ogni metodo è descritto nella propria pagina:

| Pagina | Cosa tratta |
|---|---|
| [Aggiornare alla v7](../upgrade-7.html) | Cosa cambiare quando sei ancora sulla 6.5, prima di passare alla 7 |
| [Con l'installer](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, per un'installazione fatta dall'installer o che può prendere in carico: backup, note di rilascio e rollback |
| [Docker](docker.html) | Scarica la nuova immagine e ricrea il container con le stesse impostazioni |
| [Docker Compose](docker-compose.html) | Scarica la nuova immagine e riavvia il progetto docker-compose |
| [Dai sorgenti](from-source.html) | Scarica il nuovo codice, ricompilalo e riavvia l'applicazione |
| [Kubernetes](kubernetes.html) | Aggiorna il repository del chart ed esegui `helm upgrade` con i tuoi valori |

{: .note }
> **Prima il backup** Fai un backup prima di aggiornare (**Impostazioni → Backup**). Lo schema del database viene aggiornato al primo avvio della nuova release, quindi il backup è il tuo punto di ritorno se qualcosa va storto. Dalla 7.3.0 anche il worker ne fa uno da sé prima di aggiornare da una release più vecchia, con il nome della release, a meno che [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) non sia `0`.

La release che ricevi dipende dal tag dell'immagine che esegui: `latest` segue la major più recente, mentre un tag come `7` resta su quella major. Tutti i tag sono elencati in [Tag delle immagini](../installation/#image-tags).

---

## Dalla 7.13 alla 7.14

La 7.14.0 raggruppa le impostazioni in base a ciò a cui servono, e alcune non ci sono più o vengono lette in modo diverso. Controlla questi punti dopo l'aggiornamento, qualunque sia il metodo:

* **Impostazioni spostate**: le impostazioni dei job hanno una pagina propria, **Impostazioni > Sistema > Job**, e quelle di accesso, token, HTTPS, intestazioni ed espressioni sono in **Impostazioni > Sistema > Sicurezza**. **SSH**, **Assistente chat** e **MCP** sono passati da **Connessioni** a **Sistema**. I loro valori restano come sono
* **Il livello di log della console**: la console segue [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Se `LOG_CONSOLE_LEVEL` (`notice` quando non impostata) era diverso, `docker logs` e `kubectl logs` mostrano più o meno righe di prima
* **Il filtro dell'output dei job**: il suo valore predefinito è la parola `low`, non più il testo `[low]`. Un valore che hai impostato tu resta (vedi [Seguire un job](../jobs/following.html#follow-a-job))
* **La ricerca del log del server**: cerca il testo che scrivi, non più un'espressione regolare

Quattro variabili non vengono più lette. Rimuovile dall'ambiente: una ancora impostata viene indicata nel log all'avvio, e una nel `controller_general:` di un repository viene saltata e indicata nell'output del pull:

| Variabile | Cosa vale ora |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` è anche il livello della console |
| `JOBS_LIST_SIZE` | L'elenco dei job mostra tutti i job, in pagine |
| `LOG_VIEW_LINES` | Il log del server mostra tutte le righe, in pagine |
| `RTE_FILES_MAX_MB` | Le cartelle inviate a un runner non hanno un limite di dimensione |

I vecchi indirizzi delle pagine spostate non vengono trovati, e non reindirizzano. Cambia i segnalibri e i link che li usano:

| Fino alla 7.13 | Dalla 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, o `/settings/jobs` per la validazione all'avvio, le extravars da mascherare e i campi dell'utente |
| `/settings/general/jobs` | `/settings/jobs`, o `/settings/general/folders` per le cartelle |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` e `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Tornare a una release più vecchia

Una release più vecchia si avvia su un database aggiornato da una più recente, e può sembrare in buona salute, ma non trova più tutto ciò che l'aggiornamento ha spostato. Cosa ripristinare dipende dalla release a cui torni:

| Ritorno alla | Cosa ripristinare | Perché |
|---|---|---|
| 7.11.0 o più recente | Niente | Queste release leggono lo stesso database e gli stessi file |
| Da 7.8.0 a 7.10.x | Il `config.yaml` del backup, o l'intero backup | I ruoli sono passati da `config.yaml` a una cartella propria nella 7.11.0, le categorie e le costanti nella 7.9.0. Senza di essi non ci sono moduli, e nessun job viene eseguito |
| 7.7.x o più vecchia | L'intero backup | La 7.8.0 ha cambiato anche il modo in cui una pianificazione una tantum conserva il suo momento, e la 7.6.0 ha rinominato una colonna delle impostazioni |
| 6.5 | L'intero backup | Le connessioni AWX, le impostazioni mail e le definizioni dei datasource sono state spostate o non ci sono più, e la 6.5 mostra la sua pagina dello schema invece dei moduli |

Usa un backup fatto **prima** dell'aggiornamento: il tuo, o quello che AnsibleForms fa da sé prima di aggiornare il database, dalla 7.3.0, descritto come *Before the upgrade to* e la nuova versione. Dalla 7.15.0 la conservazione dei backup prima o poi rimuove quest'ultimo, quindi scaricalo se potrebbe servirti più avanti. Uno fatto sulla nuova release contiene un `config.yaml` vuoto. Tutto ciò che è stato salvato dopo il backup, job compresi, va perso con un ripristino completo.

Tre cose valgono per ogni metodo:

* **Svuota prima il database**, poi carica il backup: altrimenti le tabelle che ha solo la release più recente resterebbero, e confonderebbero il prossimo aggiornamento
* **Rimuovi la cartella `roles`** una volta rimesso `config.yaml`, quando scendi sotto la 7.11.0, e sotto la 7.9.0 anche `categories` e `constants`, mai con la 7.9 o la 7.10, che le usano: la release più vecchia ignora ciò che rimuovi, ma il prossimo aggiornamento le userebbe al posto del tuo `config.yaml`
* **Mantieni MySQL sulla 9.7** se l'aggiornamento l'ha portato lì: MySQL 8.4 si rifiuta di avviarsi sui file della 9.7, mentre le release più vecchie di AnsibleForms funzionano con la 9.7

I passi di ogni metodo sono sotto **Tornare indietro** nella sua pagina: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Dai sorgenti](from-source.html#roll-back) e [Kubernetes](kubernetes.html#roll-back). L'[installer](../installation/installer.html#load-a-backup-by-hand) propone un proprio rollback quando la nuova versione non risponde, che ripristina il database e, dall'installer 7.14.0, il `config.yaml` di una versione precedente alla 7.11.0. Un database esterno su Kubernetes devi ripristinarlo tu.
