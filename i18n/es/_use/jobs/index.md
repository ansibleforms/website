---
layout: default
title: "Trabajos"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
---

# Trabajos
{: .no_toc }

Sigue, aborta, relanza, aprueba y elimina los trabajos que inician tus formularios
{: .fs-6 .fw-300 }

---

Para todos los que lanzan formularios: qué es un trabajo, dónde encontrarlo y quién puede verlo.

---

## Qué es un trabajo

Un trabajo es una ejecución de un formulario: AnsibleForms lo registra con su estado, sus extravars y su salida en cuanto se envía el formulario. Cada trabajo guarda:

* el **formulario** que ejecutó y el **usuario** que lo lanzó (con el tipo de usuario, como `local` o `ldap`);
* su [**tipo de trabajo**](types.html) y su [**estado**](statuses.html), y su **hora de inicio** y **hora de finalización**;
* su **salida**, las extravars y credenciales con las que se ejecutó, y los valores de los campos introducidos en el formulario.

Un formulario de varios pasos crea un trabajo para el formulario y un trabajo por paso. Los pasos están vinculados al trabajo principal y se listan debajo de él.

Los mismos trabajos se pueden lanzar, seguir y gestionar a través de la [API REST](../api/jobs.html).

---

## La página Trabajos

El enlace **Trabajos** de la cabecera abre la lista de todos los trabajos, los más recientes primero (`/jobs/all`). La página y su enlace se muestran a los usuarios cuyo rol activa la [opción de rol](../repositories/role-options.html) `showJobs`.

![La lista de trabajos](../assets/screenshots/job-log.jpg)

El menú de la izquierda ordena los trabajos en el tiempo, con el número de trabajos de cada entrada; una entrada de estado filtra la lista por ese estado:

