---
layout: default
title: "Tipi di job"
parent: "Job"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Tipi di job
{: .no_toc }

I tipi di job, e cosa esegue ognuno
{: .fs-6 .fw-300 }

---

Il tipo di job segue il `type` del modulo che ha avviato il job. L'elenco lo mostra come qui sotto, la pagina del job come un badge, per esempio **Playbook** o **AWX**:

| Tipo mostrato | Cosa gira |
|---|---|
| `playbook` | Un playbook Ansible, eseguito su un runner AnsibleForms; mostrato come `ansible` prima della 7.10.0, come lo chiama ancora l'API REST |
| `awx` | Un job template o workflow template su AWX |
| `aap` | Un job template o workflow template su AAP |
| `ascender` | Un job template o workflow template su Ascender |
| `semaphore` | Un template su Semaphore UI |
| `rundeck` | Un job su Rundeck |
| `jenkins` | Un job su Jenkins |
| `workflow` | Un [workflow](../workflows/), i cui nodi playbook girano come job a sé sotto di esso |
| `multistep` | Deprecato, usa `workflow`: una sequenza di passi, ognuno registrato come job a sé sotto il job principale |
| `build` | La build di un [ambiente di esecuzione](../rte/designer.html), avviata dal designer e non da un modulo |

Un job di template viene salvato come job `awx` (anche nella REST API) e mostrato con il tipo di runner su cui è girato, qualunque nome gli desse il modulo: un modulo di tipo `awx` che gira su un runner AAP mostra `aap`.

Vedi [Moduli Ansible](../forms/ansible.html), [Moduli AWX](../forms/awx.html), [Moduli workflow](../forms/workflow.html) e [Moduli multistep](../forms/multistep.html) per la parte relativa ai moduli.
