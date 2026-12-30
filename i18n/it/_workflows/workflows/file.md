---
layout: default
title: "Il file di workflow"
nav_order: 2
translated_from: b5663bdfc3255e414cf79ae523ba86f8c6d33d9b
---

# Il file di workflow
{: .no_toc }

La sintassi dei workflow, i tipi di nodo e le impostazioni di esecuzione di ogni nodo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Dove si trovano i file di workflow

I file di workflow sono file YAML nella cartella locale dei workflow e in ogni repository usato per i workflow.

- **La cartella locale** è [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), per impostazione predefinita `workflows` sotto la cartella persistente.
- **Un repository** con **Usare per i workflow?** attivo viene letto per intero, quindi i suoi file di workflow possono stare in qualsiasi cartella. Il designer li salva di nuovo nel repository, e **Push** li invia al remoto.

Viene letto ogni file YAML che contiene `controller_workflows` o `workflow_job_templates`, fino a sei livelli di cartelle, e un file può contenere più workflow. Un file usa una sola delle due chiavi: uno con entrambe non viene letto. Un modulo indica un workflow con il suo `name`, quindi mantieni i nomi univoci: quando due workflow hanno lo stesso nome, un job che lo esegue fallisce e chiede di rinominarne uno.

---

## La sintassi

Un file di workflow si scrive con la sintassi di un'esportazione di AWX, con i workflow sotto `controller_workflows:` e i loro nodi sotto `related.workflow_nodes`. Un file esportato da AWX, sotto `workflow_job_templates:`, viene letto così com'è:

```yaml
controller_workflows:
  - name: deploy-app
    description: Builds, approves and deploys the application
    extra_vars:
      app_name: orders-api
    related:
      workflow_nodes:
        - identifier: build
          unified_job_template:
            name: build.yaml
            type: job_template
          inventory:
            name: staging
          related:
            credentials:
              - name: deploy-ssh
            success_nodes:
              - identifier: approve
            failure_nodes:
              - identifier: notify
        - identifier: approve
          unified_job_template:
            name: Approve the deploy
            type: workflow_approval_template
            timeout: 3600
          related:
            success_nodes:
              - identifier: deploy
        - identifier: deploy
          unified_job_template:
            name: deploy.yaml
            type: job_template
          inventory:
            name: production
          limit: web
          job_tags: deploy
        - identifier: notify
          unified_job_template:
            name: notify.yaml
            type: job_template
```

Viene letta anche la struttura della collection `awx.awx`: `workflow_nodes` direttamente sotto il workflow, e nomi scritti come semplici stringhe (`inventory: staging`) invece che come mappe (`inventory: {name: staging}`).

### Il workflow

Una voce di workflow ha alcune chiavi proprie, accanto ai suoi nodi:

| Chiave | Cos'è |
|---|---|
| `name` | Il nome del workflow, quello indicato da `workflow:` in un modulo |
| `description` | A cosa serve, mostrato nel designer |
| `extra_vars` | Variabili che ogni nodo riceve; i valori del modulo prevalgono su di esse |
| `related.workflow_nodes` | I nodi |

### Un nodo

Ogni nodo ha un identificatore, ciò che esegue e i suoi collegamenti:

