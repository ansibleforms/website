---
layout: default
title: "Azioni sui job"
parent: "Job"
nav_order: 4
translated_from: 9acb0180b32f743a682431307259023dc8686b28
---

# Azioni sui job
{: .no_toc }

Avviare, interrompere, rilanciare, approvare o rifiutare, ed eliminare un job
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Avviare un job

Ogni job parte da un modulo. Aprilo dalla pagina **Moduli**, compila i campi e premi **Invia** (passo per passo in [Avviare un modulo](../launching-a-form.html)):

1. Il modulo viene validato nel browser, e i valori dei campi vengono inviati al server.
2. Il server crea il job e ne restituisce il numero; vengono eseguite le azioni [`onSubmit`](../forms/job-status-action.html) del modulo.
3. L'output del job compare sotto il modulo e si aggiorna ogni due secondi finché il job non termina.

Il job compare anche nella pagina **Job**, dove puoi seguirlo in seguito.

### Chi può avviare un modulo

Un modulo è elencato, e si può avviare, per gli utenti che hanno uno dei [ruoli](../repositories/roles.html) della sua lista `roles`. Il ruolo `default`, che ogni utente ha, rende un modulo disponibile a chiunque possa accedere.

### Prima di inviare

La barra sopra i campi offre alcuni strumenti, ognuno visibile solo quando il tuo ruolo lo consente:

