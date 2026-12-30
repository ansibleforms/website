---
layout: default
title: "Job"
parent: "API REST"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# Job
{: .no_toc }

Avvia un modulo, segui il job, interrompilo, rilancialo o approvalo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Un job è un'esecuzione di un modulo. Avvialo con il nome e i valori del modulo, poi seguilo tramite il suo ID.

---

## Avvia un modulo

Invia il nome del modulo e i suoi valori a `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

La richiesta accetta queste proprietà:

| Proprietà | Significato |
|---|---|
| `formName` | Il nome del modulo da avviare. Obbligatoria. |
| `extravars` | Le variabili extra per il job. `payload` è accettato come altro nome. |
| `rawFormData` | I valori dei campi del modulo, come li tiene il browser. La [validazione all'avvio](../launch-validation/) controlla questi, e costruisce da essi le extravars. |
| `credentials` | Credenziali da passare al job, per nome. |
| `storedJobId` | Dalla 7.7.0, l'ID del [job salvato](../jobs/stored-jobs.html) da cui vengono i valori, il che conta come un suo uso. I valori stessi vanno comunque inviati nella richiesta. |
| `files` | Gli upload dei campi file del modulo (vedi [Caricamento di file](../launch-validation/file-uploads.html)). |

La risposta contiene l'ID del nuovo job:

```json
{ "id": 42 }
```

Per eseguire il job in modalità verbose, aggiungi `"__verbose__": true` alle extravars. Richiede l'opzione di ruolo `allowVerboseMode`, altrimenti l'avvio risponde `403`.

Dalla 7.13.0 `"__check__": true` nelle extravars esegue il job in [modalità check](../jobs/actions.html#check-mode), una simulazione, e il job contiene allora `check_mode: 1`. Richiede l'opzione di ruolo `allowCheckMode`, altrimenti l'avvio risponde `403`. Un modulo Rundeck o Jenkins risponde `400`, e con un template di AWX o Semaphore senza modalità check il job fallisce invece di essere eseguito davvero. Su un modulo con un campo `__check__`, decide quel campo.

`GET /api/v2/job/check-mode?form=<name>` dice in anticipo se un modulo ha una modalità check: `{ "available": true }`, oppure il motivo per cui non ce l'ha, come `{ "available": false, "reason": "runner", "name": "Jenkins" }`.

Dalla 7.14.0 `GET /api/v2/job/form-history?form=<name>` dice come sono andate le esecuzioni di un modulo: `{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }`. `usual` è la durata abituale in secondi, o `null` finché nessuna esecuzione la indica. `runs` e `succeeded` contano gli ultimi `days` giorni, o tutte le esecuzioni quando `days` è `0`. `last` contiene le ultime cinque esecuzioni che puoi vedere.

---

## Carica un file

Un modulo con un campo file ha bisogno che prima venga caricato il file. Invialo come parte multipart `file` a `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

La risposta descrive l'upload salvato:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Passalo invariato nei `files` dell'avvio, sotto il nome del campo file: `"files": { "firmware": { ... } }`. Il server lo verifica sul proprio disco (vedi [Caricamento di file](../launch-validation/file-uploads.html)).

---

## Segui il job

Leggi il job tramite il suo ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

Il job contiene il suo `status`, le sue `extravars` (anche come `payload`, lo stesso oggetto), i suoi `subjobs` e il suo `output`. L'output è HTML con i colori della pagina del job; aggiungi `?text=true` per il testo semplice, adatto a uno script o a un log:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

Dalla 7.10.0 `?output=false` esclude l'output, per uno script che attende soltanto lo stato.

Il suo `status` è `running` mentre è in esecuzione, `approve` mentre attende un'approvazione, e `paused` mentre è [in pausa](#pause-and-resume).

Un job termina con uno di questi:

