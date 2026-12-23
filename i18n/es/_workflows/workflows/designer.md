---
layout: default
title: "Editar en el diseñador"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Editar en el diseñador
{: .no_toc }

Dibuja un workflow y pruébalo sin ejecutar nada
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La sección Workflows

**Diseñador > Workflows** muestra los archivos de workflow en un explorador de archivos, con las pestañas YAML, Visual y Vista previa de todas las secciones del [diseñador](../designer/).

- **Nuevo workflow**, en la barra de herramientas, crea un archivo de workflow, con un workflow vacío para empezar.
- **YAML** muestra el archivo tal como está escrito. Las demás pestañas también conservan los comentarios y el orden de las claves.
- **Visual** dibuja cada workflow del archivo como un grafo, con su nombre y su descripción debajo. Un archivo con dos workflows muestra ambos, uno debajo del otro, cada uno con **Quitar workflow**.
- **Vista previa** es una simulación del workflow: consulta [Probarlo](#trying-it-out).

Los problemas se listan encima del grafo, cada uno con un enlace que abre el YAML en su línea: un enlace a un nodo que no existe, un bucle, un playbook, inventario, credencial, runner o repositorio que el diseñador no conoce.

---

## El grafo

El grafo se lee de izquierda a derecha, de **START** a los últimos nodos. Cada nodo muestra su identificador y, debajo, lo que ejecuta; los enlaces se colorean según lo que los dispara, como indica la leyenda dentro del grafo: si tiene éxito, si falla, siempre y, desde la 7.12.0, según condición. Al pasar el ratón por un enlace condicional se muestra su condición.

- **Haz clic en START** para añadir un primer nodo: un nodo sin padre, que se ejecuta en cuanto arranca el workflow.
- **Haz clic en un nodo** para editarlo.
- **Haz clic en un enlace** para cambiar lo que lo dispara, con la condición si es un enlace condicional, o para quitarlo.

---

## Añadir un nodo

Un nodo nuevo se añade con un asistente. Haz clic en START para el primero, o en un nodo y, en su pestaña **Ejecuta después**, en un botón bajo **Enlazar a un nodo nuevo:**: **Si tiene éxito**, **Si falla**, **Siempre** o **Según condición**.

1. **Qué ejecuta**: el identificador del nodo, **Ejecuta** (qué clase de nodo es y, para un nodo de playbook, dónde se ejecuta) y lo que ejecuta: un playbook o una plantilla o job, un workflow, una aprobación o un repositorio. Una aprobación tiene su **Tiempo límite (segundos)**, sus **Aprobaciones necesarias** y **Al expirar**; los demás, la condición (**Se ejecuta si**) y **Valores de** (consulta [Claves propias de AnsibleForms](file.html#ansibleforms-own-keys) y [Dónde se ejecuta un nodo](#where-a-node-runs)).
2. **Cómo se ejecuta**, para un nodo que ejecuta un playbook, una plantilla o un job: los ajustes de ejecución (consulta [el archivo del workflow](file.html#run-settings)). Son, para un nodo de playbook, el **Repositorio** desde el que se ejecuta su playbook (con varios repositorios de playbooks; **Repositorio de este workflow (name)** es aquel en el que está el archivo del workflow), el inventario, las credenciales, el limit, los tags, el nivel de detalle y los modos check y diff.
3. **Dónde va**: el nodo tras el que se ejecuta, en qué caso, con la condición de un enlace **Según condición**, y **Todos los padres deben converger**.

**Crear** añade el nodo al YAML.

---

## Dónde se ejecuta un nodo

**Ejecuta** indica qué ejecuta un nodo y dónde, en una sola lista: **Playbook en un runner AnsibleForms**, **Plantilla en AWX**, **Plantilla en Semaphore**, **Job en Rundeck**, **Job en Jenkins** y, después, **Workflow**, **Aprobación** y **Pull de repositorio**.

| Ejecuta | El campo de debajo | Runner |
|---|---|---|
| **Playbook en un runner AnsibleForms** | **Playbook**: un playbook del diseñador | **El runner predeterminado**, o un runner de AnsibleForms por nombre |
| **Plantilla en AWX** (incluidos AAP y Ascender) | **Plantilla**: el nombre de la plantilla, escrito a mano | los runners de AWX, cada uno con su variante |
| **Plantilla en Semaphore** | **Plantilla**: el nombre de la plantilla, escrito a mano | los runners de Semaphore |
| **Job en Rundeck** | **Job**: el nombre del job, escrito a mano | los runners de Rundeck |
| **Job en Jenkins** | **Job**: el nombre del job, escrito a mano | los runners de Jenkins |

- **Playbook en un runner AnsibleForms** siempre se ofrece; los demás solo cuando la instancia tiene un [runner](../runners.html) de ese tipo.
- **Runner** solo lista los runners de ese tipo, con el predeterminado marcado y preseleccionado (o el primero por nombre).
- Elegir otro sitio borra lo que ejecuta el nodo, para que se vuelva a elegir.
- Un nodo cuyo runner no conoce el diseñador muestra **Plantilla o job en** ese runner.

El archivo del workflow no cambia: un nodo así es un nodo `job_template` con un `runner:` (consulta [Claves propias de AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Editar un nodo

Al hacer clic en un nodo se abre su diálogo, con cuatro pestañas, o tres si el nodo no ejecuta ningún playbook, plantilla o job:

| Pestaña | Qué contiene |
|---|---|
| **Qué ejecuta** | El identificador, **Ejecuta**, lo que ejecuta, el runner de un playbook, una plantilla o un job, **Se ejecuta si** y **Valores de**; para una aprobación, su tiempo límite y sus aprobaciones necesarias |
| **Cómo se ejecuta** | Los ajustes de ejecución, con el **Repositorio** de un nodo de playbook; las credenciales se eligen de una lista, cada una se añade al elegirla |
| **Se ejecuta después de** | Los enlaces que llegan al nodo, y **Todos los padres deben converger** |
| **Ejecuta después** | Los enlaces que salen de él, con **Enlazar a un nodo existente:** y **Enlazar a un nodo nuevo:** |

**Ver en YAML** abre el YAML en el nodo, y **Quitar nodo** lo elimina junto con sus enlaces. Cada cambio se escribe en el YAML al instante; **Guardar** guarda el archivo.

---

## Probarlo

La pestaña **Vista previa** recorre el workflow sin lanzar nada, según las reglas de AWX. Todos los nodos empiezan como éxito. Haz clic en un nodo para que falle, y vuelve a hacer clic para que tenga éxito; el grafo muestra entonces qué nodos se ejecutarían, cuáles no se ejecutarían y si el workflow fallaría. Un enlace condicional empieza sin coincidir; haz clic en él para cambiarlo a **coincide** y al revés. **Restablecer** vuelve a poner todos los nodos en éxito.
