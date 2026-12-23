---
layout: default
title: "Tipos de tarefa"
parent: "Tarefas"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Tipos de tarefa
{: .no_toc }

Os tipos de tarefa que há, e o que cada um executa
{: .fs-6 .fw-300 }

---

O tipo de tarefa segue o `type` do formulário que iniciou a tarefa. A lista mostra-o como abaixo, a página da tarefa como um distintivo, como **Playbook** ou **AWX**:

| Tipo mostrado | O que corre |
|---|---|
| `playbook` | Um playbook Ansible, executado num runner AnsibleForms; mostrado como `ansible` antes da 7.10.0, tal como a API REST ainda o nomeia |
| `awx` | Um modelo de job ou de workflow no AWX |
| `aap` | Um modelo de job ou de workflow no AAP |
| `ascender` | Um modelo de job ou de workflow no Ascender |
| `semaphore` | Um template no Semaphore UI |
| `rundeck` | Um job no Rundeck |
| `jenkins` | Um job no Jenkins |
| `workflow` | Um [workflow](../workflows/), cujos nós de playbook correm como tarefas próprias por baixo dele |
| `multistep` | Obsoleto, use `workflow`: uma sequência de passos, cada um registado como uma tarefa própria por baixo da tarefa principal |
| `build` | A compilação de um [ambiente de execução](../rte/designer.html), iniciada a partir do designer e não de um formulário |

Uma tarefa de template é guardada como tarefa `awx` (também na API REST) e mostrada com o tipo de runner em que correu, independentemente de como o formulário lhe chamou: um formulário do tipo `awx` que corre num runner AAP mostra `aap`.

Ver [Formulários de Ansible](../forms/ansible.html), [Formulários de AWX](../forms/awx.html), [Formulários de workflow](../forms/workflow.html) e [Formulários de vários passos](../forms/multistep.html) para o lado do formulário.
