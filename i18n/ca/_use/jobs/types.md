---
layout: default
title: "Tipus de tasca"
parent: "Tasques"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Tipus de tasca
{: .no_toc }

Les classes de tasca, i què executa cadascuna
{: .fs-6 .fw-300 }

---

El tipus de tasca segueix el `type` del formulari que ha iniciat la tasca. La llista el mostra com a sota, i la pàgina de la tasca com una insígnia, com ara **Playbook** o **AWX**:

| Tipus que es mostra | Què s'executa |
|---|---|
| `playbook` | Un playbook d'Ansible, executat en un runner d'AnsibleForms; es mostrava com a `ansible` abans de la 7.10.0, tal com encara l'anomena l'API REST |
| `awx` | Una plantilla de job o una plantilla de workflow a AWX |
| `aap` | Una plantilla de job o una plantilla de workflow a AAP |
| `ascender` | Una plantilla de job o una plantilla de workflow a Ascender |
| `semaphore` | Una plantilla a Semaphore UI |
| `rundeck` | Un job a Rundeck |
| `jenkins` | Un job a Jenkins |
| `workflow` | Un [workflow](../workflows/), els nodes de playbook del qual s'executen com a tasques pròpies a sota |
| `multistep` | Obsolet, fes servir `workflow`: una seqüència de passos, cadascun registrat com a tasca pròpia sota la tasca principal |
| `build` | La compilació d'un [entorn d'execució](../rte/designer.html), iniciada des del dissenyador i no des d'un formulari |

Una tasca de plantilla es desa com una tasca `awx` (també a l'API REST) i es mostra amb el tipus de runner on s'ha executat, digui el que digui el formulari: un formulari de tipus `awx` que s'executa en un runner d'AAP mostra `aap`.

Consulta [Formularis d'Ansible](../forms/ansible.html), [Formularis d'AWX](../forms/awx.html), [Formularis de workflow](../forms/workflow.html) i [Formularis multipas](../forms/multistep.html) per a la part del formulari.
