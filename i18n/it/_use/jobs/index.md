---
layout: default
title: "Job"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Job
{: .no_toc }

Seguire, interrompere, rilanciare, approvare ed eliminare i job avviati dai tuoi moduli
{: .fs-6 .fw-300 }

---

Per chiunque avvii moduli: che cos'è un job, dove trovarlo, e chi può vederlo.

---

## Che cos'è un job

Un job è un'esecuzione di un modulo: AnsibleForms lo registra con il suo stato, le extravars e l'output non appena il modulo viene inviato. Ogni job conserva:

* il **modulo** che ha eseguito e l'**utente** che l'ha avviato (con il tipo di utente, come `local` o `ldap`);
* il suo [**tipo di job**](types.html) e il suo [**stato**](statuses.html), e l'**ora di inizio** e l'**ora di fine**;
* il suo **output**, le extravars e le credenziali con cui è girato, e i valori dei campi inseriti nel modulo.

Un modulo multistep crea un job per il modulo e un job per ogni passo. I passi sono collegati al job principale ed elencati sotto di esso.

Gli stessi job si possono avviare, seguire e gestire tramite la [REST API](../api/jobs.html).

---

## La pagina Job

Il link **Job** nell'intestazione apre l'elenco di tutti i job, dal più recente (`/jobs/all`). La pagina e il suo link sono visibili agli utenti il cui ruolo imposta l'[opzione di ruolo](../repositories/role-options.html) `showJobs`.

