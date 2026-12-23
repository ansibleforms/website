---
layout: default
title: "Programaciones"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Programaciones
{: .no_toc }

Ejecuta un formulario más tarde, según un cron o una rrule, y gestiona todas las programaciones
{: .fs-6 .fw-300 }

---

Para todos los que quieren que un formulario se ejecute sin estar presentes: qué es una programación, y quién puede crear una.

---

## Qué es una programación

Una programación ejecuta un formulario por sí sola, con los valores con los que se creó: una vez a una hora fijada, o una y otra vez. Cada ejecución es un [trabajo](./) normal, con su propio estado y su propia salida.

Se crea desde un formulario, con la flecha junto a **Enviar**, o en **Trabajos > Programados**. Lo que puedes hacer depende de tus [opciones de rol](../repositories/role-options.html):

| Opción de rol | Qué permite |
|---|---|
| `allowPlannedJobs` | **Ejecutar más tarde**: planificar para ti una ejecución de un formulario, una vez |
| `allowScheduledJobs` | Crear, ver y cambiar todas las programaciones, únicas y recurrentes: una opción de nivel admin (consulta [la advertencia](schedules/creating.html#the-form-actions)) |

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Programar un formulario](schedules/creating.html) | Ejecutar un formulario más tarde, o una y otra vez, desde el propio formulario |
| [La página de programaciones](schedules/list.html) | Todas las programaciones en una lista, y la página de cada una |
| [Horarios y fin](schedules/timing.html) | Con un cron, con una regla de recurrencia o una vez, y cuándo se detiene |
| [Cómo se ejecuta una programación](schedules/running.html) | La cola, el usuario con el que se ejecuta y el trabajo que crea |
| [Ejecuciones planificadas](schedules/planned-runs.html) | Qué hace Ejecutar más tarde: una ejecución de un formulario, como el usuario que la planificó |
| [En git y la API](schedules/as-code.html) | Las programaciones guardadas en un repositorio git, y sus campos en la API |