| Chiave | Cos'è |
|---|---|
| `identifier` | L'id del nodo: lettere, cifre, punti, trattini, due punti e trattini bassi, univoco nel workflow |
| `unified_job_template.type` | Cosa esegue il nodo: vedi [tipi di nodo](#node-types) |
| `unified_job_template.name` | Il playbook, workflow, approvazione o repository che esegue |
| `related.success_nodes` | I nodi che girano quando questo riesce |
| `related.failure_nodes` | I nodi che girano quando questo fallisce |
| `related.always_nodes` | I nodi che girano quando questo è terminato, in ogni caso |
| `related.condition_nodes` | I nodi che girano quando un valore passato da questo corrisponde: vedi [collegamenti condizionali](#conditional-links) |
| `all_parents_must_converge` | `true`: il nodo attende che scattino tutti i collegamenti verso di esso, non uno solo |

I collegamenti devono andare in avanti: un workflow i cui collegamenti formano un ciclo non gira.

### Collegamenti condizionali

Dalla 7.12.0 un collegamento può dipendere anche da ciò che il suo nodo ha passato con `set_stats`, come i collegamenti condizionali di Ascender:

```yaml
- identifier: build
  unified_job_template:
    name: build.yaml
    type: job_template
  related:
    condition_nodes:
      - identifier: deploy-prod      # gira quando build ha passato target_env: prod
        trigger: success
        artifact_key: target_env
        operator: eq
        expected_value: prod
      - identifier: deploy-test      # gira quando ha passato un altro valore
        artifact_key: target_env
        operator: ne
        expected_value: prod
```

Ogni voce nomina il nodo a cui porta e la sua condizione:

| Chiave | Cos'è |
|---|---|
| `identifier` | Il nodo a cui porta il collegamento; un nodo ha al massimo un collegamento verso un altro, condizionale o no |
| `trigger` | L'esito che attende: `success` (il valore predefinito), `failure` o `always` |
| `artifact_key` | La chiave passata dal nodo, obbligatoria. Una che non ha passato non corrisponde mai, nemmeno per `ne` |
| `operator` | `eq`, uguale (il valore predefinito), o `ne`, diverso |
| `expected_value` | Il valore, letto prima come JSON, così `true`, `3` o `["a"]` corrispondono con il loro tipo, altrimenti confrontato come testo |

Un collegamento la cui condizione non è soddisfatta dice perché sotto il suo nodo nell'output, per esempio `skipping: [deploy-prod] target_env ≠ prod`. Un nodo che nessun collegamento raggiunge non gira.

---

## Tipi di nodo

Un nodo esegue una di quattro cose, con i nomi che usa AWX:

| Tipo | Cosa esegue il nodo |
|---|---|
| `job_template` | Uno dei playbook del designer, come job a sé su un runner AnsibleForms; oppure, con `runner:`, il template o job di quel runner |
| `workflow_job_template` | Un altro workflow, come job di workflow figlio; i workflow si annidano fino a cinque livelli |
| `workflow_approval_template` | Un'approvazione: il job di workflow attende finché qualcuno la approva o la rifiuta |
| `project` | Un pull del repository indicato (l'aggiornamento di progetto di AWX) |

Un nodo di approvazione accetta qualche chiave in più, sotto il suo `unified_job_template`:

| Chiave | Cos'è |
|---|---|
| `description` | Il messaggio dell'approvazione |
| `timeout` | Quanto attende, in secondi; `0` o nessuno: il `timeout` dell'approvazione del modulo, e senza quello attende tutto il tempo necessario o, dalla 7.14.0, fino al [limite di tempo](../forms/approval.html#a-time-limit) dell'istanza |
| `required_approvals` | Quanti utenti diversi devono approvare (dalla 7.12.0); nessuno: il `required` dell'approvazione del modulo, altrimenti uno |
| `on_timeout` | Cosa fa una scadenza (dalla 7.12.0): `approve`, o `deny`, che fa fallire il nodo; nessuno: l'`onTimeout` dell'approvazione del modulo |

Un solo rifiuto fa fallire il nodo, e il workflow prosegue lungo i suoi collegamenti. Quando l'approvazione del modulo ha delle fasi, decidono queste al posto di queste chiavi (vedi [Approvazioni](running.html#approvals)).

---

## Impostazioni di esecuzione

Un nodo `job_template` accetta le impostazioni di un nodo AWX, sul nodo stesso:

| Chiave | Cosa fa |
|---|---|
| `inventory` | L'inventario su cui gira il playbook, per nome, come `inventory:` in un modulo |
| `related.credentials` | Le credenziali: ognuna arriva al playbook con il proprio nome, e la prima di tipo *SSH* è anche il login con cui si connette ansible. Una di tipo vault apre solo i vault |
| `limit` | Gira solo su questi host (`--limit`) |
| `job_tags` | Esegue solo i task con questi tag (`--tags`) |
| `skip_tags` | Salta i task con questi tag (`--skip-tags`) |
| `verbosity` | Da `0` a `5`: il numero di `-v` |
| `diff_mode` | `true`: mostra le modifiche (`--diff`) |
| `job_type` | `check`: una prova a vuoto (`--check`); `run` o niente: un'esecuzione reale |
| `extra_data` | Variabili che riceve questo nodo, sotto le `extra_vars` del workflow e i valori del modulo |

Il job del nodo riceve i valori del modulo come extra vars. I valori del modulo prevalgono sulle `extra_vars` del workflow, che prevalgono sull'`extra_data` del nodo, come fanno in AWX le risposte di un survey.

---

## Le chiavi proprie di AnsibleForms

Quattro chiavi di un nodo sono proprie di AnsibleForms, e AWX le ignora, così un workflow può fare ciò che fa un modulo multistep:

| Chiave | Cosa fa |
|---|---|
| `runner` | Su un nodo `job_template`, esegue il template o job di quel runner invece di un playbook del designer: AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins. Un runner AnsibleForms esegue lì il playbook del nodo. Un workflow può mescolarli. |
| `playbook_repository` | Su un nodo playbook, il repository da cui gira il suo playbook, dalla sua radice, come il `playbookRepository` di un modulo (dalla 7.8.0): il playbook del nodo si indica allora da quella radice (`playbooks/site.yml`). `__self__` è il repository in cui si trova il file del workflow. Vedi [Un repository nella struttura propria di Ansible](../repositories/ansible-layout.html) |
| `if_extra_var` | Il nodo gira solo quando questa extra var del job, come un campo del modulo, è `true`, come l'`ifExtraVar` di un passo multistep. Se non è soddisfatta, il nodo viene saltato, e ciò che lo segue gira come dopo un successo. Non su un nodo di approvazione, che gira sempre. |
| `extra_vars_key` | Il nodo riceve solo questa chiave delle extra vars, con l'utente copiato dentro, come la `key` di un passo multistep |

Su un runner di template, `unified_job_template.name` è il template o job da eseguire, e `limit`, `job_tags`, modalità check e modalità diff del nodo vengono passati come li passerebbe un modulo del tipo di quel runner. Una `verbosity` sopra `0` attiva il `verbose` del modulo, e `skip_tags` non viene passato. Solo un runner AWX (AWX, AAP o Ascender) riceve l'inventario del nodo, e le credenziali come sue credenziali AWX; Semaphore, Rundeck e Jenkins ricevono le credenziali come le `credentials` di un modulo.
