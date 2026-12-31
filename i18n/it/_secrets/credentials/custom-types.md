---
layout: default
title: "Tipi di credenziali personalizzati"
parent: "Credenziali"
nav_order: 4
translated_from: 103e21d81b6595f590e30e2c829ebd407d2ccf65
---

# Tipi di credenziali personalizzati
{: .no_toc }

Definire cosa chiedono le tue credenziali e cosa ne riceve un job
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori e chi progetta i moduli: dalla 7.15.0, crea un tipo di credenziali per un servizio che i [tipi integrati](types.html) non coprono.

---

{% raw %}
## Come funziona

Un tipo di credenziali dice quali campi chiedono le sue credenziali e come un job riceve i loro valori. I tipi si creano nel designer e si tengono in git, nel formato che AWX usa per i propri tipi personalizzati.

1. Spunta **Tipi di credenziali** nella scheda **Utilizzo** di un [repository](../repositories/config-as-code.html#the-usage-types). Possono averlo più repository.
2. Apri **Designer &gt; Tipi di credenziali**, scegli **Nuovo tipo di credenziali**, aggiungi i campi e cosa riceve un job, poi salva e fai il push. L'anteprima mostra entrambi.
3. Nella [pagina delle credenziali](list.html), la finestra di aggiunta ora elenca il tipo con il suo nome. Compila i suoi campi.
4. Indica la credenziale nelle `credentials` di un modulo, come tutte le altre:

```yaml
- name: Open a ticket
  type: ansible
  playbook: ticket.yml
  credentials:
    snow: my-servicenow
```

---

## Definire un tipo

Il designer scrive questo per te, e l'importazione YAML accetta un tipo esportato da AWX. Il file può avere qualsiasi nome, in qualsiasi cartella del repository:

```yaml
controller_credential_types:
  - name: ServiceNow
    description: The ServiceNow API
    inputs:
      fields:
        - { id: host, label: Instance }
        - { id: token, label: API token, secret: true }
        - { id: ca, label: CA certificate, multiline: true }
      required: [host, token]
    injectors:
      extra_vars:
        snow_url: "https://{{ host }}/api"
      env:
        SN_TOKEN: "{{ token }}"
        SN_CA_FILE: "{{ tower.filename.ca }}"
      file:
        template.ca: "{{ ca }}"
```

| Chiave | Significato |
|---|---|
| `name`, `description` | Il nome mostrato dalla finestra di aggiunta, e una descrizione facoltativa |
| `inputs.fields` | Cosa chiede una credenziale. `type` è `string` (predefinito) o `boolean`; `secret`, `multiline`, `choices`, `default` e `help_text` sono facoltativi |
| `inputs.required` | I campi che non possono restare vuoti |
| `injectors` | Cosa riceve un job oltre ai valori, vedi [Cosa riceve un job](#what-a-job-gets) |

---

## Cosa riceve un job

Il playbook riceve sempre i valori sotto il nome che il modulo dà alla credenziale: `{{ snow.host }}` nell'esempio. Il tipo può aggiungere altre tre cose:

| Parte | Cosa dà | Runner |
|---|---|---|
| `extra_vars` | Variabili del playbook | Tutti |
| `env` | Variabili dell'ambiente del playbook | Solo AnsibleForms |
| `file` | File, privati del job ed eliminati alla sua fine | Solo AnsibleForms |

Nei loro testi `{{ host }}` è il valore di un campo, e `{{ tower.filename }}` il percorso del file, o `{{ tower.filename.ca }}` per quello di `template.ca`. Un file può indicare il percorso di un altro. Su un runner AWX, Semaphore, Rundeck o Jenkins il job viene eseguito senza le variabili d'ambiente e i file, e il suo output lo dice.

---

## Buono a sapersi

Queste regole evitano che un job venga eseguito con il login sbagliato:

- **Segreti**: i campi segreti sono salvati cifrati, mai più mostrati e mascherati nell'output del job, qualunque sia il loro nome.
- **Un tipo in uso** non si può rinominare né rimuovere, e il suo repository non si può eliminare né disattivare.
- **Un job si ferma** dicendo il motivo quando il tipo non c'è più, un campo obbligatorio non ha valore, o due delle sue credenziali danno valori diversi alla stessa variabile.
- **Variabili rifiutate**: un tipo non può impostare quelle che cambiano l'esecuzione del playbook o dell'app, come `PATH`, `LD_*`, `PYTHON*`, `ANSIBLE_*` o quelle dell'app.
- **Tipi da AWX**: i filtri e `{% if %}` non sono supportati; un tipo che li contiene viene rifiutato con un messaggio.
- **Archivi di segreti**: una credenziale personalizzata tiene i propri valori, non li legge da un [archivio di segreti](../secret-stores/).
- **Un runner meno recente**, prima della 7.15.0, rifiuta solo i job che richiedono variabili d'ambiente o file.
- **Un runner perso**: quando riprendi un playbook il cui runner è andato perso, i suoi file vengono ricreati in nuovi percorsi. Usa ogni volta la variabile del tipo, non una copia del percorso tenuta con `set_fact`.
{% endraw %}
