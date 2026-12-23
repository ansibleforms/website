---
layout: default
title: "Tipos de trabajo"
parent: "Trabajos"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Tipos de trabajo
{: .no_toc }

Las clases de trabajos, y qué ejecuta cada una
{: .fs-6 .fw-300 }

---

El tipo de trabajo sigue el `type` del formulario que inició el trabajo. La lista lo muestra como abajo, y la página del trabajo como una insignia, por ejemplo **Playbook** o **AWX**:

| Tipo mostrado | Qué se ejecuta |
|---|---|
| `playbook` | Un playbook de Ansible, ejecutado en un runner de AnsibleForms; se mostraba como `ansible` antes de la 7.10.0, como lo sigue llamando la API REST |
| `awx` | Una plantilla de trabajo o de workflow en AWX |
| `aap` | Una plantilla de trabajo o de workflow en AAP |
| `ascender` | Una plantilla de trabajo o de workflow en Ascender |
| `semaphore` | Una plantilla en Semaphore UI |
| `rundeck` | Un job en Rundeck |
| `jenkins` | Un job en Jenkins |
| `workflow` | Un [workflow](../workflows/), cuyos nodos de playbook se ejecutan como trabajos propios bajo él |
| `multistep` | Obsoleto, usa `workflow`: una secuencia de pasos, cada uno registrado como un trabajo propio bajo el trabajo principal |
| `build` | La compilación de un [entorno de ejecución](../rte/designer.html), iniciada desde el diseñador y no desde un formulario |

Un trabajo de plantilla se guarda como trabajo `awx` (también en la API REST) y se muestra con el tipo de runner en el que se ejecutó, sea cual sea el nombre que le dio el formulario: un formulario de tipo `awx` que se ejecuta en un runner AAP muestra `aap`.

Consulta [Formularios de Ansible](../forms/ansible.html), [Formularios de AWX](../forms/awx.html), [Formularios de workflow](../forms/workflow.html) y [Formularios de varios pasos](../forms/multistep.html) para la parte del formulario.
