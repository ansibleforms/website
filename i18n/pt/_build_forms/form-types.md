---
layout: default
title: "Tipos de formulário"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Tipos de formulário
{: .no_toc }

O que um formulário lança, e as propriedades de cada tipo
{: .fs-6 .fw-300 }

---

Para autores de formulários: o `type` de um formulário diz o que ele lança e para que [runner](runners.html) vai a tarefa. As [propriedades comuns](forms/common.html) aplicam-se a todos os tipos.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Formulários de Ansible](forms/ansible.html) | Propriedades específicas de `type: ansible` |
| [Formulários de AWX](forms/awx.html) | Propriedades específicas de `type: awx` |
| [Formulários de Semaphore](forms/semaphore.html) | Propriedades específicas de `type: semaphore`, que executa um template de Semaphore |
| [Formulários de Rundeck](forms/rundeck.html) | Propriedades específicas de `type: rundeck`, que executa um job de Rundeck |
| [Formulários de Jenkins](forms/jenkins.html) | Propriedades específicas de `type: jenkins`, que executa um build de um job de Jenkins |
| [Formulários de workflow](forms/workflow.html) | Propriedades específicas de `type: workflow`, que executa um [workflow](workflows/) |
| [Formulários de vários passos](forms/multistep.html) | Propriedades específicas de `type: multistep`, obsoleto em favor de `workflow` |

Em que runner corre uma tarefa está descrito em [Onde um formulário é executado](forms/#where-a-form-runs).
