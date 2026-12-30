---
layout: default
title: "Análisis"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Análisis
{: .no_toc }

El balance de los últimos días: las ejecuciones, los cambios, los fallos y las aprobaciones
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Desde la 7.14.0 las páginas de Análisis suman los trabajos de un período. El [período, el gráfico y la tabla](./#the-period) funcionan igual en todas ellas.

---

## Ejecuciones de formularios

Cuántas veces se ejecuta cada formulario, cuántas ejecuciones terminan bien y cuánto tardan. Una ejecución es un trabajo que terminó; los pasos de un formulario de varios pasos o de un workflow no cuentan por separado:

| Tarjeta | Qué muestra |
|---|---|
| **Ejecuciones** | Los trabajos que terminaron, fuera como fuera |
| **Tasa de éxito** | La parte que terminó bien, de los que terminaron bien o fallaron. Un trabajo que terminó con un aviso cuenta como que terminó bien |
| **Ejecuciones fallidas** | Los trabajos que fallaron |
| **Duración media** | Cuánto tardaron las ejecuciones correctas, sin el tiempo que estuvieron en pausa |
| **Espera media** | Cuánto esperaron los trabajos a un runner |

El gráfico muestra las ejecuciones según cómo terminaron: correctas, fallidas, abortadas, rechazadas o abandonadas. La tabla tiene una fila para cada formulario, con las mismas cifras, su ejecución más larga, cuántos usuarios lo ejecutaron, quién lo ejecutó más y su última ejecución.

La página abarca todos los trabajos que aún se conservan, también los de antes de la 7.14.0. Solo la espera se registra desde la 7.14.0.

---

## Cambios en hosts

Qué cambiaron los trabajos en cada host. Las tarjetas cuentan los cambios, y los hosts, los trabajos y los formularios de los que vienen. Un cambio es una tarea que Ansible da como changed, y un trabajo en [modo check](../jobs/actions.html#check-mode) no tiene ninguno.

La tabla tiene una fila para cada trabajo y host: las tareas que cambiaron algo, el formulario, quién lo lanzó y quién lo aprobó. La flecha de una fila lista sus tareas una a una, y el número del trabajo abre el trabajo. La página abarca todos los trabajos que aún se conservan.

---

## Fallos en hosts

Qué falló en cada host, y por qué. Las tarjetas cuentan los fallos, y los hosts, los trabajos y los formularios de los que vienen. El gráfico distingue las tareas fallidas de los hosts que estaban **Inaccesible**.

La tabla es la de **Cambios en hosts**, con el error de cada tarea en lugar de los aprobadores. Lo que un playbook ignora o rescata no es un fallo, y un trabajo que falló antes de llegar a un host no está aquí: búscalo en la página [Trabajos](jobs.html). La página abarca todos los trabajos que aún se conservan.

---

## Aprobaciones

Cómo terminó cada [aprobación](../forms/approval.html). Una aprobación con varias etapas cuenta una vez por cada etapa:

| Tarjeta | Qué muestra |
|---|---|
| **Aprobadas** | Las aprobaciones que alguien aprobó |
| **Rechazadas** | Las que alguien rechazó |
| **Caducadas** | Las que nadie decidió a tiempo, tanto si el trabajo siguió después como si se rechazó |
| **Espera media** | Cuánto esperaron los trabajos la decisión |

La tabla tiene una fila para cada una: el formulario, la aprobación, quién la decidió y en nombre de quién, cuánto esperó el trabajo, el resultado y el comentario. El número del trabajo abre el trabajo.

El historial empieza con la 7.14.0 y se conserva 90 días. La actualización lo rellena con los votos de los 90 días anteriores, sin cuánto esperaron los trabajos ni las aprobaciones que caducaron.
