---
layout: default
title: "Programar un formulario"
parent: "Programaciones"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Programar un formulario
{: .no_toc }

Ejecutar un formulario más tarde, o una y otra vez, desde el propio formulario
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos aquellos cuyo rol lo permite: las acciones junto a **Enviar**, y qué pide cada una.

---

## Las acciones del formulario

Un formulario puede hacer algo más que ejecutarse de inmediato: el desplegable junto a su botón **Enviar** contiene tres acciones más.

| Acción | Qué hace | Opción de rol |
|---|---|---|
| **Programación (recurrente)** | Crea una programación que ejecuta el formulario según una expresión cron | `allowScheduledJobs` |
| **Ejecutar más tarde (una sola vez)** | Crea una programación que ejecuta el formulario una vez, en la fecha y hora que elijas | `allowPlannedJobs` |
| **Almacén** | Guarda los valores de los campos, para volver a cargarlos en el formulario más tarde | `allowStoredJobs` |

Una acción cuya opción de rol está desactivada no se muestra. El formulario se valida antes de cualquiera de ellas, igual que para **Enviar**. Ambas acciones de programación crean una entrada en **Trabajos > Programados**; **Almacén** crea una entrada en la página **Trabajos almacenados**. La barra lateral de la página [Trabajos](../) las abre bajo **Futuro**, como **Programados** y **Guardados**. Las opciones de rol se describen en [Opciones de rol](../../repositories/role-options.html).

{: .warning }
> Trata `allowScheduledJobs` como una opción de nivel administrador. Sus programaciones no pertenecen al usuario que las creó: todo usuario con la opción ve y puede cambiar todas las programaciones. Además, una programación así se ejecuta con derechos de administrador, para cualquier formulario, sea cual sea el acceso propio de quien la creó. Concédela solo a roles en los que confiarías como administradores.

{: .note }
> **Ejecutar más tarde (una sola vez)** solo necesita `allowPlannedJobs`. Planifica una ejecución **como el usuario que la elige**, también si es un admin: el servidor comprueba que el usuario puede ejecutar el formulario, y el trabajo se ejecuta como él, a su nombre, cuando llega su hora (consulta [Ejecuciones planificadas](planned-runs.html)).

---

## Programar un formulario

Rellena el formulario, abre el desplegable junto a **Enviar** y elige una de las acciones de programación.

- **Programación (recurrente)** abre **Crear programación**: introduce un **Nombre** y una **Expresión Cron** (la predeterminada, `0 0 * * *`, se ejecuta cada día a medianoche), y luego selecciona **Crear programación**.
- **Ejecutar más tarde (una sola vez)** abre **Ejecutar más tarde**: introduce un **Nombre** y elige la fecha y hora de **Ejecutar en**, y luego selecciona **Programar trabajo**.

El nombre debe ser único entre todas las programaciones. La programación guarda el nombre del formulario y una copia de las extravars que el formulario produjo en ese momento, escrita en YAML; cada ejecución usa esa copia, así que edítala en la página de la programación para cambiar lo que recibe el trabajo. Para temporizarla con una rrule, o darle un fin, abre su página y cambia su pestaña **Programación**.

![Programaciones](../../assets/screenshots/schedules.jpg)