| Stato | Significato |
|---|---|
| `success` | Il job è terminato senza errori |
| `failed` | Il job è fallito |
| `warning` | Il playbook è terminato ma [richiede attenzione](../jobs/statuses.html#a-job-that-needs-attention) (dalla 7.8.0, con il motivo in `status_message`), o un job multistep è terminato, ma un passo con `continue` impostato è fallito lungo il percorso |
| `aborted` | Il job è stato interrotto |
| `rejected` | L'approvazione è stata rifiutata, quindi ciò che la attendeva non è stato eseguito |
| `abandoned` | Il processo che seguiva il job si è fermato (un riavvio, un container sostituito) e il job è stato abbandonato |

Un job in esecuzione su un runner quando è stato abbandonato può comunque terminare con il suo esito reale, se quel runner lo porta a termine.

Dalla 7.10.0 il job contiene anche la sua pausa, che la pagina del job legge:

| Campo | Significato |
|---|---|
| `pause_requested` | `1` mentre una pausa è richiesta e non ancora raggiunta, altrimenti `0` |
| `paused_by` | L'utente che ha richiesto la pausa, finché il job non riprende |
| `paused_at` | Quando il job ha raggiunto la pausa, `null` una volta ripreso |
| `paused_seconds` | I secondi delle sue pause precedenti, che la sua durata non conta |
| `ran_before_pause` | I secondi in cui ha girato fino alla pausa, `null` finché lo è `paused_at` |
| `resume_refused` | Solo su un job `paused`: perché non può proseguire (resta solo l'interruzione), o `null` se può |

Un record dell'elenco dei job contiene anche `paused_at`, `paused_seconds` e `ran_before_pause`.

---

## Trova i job

`GET /api/v2/job` elenca prima i job più recenti, come `{ "count": ..., "records": [ ... ] }`. Questi parametri di query lo restringono:

| Parametro | Significato |
|---|---|
| `records` | Quanti job, `1000` per impostazione predefinita e `5000` al massimo. Fino alla 7.13 `JOBS_LIST_SIZE` impostava il valore predefinito, e uno più alto il massimo. |
| `user`, `user_type` | Solo i job di questo utente. `user_type` è `local` se omesso (`ldap`, `azuread`, `oidc` per gli altri). |
| `runner` | Solo i job eseguiti su questo runner |
| `stored_job` | Solo i job avviati dal job salvato con questo ID (dalla 7.7.0) |
| `schedule` | Solo i job avviati dalla pianificazione con questo ID (dalla 7.8.0) |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Un utente vede i propri job e i job che attendono un'approvazione che può dare. Un admin, o un ruolo con l'opzione `showAllJobLogs` o `manageAllJobs`, vede tutti i job. Un record contiene il riepilogo del job (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); leggi il job stesso per le sue extravars e il suo output.

Dalla 7.14.0 `GET /api/v2/job/list` legge tutti i job conservati, una pagina alla volta, come fa la pagina Job: `limit` (20 per impostazione predefinita, 500 al massimo) e `offset` scelgono la pagina, `status` tiene un solo stato, e `sort` e `dir` la ordinano. La sua risposta ha il `total`, i `records` della pagina e gli `steps` dei suoi job multistep. `GET /api/v2/job/counts` conta i job di ogni stato.

`GET /api/v2/job/approvals` risponde con un numero: quanti job attendono un'approvazione che l'utente può dare e su cui non ha ancora votato. Dalla 7.12.0 anche `GET /api/v2/job/paused` risponde con un numero: quanti job in pausa l'utente vede sotto **Job > In pausa**.

---

## Altro su un job

Questi endpoint leggono altre informazioni su un job:

| Chiamata | Cosa restituisce |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | I valori dei campi con cui il job è stato avviato, come li conteneva il modulo. Valgono gli stessi permessi di un rilancio: un tuo job (o qualsiasi job per un admin o un ruolo con `manageAllJobs`), un modulo che consente il rilancio, e l'opzione di ruolo `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Gli eventi strutturati di un job playbook (dalla 7.3.0, per un playbook su un runner AnsibleForms 7.3.0 o successivo): ogni play, task, risultato per host e il recap, con il loro `order`, `type`, `play`, `task`, `host`, `duration` e `time` |
| `GET /api/v2/job/{id}/events/{order}` | Uno di questi eventi con il suo `result` completo, come lo mostra la finestra **Risultato del task**; `400` quando `order` non è un numero intero, `404` quando il job non ha un evento del genere |
| `GET /api/v2/job/{id}/node/{nodeId}` | Un nodo di un job workflow: `{ "node", "job", "extravars", "artifacts" }`, dove `job` è l'ID del job del nodo, o `null` quando il nodo non è stato eseguito. |
| `GET /api/v2/job/{id}/votes` | Dalla 7.12.0, i voti sulle approvazioni del job, dal più vecchio: `user`, `user_type`, `vote` (`approve` o `reject`), `comment`, `created_at`, il `title` dell'approvazione e `round` (un id condiviso dai voti di una stessa approvazione). Un voto di un [delegato](../profile/approvals/delegating.html) ha anche `on_behalf_of`, l'utente per cui conta, e `on_behalf_via`, il gruppo o il ruolo da cui è venuto |
| `GET /api/v2/job/{id}/relaunch-options` | Dalla 7.7.0, ciò che un rilancio può essere oltre a quello completo: `{ "failedHosts", "fromFailedNode" }` (vedi sotto); `403` per un utente che non può rilanciare il job |

---

## Altre azioni

Questi endpoint agiscono su un job esistente:

| Chiamata | Azione |
|---|---|
| `POST /api/v2/job/{id}/abort` | Interrompe un job in esecuzione o in pausa, o un job di workflow in attesa a un nodo di approvazione. Dalla 7.14.0 un job di un modulo con `abortable: false` risponde `403`, a meno che tu non sia un admin |
| `POST /api/v2/job/{id}/pause` | Mette in pausa un job di playbook o di workflow in esecuzione dopo il passo corrente (vedi [Mettere in pausa e riprendere](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Riprende un job in pausa, o annulla una pausa non ancora raggiunta |
| `POST /api/v2/job/{id}/relaunch` | Rilancia un job, così come è stato eseguito o con modifiche (vedi [Rilancio](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Approva un job che attende approvazione (vedi [Approvare e rifiutare](#approve-and-reject)); un tuo job risponde `403`, a meno che la sua approvazione non imposti `allowSelf: true` o tu sia un admin |
| `POST /api/v2/job/{id}/reject` | Rifiuta un job che attende approvazione |
| `GET /api/v2/job/{id}/download` | Scarica l'output del job |
| `DELETE /api/v2/job/{id}` | Elimina un job |

Interruzione, approvazione, rifiuto ed eliminazione rispondono con un messaggio, e un rilancio anche con l'ID del nuovo job:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Aggiungi `?verbose=true` a un rilancio per eseguire il nuovo job in modalità verbose, con l'opzione di ruolo `allowVerboseMode`. Un job che è nello stato sbagliato per l'azione, per esempio l'interruzione di un job già terminato, risponde `409`. Il rilancio di un job eseguito in modalità check è una simulazione senza chiederlo.

### Approvare e rifiutare

Dalla 7.12.0 entrambe le chiamate accettano un corpo facoltativo, con un commento e, per un [delegato](../profile/approvals/delegating.html) di più utenti, per chi è il voto:

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

Una sola approvazione può non bastare. Finché il job è ancora in attesa, la risposta contiene `"waiting": true`:

| L'approvazione | La risposta contiene anche |
|---|---|
| Richiede altri approvatori | `approvals`, quanti hanno approvato, e `required`, quanti devono farlo |
| Ha una fase successiva | `stage`, il numero della fase che inizia, e `stages`, quante sono in tutto |

Un secondo voto sulla stessa approvazione riceve `409`, e un utente che non è un approvatore della fase corrente riceve `403`.

### Rilanciare una parte di un job

Dalla 7.7.0 il body di un rilancio può chiedere solo una parte del job, con uno di due flag, mai entrambi:

| Body | Il nuovo job |
|---|---|
| `{ "failedHostsOnly": true }` | Gira solo sugli host su cui il job è fallito, come fa **Sugli host falliti** (vedi [Rilanciare sugli host falliti](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Rilancia un job di workflow fallito dal suo nodo fallito (vedi [Rilanciare dal nodo fallito](../workflows/running.html#relaunch-from-the-failed-node)) |

Ciascun flag va con o senza `values`. Una riesecuzione sugli host falliti risponde anche con gli host:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Un job senza host falliti da rieseguire, o che non può essere rilanciato dal suo nodo fallito, risponde `400` con il motivo. Anche i due flag insieme rispondono `400`.

Per sapere in anticipo quale flag accetta un job, `GET /api/v2/job/{id}/relaunch-options` risponde come lo legge la pagina del job:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` è `null` quando il job non offre una riesecuzione sui suoi host falliti, anche quando è fallito su tutti gli host, e `fromFailedNode` è `true` per un job di workflow fallito che può essere eseguito di nuovo dal suo nodo fallito. `GET /api/v2/job/{id}` contiene la stessa risposta come `relaunchOptions` per un job terminato, `null` per un utente che non può rilanciarlo.

### Mettere in pausa e riprendere

Dalla 7.10.0 due chiamate senza body fermano un job tra due passi e lo lasciano proseguire (vedi [Mettere in pausa i job](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Una pausa risponde appena è richiesta: il job finisce il suo task (un playbook) o i suoi nodi in esecuzione (un workflow), poi il suo `status` è `paused`. Una ripresa inviata prima annulla la pausa, e la sua risposta lo dice con `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Entrambe sono per il proprietario del job, un admin o un ruolo con `manageAllJobs`, non solo `showAllJobLogs`. L'`abortable: false` di un modulo rifiuta solo l'interruzione dei suoi job, non la loro pausa o ripresa.

Rifiutano con queste risposte:

| Risposta | Quando |
|---|---|
| `403` | Il job è di un altro utente, e non sei admin e non hai `manageAllJobs` |
| `404` | Nessun job ha questo ID |
| `409` su una pausa | Il job non può andare in pausa, non è in esecuzione, o una pausa o un'interruzione è già richiesta |
| `409` su una ripresa | Il job non è in pausa, o non può proseguire: il messaggio dice perché, e resta solo l'interruzione |

Solo un playbook su un runner AnsibleForms e un job di workflow autonomo possono andare in pausa. Un job di AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins, un multistep e un workflow annidato in un altro rispondono `409`: interrompili invece.