| Pulsante | Cosa fa | Opzione di ruolo |
|---|---|---|
| **Cronologia** | Mostra quanto dura di solito il modulo, quanto spesso riesce e le sue ultime esecuzioni, dalla 7.14.0 (vedi [Cronologia del modulo](#form-history)) | nessuna |
| **Variabili extra** | Mostra in anteprima le extravars che il job riceverà, mentre compili i campi | `showExtravars` |
| **verbose** | Esegue il job in modalità verbose | `allowVerboseMode` |
| **check mode** | Esegue il job come simulazione, dalla 7.13.0 (vedi [Modalità check](#check-mode)) | `allowCheckMode` |
| **Carica da archivio** | Compila i campi da un [job salvato](stored-jobs.html) | `allowStoredJobs` |
| **Ricarica** | Carica di nuovo il modulo, con i suoi valori predefiniti | nessuna |

### Cronologia del modulo

Dalla 7.14.0 il pulsante **Cronologia**, accanto a **Preferito**, apre una scheda che dice come sono andate le esecuzioni del modulo:

* **Durata abituale**: la durata mediana delle sue ultime 50 esecuzioni riuscite, mostrata dalla prima. Il tempo in cui un'esecuzione era in pausa o attendeva un'approvazione non conta, e un workflow con approvazioni proprie viene escluso.
* **Tasso di riuscita**: quante delle sue esecuzioni sono riuscite, nei giorni per cui i job vengono conservati ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Ultime esecuzioni**: le ultime cinque che puoi vedere, ognuna porta al suo job, e **Vedi tutte le esecuzioni in Job** per le altre. Un ruolo senza `showJobs` non le vede.

I due valori contano le esecuzioni di tutti, senza nominare nessuno, ed escludono quelle in [modalità check](#check-mode).

### Modalità check

Dalla 7.13.0 l'interruttore **check mode**, a destra di **verbose**, esegue il modulo come simulazione: non viene modificato nulla, e l'output mostra il diff di ciò che cambierebbe.

* **Dove si applica**: a **Invia**, **Esegui più tardi (una volta)** e **Pianifica (ricorrente)**, dove ogni esecuzione della pianificazione è allora una simulazione. Lo sono anche ogni passo di un multistep e ogni nodo di un workflow, ma un nodo di progetto aggiorna comunque il suo repository.
* **Dove no**: l'interruttore è disattivato, con il motivo nel suo tooltip, per Rundeck e Jenkins, i template di workflow di AWX, i template di AWX senza **Prompt on launch** per il tipo di job, e i template di Semaphore che non sono di Ansible. Una simulazione richiesta lì comunque viene rifiutata o fallisce; non diventa mai un'esecuzione reale.
* **Quando decide il modulo**: un modulo con `check: true` o un campo `__check__` non mostra l'interruttore.
* **Come riconoscerla**: la pagina del job mostra un badge **Modalità check**, e l'elenco dei job aggiunge `(check)` al tipo di job.

### Scelte al momento dell'avvio

Un modulo può permettere ai suoi utenti di scegliere alcune opzioni di Ansible quando lo avviano, dichiarando un campo con un nome riservato. Il valore del campo prevale allora sull'impostazione del modulo stesso:

| Nome del campo | Prevale su | Tipo di campo tipico |
|---|---|---|
| `__check__` | La modalità check, una prova a vuoto che non modifica nulla | `checkbox` |
| `__diff__` | La modalità diff, che mostra cosa cambierebbe | `checkbox` |
| `__limit__` | Gli host su cui gira il playbook | `text` o `enum` |
| `__tags__` | I tag da eseguire | `text` o `enum` |
| `__inventory__` | L'inventario | `enum` |
| `__playbook__`, `__template__` | Il playbook, o il template AWX / AAP | `enum` |

Per esempio, un modulo che offre una prova a vuoto e un limite sugli host:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

Il server accetta questi nomi solo da un modulo che li dichiara come campi, quindi un avvio dall'API non può aggiungerli da solo. Le proprietà su cui prevalgono sono descritte in [Moduli Ansible](../forms/ansible.html) e [Moduli AWX](../forms/awx.html). Dalla 7.13.0 `__check__: true` è l'eccezione: su un modulo senza quel campo, chiede la [modalità check](#check-mode).

### Cosa può bloccare un avvio

Un avvio non diventa sempre subito un job in esecuzione:

* **Campi non validi** : il modulo non viene inviato, e ogni campo che non supera la validazione mostra il motivo. Con [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid), **Invia** è disattivato finché non sono validi (dalla 7.13.0).
* **Validazione all'avvio** : con la [validazione all'avvio](../launch-validation/) impostata su `enforce`, il server controlla di nuovo i valori e rifiuta un avvio che viola le regole del modulo.
* **Approvazione** : un modulo con un [punto di approvazione](../forms/approval.html) crea il job, che poi resta in attesa con stato `approve`; vedi [Approvare o rifiutare un job](#approve-or-reject-a-job).

Quando il job termina, le [notifiche](../notifications/jobs.html) del modulo inviano le loro email e i messaggi sui canali, e vengono eseguite le sue azioni sullo stato del job.

### Altri modi per avviare un job

Un modulo può avviare un job anche senza che una persona prema **Invia**:

| Avviato da | Come | Pagina |
|---|---|---|
| Esecuzione posticipata o pianificazione cron | **Esegui più tardi (una volta)** o **Pianifica (ricorrente)** accanto a **Invia** | [Pianificazioni](schedules.html) |
| Uno script o una pipeline | `POST /api/v2/job` con un token API | [Job nella REST API](../api/jobs.html) |
| Un agente IA | Lo strumento `launch_job` del server MCP | [Strumenti MCP](../mcp/tools.html) |
| Una conversazione | L'assistente chat compila il modulo e lo avvia | [Assistente chat](../chat/) |
| Un job precedente | **Rilancia**, più sotto | [Rilanciare un job](#relaunch-a-job) |

---

## Interrompere un job

**Interrompi** nel menu della riga (⋮) dell'elenco, o **Interrompi job** nella pagina del job, ferma un job con stato `running` o `paused`, e dalla 7.14.0 un workflow in attesa a uno dei suoi nodi di approvazione. Dopo la conferma, AnsibleForms contrassegna il job per l'interruzione:

* **Un playbook**: il [runner AnsibleForms](../rte/runner/) ferma il container del job, il runner Node il processo del playbook con i suoi fork, e il job termina come `aborted` (`Playbook was aborted by the operator`). Un job ancora in attesa di un runner viene interrotto prima di partire.
* **Un job di template** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms chiede al runner di annullare o fermare il job, e il job termina come `aborted`. Quando il runner rifiuta, l'output mostra `Abort request denied`, seguito da `reverting abort request`, e il job continua a girare. Una build Jenkins ancora in coda viene tolta dalla coda.
* **`workflow`**: i job dei nodi in esecuzione vengono interrotti e non parte più nulla (vedi [Eseguire un workflow](../workflows/running.html#abort)).
* **`multistep`**: viene interrotto anche il passo in esecuzione, i passi non ancora iniziati vengono saltati (`skipping: [Abort is requested]`), e il job principale termina come `aborted`.

Puoi interrompere i tuoi job; un amministratore, o dalla 7.3.0 un utente il cui ruolo imposta `manageAllJobs`, può interrompere qualsiasi job. `showAllJobLogs` permette a un utente di vedere i job degli altri utenti, non di interromperli.

Un modulo con `abortable: false` impedisce di interrompere i suoi job. Dalla 7.14.0 vale ovunque e per tutti tranne un admin: nessun altro ha un pulsante **Interrompi**, e l'API lo rifiuta con `403`, anche per un ruolo con `manageAllJobs`. Fino alla 7.13 nascondeva solo il pulsante nella pagina del modulo stesso. Decide il modulo com'è ora, anche per un job in esecuzione, e i job di un modulo rimosso o rinominato si interrompono come al solito. Il [limite di tempo di un job in pausa](pausing.html#the-pause-time-limit) vale comunque.

---

## Rilanciare un job

**Rilancia** nel menu della riga (⋮) dell'elenco, o **Rilancia job** nella pagina del job, avvia un nuovo job a partire da uno terminato. È proposto su qualsiasi job che non sia `running`, `paused` o in attesa di approvazione, agli utenti il cui ruolo imposta l'opzione di ruolo `allowJobRelaunch`. Nella pagina del job, **Rilancia job** è un pulsante semplice, o un pulsante diviso con un caret, come l'**Invia** del modulo, quando il job offre una seconda scelta: [sui suoi host falliti](#relaunch-on-the-failed-hosts) o [dal suo nodo fallito](#relaunch-from-the-failed-node). La sua parte principale è sempre il rilancio completo, e il menu della riga dell'elenco offre solo il rilancio completo.

La finestra di dialogo offre:

* **Rilancia**: esegue di nuovo il job con i valori con cui era girato, come nuovo job a tuo nome.
* **Modalità verbosa**: rilancia in modalità verbose; compare con l'opzione di ruolo `allowVerboseMode`.
* **Modifica i valori prima di rilanciare**, poi **Modifica e rilancia**: apre il modulo precompilato con i valori del job, così puoi modificarli prima di inviarlo.

Dalla 7.13.0 anche un job eseguito in [modalità check](#check-mode) viene rilanciato come simulazione, e **Modifica e rilancia** apre il modulo con **check mode** attivo: disattivalo lì per eseguire il modulo davvero.

La build di un ambiente di esecuzione si rilancia solo dalla pagina del suo job, e richiede invece l'opzione di ruolo `allowRteBuild`.

Un rilancio richiede inoltre che il modulo lo consenta (`allowRelaunch`, true per impostazione predefinita) e che il job sia **tuo**, a meno che tu non sia un amministratore o, dalla 7.3.0, abbia `manageAllJobs`; `showAllJobLogs`, che fino alla 7.2 permetteva di rilanciare qualsiasi job, ora non lo fa più. Dalla 7.12.0 il pulsante è in grigio quando il modulo non lo consente, non esiste più o non è disponibile per te, e al passaggio del mouse lo dice. Come un rilancio viene controllato rispetto alle regole del modulo, e perché un modulo con un campo password può rifiutarlo, è descritto in [Rilancio](../launch-validation/relaunching.html).

### Rilanciare sugli host falliti

Dalla 7.7.0 un job fallito su alcuni dei suoi host può essere eseguito di nuovo solo su quegli host, senza toccare gli altri.

Il caret di **Rilancia job** offre allora **Su tutti gli host**, il rilancio completo, e **Sugli host falliti (N)**, dove N sono gli host in cui un task è fallito o che non erano raggiungibili. È proposto su un job terminato di questi tipi:

| Job | I suoi host falliti vengono da | La riesecuzione |
|---|---|---|
| Un playbook su un runner AnsibleForms | Il riepilogo dei suoi [eventi](following.html#recorded-events), altrimenti il `PLAY RECAP` del suo output | Un nuovo job, limitato a quegli host |
| Un job template su AWX, AAP o Ascender | I riepiloghi degli host del job su quel runner | Il rilancio sugli host falliti del prodotto stesso, sul runner su cui il job era girato |

Un job eseguito su un solo host, o fallito su tutti gli host, mantiene il pulsante semplice: rieseguire i suoi host falliti sarebbe il rilancio completo. Un errore lasciato passare da `ignore_errors`, o gestito da un `rescue`, non conta. I job Jenkins, Semaphore e Rundeck, i job workflow e multistep, e i job dei nodi di un workflow non vengono rieseguiti sui loro host falliti.

La riesecuzione è un nuovo job con gli stessi valori del job da cui proviene:

* **Host**: solo gli host falliti, entro il limit del job stesso; una riesecuzione di una riesecuzione resta entro gli host della precedente.
* **Controlli**: la stessa approvazione, la stessa validazione al lancio e gli stessi permessi del rilancio completo.
* **Finestra di dialogo**: elenca gli host prima che tu confermi, senza **Modifica i valori prima di rilanciare**.
* **Pagina del job**: **rilancio di** porta al job, **rieseguito da** riporta **Host falliti**, e **host rieseguiti** li conta; passaci sopra il mouse per leggerne i nomi.
* **Output**: inizia con una riga come `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

Un host fallito il cui nome Ansible leggerebbe come un pattern, con un `*`, un `~` o un `[` per esempio, resta fuori dalla riesecuzione, e l'output lo dice in una riga `[WARNING]`. Su un runner AnsibleForms gli host arrivano ad `ansible-playbook` come file di limit, un host per riga, così un nome host con una virgola o due punti resta un solo host.

### Rilanciare dal nodo fallito

Dalla 7.7.0 un job di workflow fallito può essere eseguito di nuovo dal nodo che è fallito, mantenendo ciò che hanno fatto i nodi precedenti.

Il caret di **Rilancia job** offre allora **Dal primo nodo**, il rilancio completo, e **Dal nodo fallito**. I job di workflow che lo offrono:

| Job di workflow | Dal nodo fallito |
|---|---|
| Un [workflow](../workflows/) di AnsibleForms | I nodi riusciti vengono ripresi, e l'esecuzione parte dal nodo o dai nodi falliti |
| Un job di workflow Ascender | Il rilancio dei nodi falliti di Ascender stesso, sul runner su cui il job era girato |
| Un job di workflow AWX o AAP | Non proposto: solo il rilancio completo |
| Un job [multistep](../forms/multistep.html) (deprecato) | Non proposto: solo il rilancio completo |

Il nuovo job passa per la stessa approvazione, la stessa validazione all'avvio e gli stessi permessi del rilancio completo, e la sua pagina mostra il job di cui è un **rilancio di**, **Nodo fallito** come **rieseguito da**, e i suoi **nodi in attesa**. Quando un workflow di AnsibleForms lo offre, e cosa viene ripreso, è descritto in [Eseguire un workflow](../workflows/running.html#relaunch-from-the-failed-node).

### Rilanciare con dati precompilati

**Modifica e rilancia** apre il modulo con il parametro URL `prefillJobId`, che puoi usare anche in un tuo link:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

Il modulo carica i valori dei campi salvati con il job `61` e mostra `Modulo precompilato con i dati del job precedente #61`. Inviarlo avvia un nuovo job, controllato come qualsiasi altro avvio. La precompilazione segue le stesse regole di un rilancio:

* **I campi password non vengono mai salvati**, quindi non vengono mai precompilati: inseriscili di nuovo. Nemmeno le costanti vengono salvate.
* Serve l'opzione di ruolo `allowJobRelaunch`, e il job deve essere tuo (oppure sei un amministratore o hai `manageAllJobs`).
* Un modulo con `allowRelaunch: false` non può essere rilanciato né precompilato:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

Un job precedente al salvataggio dei valori dei campi non può essere precompilato, e il modulo mostra invece un errore:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Approvare o rifiutare un job

Un job con un [punto di approvazione](../forms/approval.html) si ferma nello stato `approve` e attende. Dalla 7.3.0 lo hanno nel loro elenco solo chi l'ha avviato, i suoi approvatori e gli utenti che possono vedere ogni job.

Vi si risponde con **Esamina approvazione**: fai clic sulla riga del job, usa il menu della riga, o il pulsante nella pagina del job. Viene proposto agli admin e agli approvatori del job: i ruoli che l'approvazione nomina e, dalla 7.12.0, i suoi gruppi, i suoi utenti e i loro [delegati](../profile/approvals/delegating.html). La finestra di dialogo mostra il messaggio dell'approvazione con i valori del job inseriti, il modulo, l'id del job, chi l'ha avviato e quando e, quando si applicano, le approvazioni ricevute finora e quando scade.

* **Approva**: il job prosegue e il suo stato torna a `running`, salvo che gli servano ancora altri approvatori o abbia una fase successiva.
* **Rifiuta**: il job termina come `rejected`, e il suo output registra `rejected by <username>`. In un [workflow](../workflows/running.html#approvals) fallisce solo il nodo di approvazione, e il workflow prosegue.

Dalla 7.12.0 puoi aggiungere un commento, e rispondere da Slack o da un messaggio in Teams, Telegram o nella tua mail: vedi [Rispondere a un'approvazione](../profile/approvals/answering.html), che dice anche chi non può approvare il proprio job.

Un job in attesa di approvazione non si può rilanciare né eliminare dalla pagina Job; prima approvalo o rifiutalo.

---

## Eliminare un job

**Elimina** nel menu della riga (⋮) dell'elenco, o **Elimina job** nella pagina del job, elimina un job con il suo output dopo la conferma. Eliminare un job multistep elimina anche i suoi passi. Per eliminare più job insieme, selezionali nella prima colonna dell'elenco e fai clic su **Elimina (n)** sopra di essa. Puoi eliminare i tuoi job. Gli amministratori e, dalla 7.3.0, gli utenti con l'opzione di ruolo `manageAllJobs` possono eliminare qualsiasi job; `showAllJobLogs` non lo permette più. Un ruolo che imposta `allowJobDeletion: false` non elimina alcun job, nemmeno i propri, così lo storico dei job resta completo. Nella pagina del job il pulsante è nascosto mentre il job è in esecuzione o in interruzione (tranne per gli amministratori e `manageAllJobs`) e mentre attende l'approvazione; nell'elenco, la voce del menu e la casella di selezione sono in grigio per un job che non puoi eliminare.
