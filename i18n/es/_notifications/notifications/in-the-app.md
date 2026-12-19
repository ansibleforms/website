---
layout: default
title: En la aplicación
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# En la aplicación
{: .no_toc }

La campana de la cabecera y las notificaciones de tu escritorio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campana

Desde 7.12.0 la campana de la cabecera reúne lo que te espera, con un contador rojo del total.

Un clic siempre abre su menú, que solo lista las filas con algo en espera, cada una con un contador naranja, en este orden:

| Fila | Cuenta | Visible para | Un clic abre |
|---|---|---|---|
| **Trabajos en pausa** | Los trabajos en pausa que ves en **En pausa**: todos para un administrador o un rol con `showAllJobLogs` o `manageAllJobs`, si no los tuyos. Un trabajo multistep cuenta una vez, no sus pasos | Los usuarios que ven la página Trabajos | **Trabajos > En pausa** |
| **Trabajos pendientes de aprobación** | Los trabajos que esperan una aprobación que uno de tus roles puede dar, todos para un administrador | Los usuarios que ven la página Trabajos | **Trabajos > Esperando aprobación** |
| **Runners pendientes de aprobación** | Los [runners que pidieron unirse](../runners/list.html#approving-a-runner) | Los roles con `showSettings` o `showConnectionsSettings` | **Conexiones > Runners** |
| **Builders pendientes de aprobación** | Los [builders que pidieron unirse](../rte/builder.html#joining-the-controller) | Los mismos | **Conexiones > Builders** |
| **Repositorios con un pull fallido** | Los [repositorios](../repositories/adding.html#the-repositories-page) cuyo último pull falló | Los mismos | **Conexiones > Repositorios** |
| **Repositorios con un push fallido** | Los repositorios cuyo último push falló | Los mismos | **Conexiones > Repositorios** |

La etiqueta de una fila sigue a su contador: **Trabajo en pausa** para uno, **Trabajos en pausa** para varios, y así en cada fila.

Una fila sale del menú por sí sola en cuanto se atiende su causa: el trabajo reanudado o abortado, el trabajo, runner o builder aprobado o rechazado, el siguiente pull o push correcto. Los contadores se actualizan en directo, sin recargar.

Si no hay nada en espera, la campana no muestra contador y su menú muestra una sola línea gris con una marca, **Nada pendiente**.

Hasta 7.11 la campana solo contaba los trabajos y runners pendientes de aprobación, y abría su lista cuando solo esperaba uno de los dos.

---

## Notificaciones de escritorio

Las notificaciones de escritorio se activan en **Perfil > Preferencias**.

Desde 7.3.0 la pestaña **Notificaciones** activa las notificaciones de escritorio en este navegador, para los usuarios cuyo rol define `showJobs`.

El navegador pide su permiso la primera vez. Cuando bloquea las notificaciones del sitio, el interruptor se queda desactivado e indica cómo permitirlas, y un sitio en `http` sin cifrar no puede mostrarlas en absoluto. Una vez activadas, llega una notificación:

| Cuándo | Qué dice | Al hacer clic en ella |
|---|---|---|
| Termina un trabajo que has lanzado | El formulario y su resultado, como *Patch Linux servers: Correcto*, con el número de trabajo y la duración | Trae la pestaña al frente en ese trabajo |
| Un trabajo espera tu aprobación | El formulario, el número de trabajo y quién lo lanzó, con los botones **Aprobar** y **Rechazar** | Abre los trabajos que esperan aprobación |

Los botones **Aprobar** y **Rechazar** aparecen en Chrome y Edge; Firefox y Safari muestran la notificación sin ellos, igual que un sitio con un certificado autofirmado, porque los botones necesitan un service worker. Las notificaciones solo llegan mientras hay una pestaña de AnsibleForms abierta, aunque esté en segundo plano: no se envía nada cuando todas las pestañas están cerradas. Cada una se muestra una vez, por muchas pestañas que haya abiertas, y los pasos de un trabajo de varios pasos y el trabajo que estás mirando no generan notificaciones.