| Sección | Entrada del menú | Muestra |
|---|---|---|
| **Pasado** | **Correcto** | Trabajos con estado `success` |
|  | **Requiere atención** | Trabajos con estado `warning`, desde la 7.8.0 (consulta [Un trabajo que requiere atención](statuses.html#a-job-that-needs-attention)) |
| | **Fallido** | Trabajos con estado `failed` |
| | **Abortado** | Trabajos con estado `aborted` |
| | **Rechazado** | Trabajos con estado `rejected` |
| | **Abandonado** | Trabajos con estado `abandoned` |
| **Presente** | **En ejecución** | Trabajos con estado `running` |
| | **En pausa** | Trabajos con estado `paused`, desde la 7.10.0 (ver [Pausar trabajos](pausing.html)) |
|  | **Esperando aprobación** | Trabajos con estado `approve` |
| **Futuro** | **Programados** | La página de [Programaciones](schedules.html) (opción de rol `allowScheduledJobs`) |
| | **Guardados** | La página de [Trabajos almacenados](stored-jobs.html) (opción de rol `allowStoredJobs`) |
| | **Sistema** | La página de [Tareas del sistema](system-tasks.html), desde la 7.8.0 (opción de rol `showSettings`, administradores) |

El contador de una entrada de **Presente** se vuelve naranja mientras tenga algún trabajo. El menú no tiene una entrada para todos los trabajos: el enlace **Trabajos** de la cabecera los muestra todos.

Encima de la tabla, en la línea del título:

* el **cuadro de búsqueda** conserva los trabajos cuyas columnas visibles contienen el texto (sin distinguir mayúsculas), o alguno de cuyos pasos lo tiene como id o destino;
* **Seleccionar todo** marca todos los trabajos de la lista que puedes eliminar, y los que están en pausa y puedes reanudar o abortar, en todas las páginas, con la búsqueda y los filtros aplicados, y **Limpiar selección** los desmarca;
* **Eliminar** (con el número de trabajos marcados) elimina a la vez los trabajos marcados en la primera columna;
* **Reanudar** y **Abortar**, desde la 7.10.0, actúan sobre los trabajos en pausa entre los marcados;
* **Columnas** muestra u oculta las columnas **ID**, **Formulario**, **Tipo de trabajo**, **Hora de inicio**, **Hora de finalización**, **Duración**, **Estado** y **Lanzado por**; la duración de un trabajo en ejecución va aumentando;
* **Actualizar** recarga la lista.

Desde la 7.14.0 la lista tiene todos los trabajos conservados, leídos del servidor una página cada vez: su búsqueda, sus filtros y su orden los abarcan todos, no solo la página mostrada. El menú cuenta todos los trabajos que puedes ver, sea cual sea la búsqueda o el filtro. Hasta la 7.13 la lista, su búsqueda y los contadores del menú solo abarcaban los trabajos más recientes, `1000` salvo que `JOBS_LIST_SIZE` dijera otra cosa.

Un clic en la cabecera de una columna ordena por ella. Desde la 7.14.0 abre en su lugar un menú bajo la cabecera, que ordena la lista en los dos sentidos y la filtra por esa columna:

* **texto**: un cuadro de búsqueda y una casilla por cada valor que dejan la búsqueda y los demás filtros, con **Seleccionar todo**;
* **números**: desde y hasta, una duración en minutos;
* **fechas**: desde y hasta, cada una elegida en un calendario.

Un embudo azul en la cabecera señala una columna filtrada, y **Quitar filtro** en su menú quita el filtro. Los filtros de varias columnas se suman. Las listas de la configuración y de las páginas de registro tienen los mismos menús, y también el [registro de auditoría](../observability/audit-log.html).

Un trabajo de varios pasos tiene una flecha justo antes de su formulario que despliega sus pasos; un clic en el resto de una fila abre el trabajo, o su revisión cuando espera tu aprobación.

---

## La campana

La campana de la cabecera, y lo que cuenta, se describe en [En la aplicación](../notifications/in-the-app.html#the-bell).

---

## Quién ve qué trabajos

Los trabajos que ve un usuario dependen de sus roles:

| Usuario | Ve |
|---|---|
| Administrador (rol `admin`) | Todos los trabajos |
| Opción de rol `showAllJobLogs` | Todos los trabajos |
| Opción de rol `manageAllJobs` (desde la 7.3.0) | Todos los trabajos, y puede abortarlos, eliminarlos y relanzarlos; desde la 7.14.0 no puede abortar uno de un formulario con `abortable: false` |
| Cualquier otro usuario | Sus propios trabajos, y los que esperan una aprobación que pueden dar: por su rol y, desde la 7.12.0, por grupo, por usuario o como [delegado](../profile/approvals/delegating.html) |

Hasta la 7.2, cualquier usuario podía abrir cualquier trabajo pendiente de aprobación, incluidas sus extravars y su salida; desde la 7.3.0 solo pueden su propietario y sus aprobadores. Ver un trabajo no da todas las acciones sobre él: abortar, eliminar y relanzar el trabajo de otro usuario requiere ser administrador o tener `manageAllJobs`, y `showAllJobLogs` solo muestra los trabajos. Desde la 7.14.0 solo un admin aborta los trabajos de un formulario con `abortable: false`. Eliminar también requiere `allowJobDeletion`, y relanzar `allowJobRelaunch`.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué trata |
|---|---|
| [Estados de los trabajos](statuses.html) | Todos los estados que puede tener un trabajo, y qué puedes hacer con un trabajo en cada uno |
| [Tipos de trabajo](types.html) | Las clases de trabajos, y qué ejecuta cada una |
| [Seguir un trabajo](following.html) | Salida en directo, extravars, filtros y descargas |
| [Acciones de trabajo](actions.html) | Lanzar, abortar, relanzar, aprobar o rechazar, y eliminar un trabajo |
| [Pausar trabajos](pausing.html) | Detener un trabajo en ejecución entre dos pasos, y dejar que siga más tarde |

Páginas relacionadas:

| Página | Qué trata |
|---|---|
| [Programaciones](schedules.html) | Ejecutar un formulario más tarde, según un cron o una rrule, y gestionar todas las programaciones |
| [Trabajos almacenados](stored-jobs.html) | Guardar los datos de un formulario para volver a cargarlos más tarde |
| [Limpieza](cleanup.html) | Trabajos cortados por un reinicio, y cuánto tiempo se conservan los trabajos terminados |
| [Tareas del sistema](system-tasks.html) | Las tareas de mantenimiento que AnsibleForms ejecuta por sí solo, y cuándo |