![L'elenco dei job](../assets/screenshots/job-log.jpg)

Il menu a sinistra ordina i job nel tempo, con il numero di job in ogni voce; una voce di stato filtra l'elenco su quello stato:

| Sezione | Voce del menu | Mostra |
|---|---|---|
| **Passato** | **Riuscito** | I job con stato `success` |
|  | **Richiede attenzione** | I job con stato `warning`, dalla 7.8.0 (vedi [Un job che richiede attenzione](statuses.html#a-job-that-needs-attention)) |
| | **Fallito** | I job con stato `failed` |
| | **Interrotto** | I job con stato `aborted` |
| | **Rifiutato** | I job con stato `rejected` |
| | **Abbandonato** | I job con stato `abandoned` |
| **Presente** | **In esecuzione** | I job con stato `running` |
| | **In pausa** | I job con stato `paused`, dalla 7.10.0 (vedi [Mettere in pausa i job](pausing.html)) |
|  | **In attesa di approvazione** | I job con stato `approve` |
| **Futuro** | **Pianificati** | La pagina [Pianificazioni](schedules.html) (opzione di ruolo `allowScheduledJobs`) |
| | **Salvati** | La pagina [Job salvati](stored-jobs.html) (opzione di ruolo `allowStoredJobs`) |
| | **Sistema** | La pagina [Attività di sistema](system-tasks.html), dalla 7.8.0 (opzione di ruolo `showSettings`, admin) |

Il conteggio di una voce sotto **Presente** diventa arancione quando ha almeno un job. Il menu non ha una voce per tutti i job: li mostra tutti il link **Job** dell'intestazione.

Sopra la tabella, sulla riga del titolo:

* la **casella di ricerca** mantiene i job le cui colonne visibili contengono il testo (senza distinzione tra maiuscole e minuscole), o uno dei cui passi lo ha come id o come destinazione;
* **Seleziona tutti** spunta tutti i job dell'elenco che puoi eliminare, e quelli in pausa che puoi riprendere o interrompere, su tutte le pagine, con la ricerca e i filtri applicati, e **Annulla selezione** toglie la spunta;
* **Elimina** (con il numero di job selezionati) elimina insieme i job selezionati nella prima colonna;
* **Riprendi** e **Interrompi**, dalla 7.10.0, agiscono sui job in pausa tra quelli spuntati;
* **Colonne** mostra o nasconde le colonne **ID**, **Modulo**, **Tipo job**, **Ora di inizio**, **Ora di fine**, **Durata**, **Stato** e **Avviato da**; la durata di un job in esecuzione avanza in diretta;
* **Aggiorna** ricarica l'elenco.

Dalla 7.14.0 l'elenco ha tutti i job conservati, letti dal server una pagina alla volta: la ricerca, i filtri e l'ordinamento li coprono tutti, non solo la pagina mostrata. Il menu conta tutti i job che puoi vedere, qualunque sia la ricerca o il filtro. Fino alla 7.13 l'elenco, la sua ricerca e i conteggi del menu coprivano solo i job più recenti, `1000` salvo che `JOBS_LIST_SIZE` dicesse altro.

Un clic sull'intestazione di una colonna ordina in base a essa. Dalla 7.14.0 apre invece un menu sotto l'intestazione, che ordina l'elenco nei due sensi e lo filtra in base a quella colonna:

* **testo**: una casella di ricerca e una casella di spunta per ogni valore che la ricerca e gli altri filtri lasciano, con **Seleziona tutto**;
* **numeri**: da e a, una durata in minuti;
* **date**: da e a, ciascuna scelta in un calendario.

Un imbuto blu nell'intestazione segnala una colonna filtrata, e **Rimuovi filtro** nel suo menu toglie il filtro. I filtri di più colonne si sommano. Gli elenchi delle impostazioni e delle pagine dei record hanno gli stessi menu, e così il [registro di audit](../observability/audit-log.html).

Un job multistep ha una freccia subito prima del suo modulo che ne espande i passi; un clic sul resto di una riga apre il job, o il suo esame quando attende la tua approvazione.

---

## La campanella

La campanella nell'intestazione, e cosa conta, è descritta in [Nell'app](../notifications/in-the-app.html#the-bell).

---

## Chi vede quali job

I job che un utente vede dipendono dai suoi ruoli:

| Utente | Vede |
|---|---|
| Admin (ruolo `admin`) | Tutti i job |
| Opzione di ruolo `showAllJobLogs` | Tutti i job |
| Opzione di ruolo `manageAllJobs` (dalla 7.3.0) | Tutti i job, e può interromperli, eliminarli e rilanciarli; dalla 7.14.0 non può interrompere quelli di un modulo con `abortable: false` |
| Qualsiasi altro utente | I propri job, e i job in attesa di un'approvazione che possono dare: per ruolo e, dalla 7.12.0, per gruppo, per utente o come [delegato](../profile/approvals/delegating.html) |

Fino alla 7.2, ogni utente poteva aprire qualsiasi job in attesa di approvazione, extravars e output compresi; dalla 7.3.0 possono farlo solo il suo proprietario e i suoi approvatori. Vedere un job non concede tutte le azioni su di esso: interrompere, eliminare e rilanciare il job di un altro utente richiede un amministratore o `manageAllJobs`, e `showAllJobLogs` mostra soltanto i job. Dalla 7.14.0 solo un admin interrompe i job di un modulo con `abortable: false`. Per eliminare serve anche `allowJobDeletion` e per rilanciare `allowJobRelaunch`.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Stati dei job](statuses.html) | Ogni stato che un job può avere, e cosa puoi fare con un job in quello stato |
| [Tipi di job](types.html) | I tipi di job, e cosa esegue ognuno |
| [Seguire un job](following.html) | Output in diretta, extravars, filtri e download |
| [Azioni sui job](actions.html) | Avviare, interrompere, rilanciare, approvare o rifiutare, ed eliminare un job |
| [Mettere in pausa i job](pausing.html) | Fermare un job in esecuzione tra due passi, e lasciarlo proseguire più tardi |

Pagine correlate:

| Pagina | Cosa tratta |
|---|---|
| [Pianificazioni](schedules.html) | Eseguire un modulo più tardi, secondo un cron o una rrule, e gestire tutte le pianificazioni |
| [Job salvati](stored-jobs.html) | Conservare i dati di un modulo per ricaricarli più tardi |
| [Pulizia](cleanup.html) | I job interrotti da un riavvio, e per quanto tempo vengono conservati i job terminati |
| [Attività di sistema](system-tasks.html) | Le attività di manutenzione che AnsibleForms esegue da solo, e quando girano |
