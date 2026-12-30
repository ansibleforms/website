---
layout: default
title: "Stati dei job"
parent: "Job"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Stati dei job
{: .no_toc }

Ogni stato che un job può avere, e cosa puoi fare con un job in quello stato
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Gli stati
{: #job-statuses }

AnsibleForms imposta su un job gli stati seguenti. L'elenco mostra ogni stato come un'etichetta colorata:

| Stato | Significato | Cosa puoi fare |
|---|---|---|
| `running` | Il job è in esecuzione, oppure un job approvato o in pausa è ripartito | Seguirne l'output, interromperlo, mettere in pausa un playbook o un workflow |
| `approve` | Il job attende a un [punto di approvazione](../forms/approval.html) prima di girare, prima di un passo di un multistep, o a un nodo di approvazione di un workflow | Approvalo o rifiutalo, se sei uno dei suoi approvatori; dalla 7.14.0 interrompi un workflow a un nodo di approvazione, se puoi interrompere il job |
| `paused` | Il job è fermo tra due passi: qualcuno l'ha [messo in pausa](pausing.html), oppure il suo runner si è riavviato sotto un playbook | Riprenderlo, interromperlo. Se resta in pausa più di [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (24 ore per impostazione predefinita), viene interrotto |
| `success` | Il playbook, il template o ogni passo è terminato senza errori | Vedere l'output, rilanciarlo, eliminarlo |
| `failed` | Il job è terminato con un errore, oppure è fallito l'avvio stesso | Vedere l'output per capire perché, rilanciarlo, eliminarlo |
| `warning` | Il playbook è terminato ma [richiede attenzione](#a-job-that-needs-attention): qualcuno deve darvi seguito. Oppure un multistep è terminato, ma un passo con `continue` impostato è fallito | Leggere il motivo nella pagina del job, darvi seguito, rilanciarlo, eliminarlo |
| `aborted` | Il job è stato interrotto da AnsibleForms, è rimasto in pausa troppo a lungo, o è stato annullato sul runner su cui girava, come AWX | Vedere l'output, rilanciarlo, eliminarlo |
| `rejected` | Un approvatore ha rifiutato il job, o dalla 7.12.0 il tempo della sua approvazione è scaduto; ciò che attendeva l'approvazione non è mai stato eseguito | Vedere l'output, rilanciarlo, eliminarlo |
| `abandoned` | AnsibleForms ha smesso di seguire il job (vedi [Job abbandonati](cleanup.html#abandoned-jobs)) | Controllare gli host gestiti, rilanciarlo, eliminarlo |

`running` è blu, `success` verde e si legge **Riuscito**, e `failed` rosso. `approve` si legge **In attesa di approvazione**, e questo e `paused` sono arancioni, così un job che attende una persona si distingue da quelli fermi; `warning` si legge **Richiede attenzione**, e come `aborted` e `rejected` è ambra. `abandoned` è grigio: nessuno l'ha fermato, ciò che lo eseguiva non c'è più.

---

## Un job che richiede attenzione

Dalla 7.8.0 un playbook terminato come previsto, ma che lascia lavoro a un operatore (un'approvazione altrove, un passo manuale, un'applicazione parziale), può chiudere il suo job come **Richiede attenzione** (`warning`) con un messaggio, invece di un `failed` che sembra un'automazione guasta o di un `success` che nasconde ciò che resta da fare. Il playbook lo segnala in uno di due modi:

* un **file di stato** accanto al playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (o `.yaml`), su un runner AnsibleForms, che lo legge quando il playbook termina, poi lo rimuove
* **`set_stats`** con la chiave `af_job_status`, su un runner AnsibleForms e su AWX, AAP o Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms passa l'id del job nelle extravars (`__ansibleforms__.job.id`), così il playbook può costruire il percorso del file. Il file prevale quando un playbook fa entrambe le cose.

* Solo un playbook **riuscito** può terminare come Richiede attenzione: un job fallito resta `failed` e uno interrotto `aborted`, qualunque cosa dica il file
* Un file non valido (nessun messaggio, un altro stato, YAML non corretto) viene ignorato: il job resta riuscito, e il suo output ne spiega il motivo in una riga `[WARNING]`
* Il messaggio compare nella pagina del job in un riquadro ambra, con il dettaglio ripiegato sotto come YAML, come tooltip dello stato nell'elenco, e nell'ultima riga di output del job. **Richiede attenzione** sotto **Passato** nel menu dei job elenca questi job
* Le [notifiche](../notifications/jobs.html) con `onStatus: [warning]` vengono inviate per questi job; la mail e i canali riportano il messaggio, un webhook come [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* In un multistep, un passo che richiede attenzione viene superato e il passo successivo gira; il multistep allora richiede anch'esso attenzione. In un [workflow](../workflows/), il job conta come riuscito per il nodo successivo

I job Semaphore, Rundeck e Jenkins non possono terminare come Richiede attenzione.
