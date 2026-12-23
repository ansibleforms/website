---
layout: default
title: "Modifica nel designer"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Modifica nel designer
{: .no_toc }

Disegnare un workflow, e provarlo senza eseguire nulla
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La sezione Workflow

**Designer > Workflow** elenca i file di workflow in un esploratore dei file, con le schede YAML, Visuale e Anteprima di ogni sezione del [designer](../designer/).

- **Nuovo workflow** nella barra degli strumenti crea un file di workflow, con un workflow vuoto da cui partire.
- **YAML** mostra il file così com'è scritto. I commenti e l'ordine delle chiavi vengono mantenuti anche dalle altre schede.
- **Visuale** disegna ogni workflow del file come un grafo, con il nome e la descrizione sotto. Un file con due workflow li mostra entrambi, uno sotto l'altro, ognuno con **Rimuovi workflow**.
- **Anteprima** è una prova a vuoto del workflow: vedi [Provarlo](#trying-it-out).

I problemi sono elencati sopra il grafo, ognuno con un link che apre lo YAML alla sua riga: un collegamento a un nodo che non esiste, un ciclo, un playbook, inventario, credenziale, runner o repository che il designer non conosce.

---

## Il grafo

Il grafo si legge da sinistra a destra, da **START** agli ultimi nodi. Ogni nodo mostra il suo identificatore e, sotto, cosa esegue; i collegamenti sono colorati in base a ciò che li fa scattare, come dice la legenda dentro il grafo: in caso di successo, in caso di errore, sempre e, dalla 7.12.0, su condizione. Al passaggio del mouse un collegamento condizionale mostra la sua condizione.

- **Fai clic su START** per aggiungere un primo nodo: un nodo senza genitore, che gira appena parte il workflow.
- **Fai clic su un nodo** per modificarlo.
- **Fai clic su un collegamento** per cambiare ciò che lo fa scattare, con la condizione di uno condizionale, o per rimuoverlo.

---

## Aggiungere un nodo

Un nuovo nodo si aggiunge con una procedura guidata. Fai clic su START per il primo, o su un nodo e, nella sua scheda **Esegue dopo di sé**, su un pulsante sotto **Collega a un nuovo nodo:**: **In caso di successo**, **In caso di errore**, **Sempre** o **Su condizione**.

1. **Cosa esegue**: l'identificatore del nodo, **Esegue** (che tipo di nodo è e, per un nodo playbook, dove gira) e cosa esegue: un playbook o un template o job, un workflow, un'approvazione, o un repository. Un'approvazione ha il suo **Timeout (secondi)**, **Approvazioni richieste** e **Alla scadenza**; gli altri la condizione (**Gira quando**) e **Valori da** (vedi [Le chiavi proprie di AnsibleForms](file.html#ansibleforms-own-keys) e [Dove gira un nodo](#where-a-node-runs)).
2. **Come viene eseguito**, per un nodo che esegue un playbook, un template o un job: le impostazioni di esecuzione (vedi [il file di workflow](file.html#run-settings)). Sono, per un nodo playbook, il **Repository** da cui gira il suo playbook (con più repository di playbook; **Repository di questo workflow (name)** è quello in cui si trova il file del workflow), l'inventario, le credenziali, il limite, i tag, la verbosità, la modalità check e diff.
3. **Dove va**: il nodo dopo il quale gira, in quale caso, con la condizione di un collegamento **Su condizione**, e **Tutti i genitori devono convergere**.

**Crea** aggiunge il nodo allo YAML.

---

## Dove gira un nodo

**Esegue** dice cosa esegue un nodo e dove, in un unico elenco: **Playbook su un runner AnsibleForms**, **Template su AWX**, **Template su Semaphore**, **Job su Rundeck**, **Job su Jenkins**, poi **Workflow**, **Approvazione** e **Pull di repository**.

| Esegue | Il campo sotto | Runner |
|---|---|---|
| **Playbook su un runner AnsibleForms** | **Playbook**: un playbook del designer | **Il runner predefinito**, oppure un runner AnsibleForms per nome |
| **Template su AWX** (AAP e Ascender compresi) | **Template**: il nome del template, digitato | i runner AWX, ognuno con la sua variante |
| **Template su Semaphore** | **Template**: il nome del template, digitato | i runner Semaphore |
| **Job su Rundeck** | **Job**: il nome del job, digitato | i runner Rundeck |
| **Job su Jenkins** | **Job**: il nome del job, digitato | i runner Jenkins |

- **Playbook su un runner AnsibleForms** è sempre proposto; gli altri solo quando l'istanza ha un [runner](../runners.html) di quel tipo.
- **Runner** elenca solo i runner di quel tipo, con quello predefinito contrassegnato e preselezionato (o il primo per nome).
- Scegliere un altro posto azzera ciò che il nodo esegue, che va quindi scelto di nuovo.
- Un nodo il cui runner non è noto al designer mostra **Template o job su** quel runner.

Il file di workflow non cambia: un nodo del genere è un nodo `job_template` con un `runner:` (vedi [Le chiavi proprie di AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Modificare un nodo

Un clic su un nodo apre la sua finestra di dialogo, in quattro schede, tre per un nodo che non esegue playbook, template o job:

| Scheda | Cosa contiene |
|---|---|
| **Cosa esegue** | L'identificatore, **Esegue**, cosa esegue, il runner di un playbook, template o job, **Gira quando** e **Valori da**; per un'approvazione il suo timeout e le approvazioni richieste |
| **Come viene eseguito** | Le impostazioni di esecuzione, con il **Repository** di un nodo playbook; le credenziali si scelgono da un elenco, ognuna aggiunta appena viene scelta |
| **Esegue dopo** | I collegamenti verso il nodo, e **Tutti i genitori devono convergere** |
| **Esegue dopo di sé** | I collegamenti in uscita, con **Collega a un nodo esistente:** e **Collega a un nuovo nodo:** |

**Mostra in YAML** apre lo YAML sul nodo, e **Rimuovi nodo** lo rimuove insieme ai suoi collegamenti. Ogni modifica viene scritta subito nello YAML; **Salva** salva il file.

---

## Provarlo

La scheda **Anteprima** fa scorrere il workflow senza avviare nulla, secondo le regole di AWX. Ogni nodo parte come riuscito. Fai clic su un nodo per farlo fallire, e fai di nuovo clic per farlo riuscire; il grafo mostra allora quali nodi verrebbero eseguiti, quali no, e se il workflow fallirebbe. Un collegamento condizionale parte come non corrispondente; fai clic su di esso per passarlo a **corrisponde** e viceversa. **Ripristina** fa riuscire di nuovo tutti i nodi.
