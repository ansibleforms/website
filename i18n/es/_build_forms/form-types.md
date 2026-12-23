---
layout: default
title: "Tipos de formulario"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Tipos de formulario
{: .no_toc }

Qué lanza un formulario, y las propiedades de cada tipo
{: .fs-6 .fw-300 }

---

Para autores de formularios: el `type` de un formulario dice qué lanza y a qué [runner](runners.html) va el trabajo. Las [propiedades comunes](forms/common.html) se aplican a todos los tipos.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Formularios de Ansible](forms/ansible.html) | Propiedades específicas de `type: ansible` |
| [Formularios de AWX](forms/awx.html) | Propiedades específicas de `type: awx` |
| [Formularios de Semaphore](forms/semaphore.html) | Propiedades específicas de `type: semaphore`, que ejecuta una plantilla de Semaphore |
| [Formularios de Rundeck](forms/rundeck.html) | Propiedades específicas de `type: rundeck`, que ejecuta un job de Rundeck |
| [Formularios de Jenkins](forms/jenkins.html) | Propiedades específicas de `type: jenkins`, que ejecuta un build de un job de Jenkins |
| [Formularios de workflow](forms/workflow.html) | Propiedades específicas de `type: workflow`, que ejecuta un [workflow](workflows/) |
| [Formularios de varios pasos](forms/multistep.html) | Propiedades específicas de `type: multistep`, obsoleto en favor de `workflow` |

En qué runner se ejecuta un trabajo se describe en [Dónde se ejecuta un formulario](forms/#where-a-form-runs).
