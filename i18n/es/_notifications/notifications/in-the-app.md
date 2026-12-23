---
layout: default
title: "En la aplicación"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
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
- **Builders pendientes de aprobación**: [builders](../rte/builder/installing.html#joining-the-controller) que pidieron unirse. Abre **Conexiones > Builders**.
- **Repositorios con un pull fallido**: [repositorios](../repositories/adding.html#the-repositories-page) cuyo último pull falló. Abre **Conexiones > Repositorios**.
- **Repositorios con un push fallido**: repositorios cuyo último push falló. Abre **Conexiones > Repositorios**.

En los trabajos en pausa, un admin cuenta los de todos los usuarios, igual que un rol con `showAllJobLogs` o `manageAllJobs`; cualquier otro cuenta los suyos. En las aprobaciones, un admin cuenta todos los trabajos que esperan, y cualquier otro los que puede aprobar, también en nombre de un usuario al que sustituye; un trabajo en el que ya votaste deja de contar. Un trabajo de varios pasos cuenta una vez, no cada uno de sus pasos. Las filas de trabajos se muestran a los usuarios que ven la página Trabajos; las de runners, builders y repositorios, a los roles con `showSettings` o `showConnectionsSettings`. Una etiqueta sigue a su contador: **Trabajo en pausa** para uno y **Trabajos en pausa** para varios.

Una fila sale del menú por sí sola en cuanto se atiende su causa: el trabajo reanudado o abortado, el runner aprobado, el siguiente pull correcto. Los contadores se actualizan en directo, sin recargar. Si no hay nada en espera, la campana no muestra contador y su menú dice **Nada pendiente**.

Hasta la 7.10, la campana solo contaba los trabajos y runners pendientes de aprobación.

---

## Notificaciones de escritorio

Las notificaciones de escritorio aparecen en tu ordenador, fuera del navegador, así que te enteras de lo que pasa con tus trabajos mientras trabajas en otra cosa: cuando uno termina o falla, cuando una programación inicia uno o cuando uno espera tu aprobación.

Cada usuario las activa para su propio navegador en **Perfil > Notificaciones**: consulta [Notificaciones](../profile/notifications.html) en Tu perfil.
