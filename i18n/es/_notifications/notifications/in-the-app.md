---
layout: default
title: En la aplicación
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
---

# En la aplicación
{: .no_toc }

La campana de la cabecera y las notificaciones de tu escritorio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campana

La campana de la cabecera reúne lo que te espera, para que veas de un vistazo si algo te necesita. Desde la 7.11.0 muestra un contador rojo de todo lo que espera, y un clic abre un menú que solo lista los tipos de cosas que esperan, cada uno con su propio contador naranja. Un clic en una fila abre la página donde lo atiendes.

Las filas, en el orden en que las muestra el menú:

- **Trabajos en pausa**: trabajos en pausa que esperan para continuar. Abre **Trabajos > En pausa**.
- **Trabajos pendientes de aprobación**: trabajos que esperan una aprobación que puedes dar. Abre **Trabajos > Esperando aprobación**.
- **Runners pendientes de aprobación**: [runners](../runners/list.html#approving-a-runner) que pidieron unirse. Abre **Conexiones > Runners**.
- **Builders pendientes de aprobación**: [builders](../rte/builder.html#joining-the-controller) que pidieron unirse. Abre **Conexiones > Builders**.
- **Repositorios con un pull fallido**: [repositorios](../repositories/adding.html#the-repositories-page) cuyo último pull falló. Abre **Conexiones > Repositorios**.
- **Repositorios con un push fallido**: repositorios cuyo último push falló. Abre **Conexiones > Repositorios**.

Un admin cuenta los trabajos de todos los usuarios, igual que un rol con `showAllJobLogs` o `manageAllJobs`; cualquier otro cuenta los suyos. Un trabajo multistep cuenta una vez, no cada uno de sus pasos. Las filas de trabajos se muestran a los usuarios que ven la página Trabajos; las de runners, builders y repositorios, a los roles con `showSettings` o `showConnectionsSettings`. Una etiqueta sigue a su contador: **Trabajo en pausa** para uno y **Trabajos en pausa** para varios.

Una fila sale del menú por sí sola en cuanto se atiende su causa: el trabajo reanudado o abortado, el runner aprobado, el siguiente pull correcto. Los contadores se actualizan en directo, sin recargar. Si no hay nada en espera, la campana no muestra contador y su menú dice **Nada pendiente**.

Hasta la 7.10, la campana solo contaba los trabajos y runners pendientes de aprobación.

---

## Notificaciones de escritorio

Las notificaciones de escritorio aparecen en tu ordenador, fuera del navegador, para que te enteres de tus trabajos mientras trabajas en otra cosa. Desde la 7.12.0 tienen su propia vista, **Perfil > Notificaciones**; antes eran la pestaña **Notificaciones** de **Perfil > Preferencias** (desde la 7.3.0).

Activa **Notificaciones de escritorio** para este navegador y elige qué genera una. Las opciones aparecen bajo el interruptor cuando está activado, y esperan a **Guardar**.

### Qué genera una

- **Fin de los trabajos**: cuando termina un trabajo, acabe como acabe. Los programados tienen su propia opción.
- **Trabajos fallidos**: cuando un trabajo falla, se aborta o rechaza, o termina con un aviso.
- **Trabajos pendientes de aprobación**: cuando un trabajo se detiene para una aprobación.
- **Inicio de los trabajos programados**: cuando una programación o Ejecutar más tarde lanza un trabajo.
- **Fin de los trabajos programados**: cuando termina un trabajo lanzado por una programación o Ejecutar más tarde.

Cada opción es **Desactivado**, los tuyos, o los de todos:

- **Mis trabajos**: los trabajos que lanzaste. Es la opción por defecto de **Fin de los trabajos**.
- **Por aprobar por mí**: los trabajos que puedes aprobar, la opción por defecto para aprobaciones.
- **Mis programaciones**: los trabajos que programaste con Ejecutar más tarde.
- **Trabajos de todos**, **Todas las programaciones** y **De todos**: los de cualquier usuario, programaciones recurrentes incluidas.

Un trabajo que encaja en varias opciones avisa una sola vez. Un clic en una notificación abre ese trabajo; un clic en una aprobación abre los trabajos que esperan aprobación.

### Antes de empezar

- Tu rol debe permitirte ver trabajos (`showJobs`).
- Las opciones **Trabajos de todos** y similares necesitan un rol que vea todos los trabajos (`showAllJobLogs` o `manageAllJobs`).
- El navegador pide permiso la primera vez; concédelo.
- Las opciones se guardan en este navegador; una elección anterior a la 7.12.0 se conserva.
- Si el navegador bloquea el sitio, el interruptor se queda desactivado e indica cómo permitirlo.
- El sitio debe estar en `https`: con `http` sin cifrar no se pueden mostrar notificaciones.

### Aprobar y Rechazar en la notificación

- Chrome y Edge muestran los botones **Aprobar** y **Rechazar** en una notificación de aprobación.
- Firefox y Safari muestran la notificación sin ellos.
- Un sitio con un certificado autofirmado tampoco muestra botones.

### Cuándo llegan

- Solo mientras hay una pestaña de AnsibleForms abierta, aunque esté en segundo plano.
- Una vez, por muchas pestañas que haya abiertas.
- No para los pasos de un trabajo multistep, solo para el propio trabajo.
- No para el trabajo que estás mirando.
- Una notificación de aprobación se cierra sola cuando el job ya no espera tu voto (desde 7.12.0).
