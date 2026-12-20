---
layout: default
title: "File dei moduli"
nav_order: 1
has_children: true
has_toc: false
permalink: /forms/
translated_from: be11bc1ec463a1d1817d8771c0b65efb9b1a318b
---

# File dei moduli
{: .no_toc }

Definire i moduli che i tuoi utenti compilano
{: .fs-6 .fw-300 }

---

## Disattivare l'invio finché un campo non è valido

Per impostazione predefinita **Invia** si può sempre premere, e un campo che non supera la validazione blocca allora l'avvio. Dalla 7.13.0 `disableSubmitWhenInvalid: true` mostra **Invia** disattivato finché un campo visibile non la supera, e il suo tooltip indica i campi (`Non valido o mancante: Reason`).

```yaml
- name: Node maintenance
  type: ansible
  playbook: maintenance.yaml
  disableSubmitWhenInvalid: true
  fields:
    - name: reason
      type: text
      label: Reason
      required: true
```

- Il menu accanto a **Invia** (pianificare, eseguire più tardi, salvare) viene disattivato con lui.
- Mentre un'espressione o una query viene valutata, il pulsante resta com'era.
- In un [wizard](wizard.html) l'**Invia** dell'ultimo passo considera ogni passo mostrato e non saltato.
- Nel designer è l'interruttore **Disattiva l'invio se non valido**, tra le opzioni del modulo nella scheda **Visuale**.

Il [riferimento](ansible.html#ansible_disableSubmitWhenInvalid) della proprietà ha un esempio che blocca un'esecuzione mentre è in corso un processo in conflitto.

---

Per chi scrive i moduli: come si scrivono i moduli in YAML, da dove vengono caricati, e le proprietà di ogni tipo di modulo.

I moduli sono il cuore di AnsibleForms. Ogni modulo è un'interfaccia web che raccoglie l'input dell'utente e, con quei dati, esegue un playbook Ansible, un template di AWX, AAP o Ascender, un template di Semaphore, un job Rundeck o Jenkins, oppure un [workflow](../workflows/).

I moduli sono definiti in file YAML nella cartella dei moduli. Ogni file YAML contiene un solo modulo o una lista di moduli, e si possono usare sottocartelle per organizzarli.

**VIDEO**: [Crea il tuo primo modulo](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Capire la struttura di un modulo

Ogni modulo di AnsibleForms si configura con un insieme di proprietà. **[Proprietà comuni](common.html)** elenca le proprietà valide per tutti i tipi di modulo; le pagine specifiche di ciascun tipo descrivono quelle aggiuntive.

---

## Come vengono caricati i moduli

AnsibleForms carica i moduli dalle seguenti posizioni:

1. **DAI REPOSITORY** : tutti i repository con l'interruttore "Usare per moduli?" attivo (sono supportati più repository)
   - I moduli di tutti i repository abilitati vengono uniti automaticamente.
   - In ogni repository si cerca prima una sottocartella `forms/`.
   - Se la sottocartella `forms/` non esiste, si usa la radice del repository.
   - I moduli creati nel designer e non ancora inviati con push restano in una cartella di staging ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) e vengono caricati insieme a loro.

2. **DALLA CARTELLA LOCALE** : la cartella locale `forms/` ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), quando nessun repository ha "Usare per moduli?" attivo

{: .warning }
> **Nota:** quando "Usare per moduli?" è attivo su più repository, tutti i loro moduli vengono uniti. I nomi dei moduli devono essere univoci tra i repository per evitare conflitti.

---

## Moduli per alcune versioni

Un modulo può dire per quali versioni di AnsibleForms è, con `appVersion`, un intervallo di versioni scritto come in npm. Una versione fuori dall'intervallo non carica il modulo: niente riquadro, avvio, rilancio o pianificazione. Senza, un modulo è per ogni versione. *(aggiunto in 7.9.0)*

