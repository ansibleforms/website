---
layout: default
title: "Tipus de formulari"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Tipus de formulari
{: .no_toc }

Què llança un formulari, i les propietats de cada tipus
{: .fs-6 .fw-300 }

---

Per a autors de formularis: el `type` d'un formulari diu què llança i a quin [runner](runners.html) va la tasca. Les [propietats comunes](forms/common.html) s'apliquen a tots els tipus.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Formularis d'Ansible](forms/ansible.html) | Propietats específiques de `type: ansible` |
| [Formularis d'AWX](forms/awx.html) | Propietats específiques de `type: awx` |
| [Formularis de Semaphore](forms/semaphore.html) | Propietats específiques de `type: semaphore`, que executa una plantilla de Semaphore |
| [Formularis de Rundeck](forms/rundeck.html) | Propietats específiques de `type: rundeck`, que executa un job de Rundeck |
| [Formularis de Jenkins](forms/jenkins.html) | Propietats específiques de `type: jenkins`, que fa un build d'un job de Jenkins |
| [Formularis de workflow](forms/workflow.html) | Propietats específiques de `type: workflow`, que executa un [workflow](workflows/) |
| [Formularis multipas](forms/multistep.html) | Propietats específiques de `type: multistep`, obsolet en favor de `workflow` |

En quin runner s'executa una tasca es descriu a [On s'executa un formulari](forms/#where-a-form-runs).
