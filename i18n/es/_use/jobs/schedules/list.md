---
layout: default
title: "La página de programaciones"
parent: "Programaciones"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# La página de programaciones
{: .no_toc }

Todas las programaciones en una lista, y la página de cada una
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para usuarios con `allowScheduledJobs`: buscar, cambiar, ejecutar y desactivar las programaciones.

---

## La lista de programaciones

**Trabajos > Programados** lista todas las programaciones y necesita `allowScheduledJobs`; una fila abre la página propia de la programación.

| Columna | Muestra |
|---|---|
| **Activado** | Si la programación se ejecuta según su propia temporización |
| **Nombre** y **Formulario** | La programación, y el formulario que ejecuta |
| **Programación** | Su temporización en lenguaje llano, como *At 02:00 AM*; pasa el ratón por encima para ver el cron o la propia regla |
| **Última ejecución** | Cuándo se ejecutó por última vez |
| **Próxima ejecución** | Cuándo se ejecuta la próxima vez, un guion cuando no tiene ninguna ejecución por delante |
| **Estado** | Su último lanzamiento: si inició un trabajo, o **Iniciando…** mientras lanza uno |

La columna **Programación** muestra una programación de una sola vez como **Ejecución única**. Una rrule que el lenguaje llano no puede describir se muestra tal cual. El menú de cada fila ofrece:

| Acción | Qué hace |
|---|---|
| **Editar** | Abre la página de la programación |
| **Ejecutar ahora** | Ejecuta la programación ahora, sin esperar a su temporización |
| **Activar** o **Desactivar** | Activa o desactiva la programación, según corresponda, como muestra su columna **Activado** |
| **Eliminar** | Elimina la programación; deja de ejecutarse al instante |

**Nueva programación** crea una desde cero, en tres pasos: **Detalles** (su **Nombre**, **Descripción** y **Formulario**), **Programación** (su temporización y su fin) y **Variables extra**. **Variables extra** es YAML sin formulario que lo rellene, así que añade tú mismo los valores que necesita el playbook, como un diccionario (pares clave: valor).

---

## La página de una programación

La página de una programación muestra los pasos de su diálogo como pestañas, con **Ejecutar ahora**, **Eliminar** y **Guardar** arriba a la derecha.

| Pestaña | Qué contiene |
|---|---|
| **Detalles** | **Nombre**, **Descripción**, **Formulario**, y luego **Último lanzamiento**, **Job iniciado**, **Última ejecución**, **Próxima ejecución** y **Activado** |
| **Programación** | Cómo se temporiza (consulta [Temporizar una programación](timing.html#timing-a-schedule)) y cómo termina (consulta [El fin de una programación](timing.html#the-end-of-a-schedule)) |
| **Variables extra** | El YAML que recibe el trabajo; para una programación guardada en git, también los prompts de su archivo |
| **Ejecuciones** | Los trabajos que inició, el más reciente primero; una fila abre el trabajo |

**Último lanzamiento** indica cómo fue su último lanzamiento, como un estado: uno fallido dice por qué al pasar el ratón. **Job iniciado** enlaza con el trabajo que inició, para que puedas abrirlo y ver cómo terminó. La pestaña **Ejecuciones** lista los trabajos que puedes ver, con el usuario con el que se ejecutaron, su inicio, fin, duración y estado; su número aparece en el título de la pestaña.

El interruptor **Activado** pausa una programación sin eliminarla, y se guarda con **Guardar**, como todos los campos de la página. Una programación desactivada sigue en la lista con su configuración, pero no se ejecuta por sí sola: una recurrente se salta sus ejecuciones, y una de una sola vez espera más allá de su momento hasta que se vuelve a activar. **Ejecutar ahora** sigue ejecutándola a demanda. Una programación nueva está activada.