| `appVersion` | per |
|---|---|
| `>=7.9` | 7.9 e successive |
| `<8` | versioni precedenti alla 8.0 (un modulo in dismissione) |
| `7.9.x` | qualsiasi 7.9 |
| `7.9.2` | esattamente 7.9.2 |
| `>=7.5 <7.9` | dalla 7.5, prima della 7.9 |
| `7.8.x \|\| >=7.10` | l'una o l'altra |

Una release candidate conta come la sua versione: `7.9.0-rc.12` è `7.9.0`.

### Lo stesso modulo, due volte

Un nome di modulo può essere definito più volte se ogni copia è per altre versioni, così un unico insieme di moduli serve più versioni di AnsibleForms. Viene caricata la copia per la versione in esecuzione, le altre no. Una copia con `appVersion` prevale su una senza. Le copie i cui intervalli condividono una versione sono duplicati, come prima: si usa la prima letta.

```yaml
# prima : le versioni precedenti alla 7.9 caricano questa copia e saltano l'altra
- name: Create VM
  type: ansible
  roles: [default]
  playbook: create_vm.yaml
  fields: []
# 7.9 e successive : questa copia
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  roles: [default]
  playbook: create_vm.yaml
  fields: []
```

Le versioni precedenti alla 7.9 non conoscono `appVersion` e rifiutano un modulo che lo contiene. Per loro, tenete una copia **senza** `appVersion` e mettetela **per prima**, in un file precedente o più in alto nello stesso file: la caricano e saltano l'altra copia come duplicato.

Il Designer mostra ogni copia, con il suo intervallo accanto al nome. Una copia che non è per la versione in esecuzione non viene validata da questa, che non può sapere cosa accetta un'altra versione: potete modificarla e salvarla, con un avviso che nulla la verifica.

---

## Dove gira un modulo

Il tipo di un modulo decide il tipo di [runner](../runners.html) su cui gira il suo job: un runner AnsibleForms per `ansible`, un runner AWX per `awx`, `aap` e `ascender`, e un runner del tipo corrispondente per `semaphore`, `rundeck` e `jenkins`.

- `runner: <name>` sul modulo sceglie per nome un runner di quel tipo; senza, il job gira sul runner predefinito del tipo.
- Un runner disattivato in **Connessioni > Runner** fa fallire il job, che il modulo lo nomini o che sia quello predefinito. Il job non ripiega mai su un altro runner.
- Quando uno dei [ruoli](../repositories/roles/fields.html) dell'utente elenca `runners`, il job può girare solo su un runner elencato da un ruolo del genere, altrimenti viene rifiutato. I ruoli senza l'elenco non lo limitano, e un amministratore non è mai limitato.

---

## In questa sezione

Le pagine seguenti descrivono in dettaglio le proprietà dei moduli:

| Pagina | Cosa tratta |
|---|---|
| [Tipi di modulo](../form-types.html) | Le proprietà di ogni tipo di modulo, dai playbook Ansible ai workflow |
| [Proprietà comuni](common.html) | Proprietà valide per tutti i tipi di modulo (`name`, `description`, `appVersion`, `help`, `type`, `fields`) |
| [Categorie](../repositories/categories.html) | Raggruppare i moduli nella pagina Moduli |
| [Costanti](../repositories/constants.html) | Valori che ogni modulo può riutilizzare |
| [Wizard](wizard.html) | Suddividere l'input di un modulo su più pagine (funziona sopra qualsiasi tipo di modulo eseguibile) |
| [Sottomodulo](subform.html) | I sottomoduli usano solo le proprietà comuni |
| [Punti di approvazione](approval.html) | Mettere in pausa un job finché non viene approvato (`approval`) |
| [Notifiche](../notifications/jobs.html) | Inviare email e messaggi sui canali in base allo stato o agli eventi del job (`notifications`), nella sezione Notifiche |
| [Azioni sullo stato del job](job-status-action.html) | Agire sul modulo quando un job cambia stato (`onSubmit`, `onSuccess`, ...) |
