---
layout: default
title: "Tipi di modulo"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Tipi di modulo
{: .no_toc }

Cosa avvia un modulo, e le proprietà di ogni tipo
{: .fs-6 .fw-300 }

---

Per chi scrive i moduli: il `type` di un modulo dice cosa avvia e a quale [runner](runners.html) va il job. Le [proprietà comuni](forms/common.html) valgono per tutti i tipi.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Moduli Ansible](forms/ansible.html) | Proprietà specifiche di `type: ansible` |
| [Moduli AWX](forms/awx.html) | Proprietà specifiche di `type: awx` |
| [Moduli Semaphore](forms/semaphore.html) | Proprietà specifiche di `type: semaphore`, che esegue un template di Semaphore |
| [Moduli Rundeck](forms/rundeck.html) | Proprietà specifiche di `type: rundeck`, che esegue un job Rundeck |
| [Moduli Jenkins](forms/jenkins.html) | Proprietà specifiche di `type: jenkins`, che esegue la build di un job Jenkins |
| [Moduli workflow](forms/workflow.html) | Proprietà specifiche di `type: workflow`, che esegue un [workflow](workflows/) |
| [Moduli multistep](forms/multistep.html) | Proprietà specifiche di `type: multistep`, deprecato a favore di `workflow` |

Su quale runner gira un job è descritto in [Dove gira un modulo](forms/#where-a-form-runs).
