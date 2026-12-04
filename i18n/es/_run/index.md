---
layout: default
title: Cómo se ejecuta un trabajo
nav_order: 1
permalink: /run/
translated_from: e624637a89f5073227ecd43e4b1c145676b65108
---

# Cómo se ejecuta un trabajo
{: .no_toc }

De un formulario lanzado a un contenedor con un entorno de ejecución
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: dónde se ejecutan los trabajos de AnsibleForms, y las tres partes de esta sección que los llevan hasta allí.

---

## De un formulario a un contenedor

Un formulario lanzado se convierte en un trabajo, y el trabajo da tres pasos desde el controlador hasta el playbook que ejecuta:

1. **El controlador** : comprueba el formulario, guarda el trabajo y lo entrega a un runner, el que nombra el formulario o el predeterminado de su tipo
2. **El runner** : el runner propio de AnsibleForms para playbooks y workflows, o AWX, AAP, Ascender, Jenkins, Rundeck o Semaphore
3. **El contenedor** : el runner de AnsibleForms arranca para el trabajo un contenedor de la imagen de un entorno de ejecución, que se elimina al terminar

El controlador no ejecuta ningún playbook por sí mismo. El runner de Node, obsoleto, ejecuta en cambio cada playbook en su propio contenedor, cuya
imagen es entonces el entorno de ejecución, y un runner de otro producto ejecuta sus plantillas y sus jobs como lo hace ese producto.

---

## En esta sección

Cada grupo de esta sección trata una de esas partes:

| Grupo | Qué trata |
|---|---|
| [Runners](../runners.html) | Los tipos de runner, añadir uno y aprobar uno que pide unirse, y los ajustes de un runner |
| [Runner de AnsibleForms](../rte/runner/) | El runner propio de AnsibleForms: sus modos y ajustes, en Docker, Podman o Kubernetes, y varios de ellos |
| [Entornos de ejecución](../runtime-environments.html) | Qué contiene la imagen de un trabajo, definir una en el Diseñador, el builder, los registros |
