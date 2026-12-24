---
layout: default
title: "Notificaciones"
parent: "Tu perfil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Notificaciones
{: .no_toc }

Notificaciones de escritorio sobre tus trabajos, y qué trabajos generan una
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los que siguen trabajos: entérate de lo que les pasa en tu escritorio mientras trabajas en otra ventana.

Desde la 7.12.0 es una vista propia, **Perfil > Notificaciones**. Antes era una pestaña en **Perfil > Preferencias** (desde la 7.3.0). Solo se muestra si tu rol te deja ver los trabajos (`showJobs`).

---

## Activarlas

Activa **Notificaciones de escritorio**, elige qué genera una y pulsa **Guardar**. Las opciones aparecen bajo el interruptor cuando está activado.

- El navegador pide permiso la primera vez; concédelo.
- Las opciones se guardan en este navegador, así que vuelve a elegirlas en otro. Una elección anterior a la 7.12.0 se conserva.
- Si el navegador bloquea el sitio, el interruptor se queda desactivado y lo indica: permite las notificaciones en los ajustes del navegador para el sitio, y vuelve a activarlo.
- El sitio debe estar en `https`: con `http` sin cifrar no se pueden mostrar notificaciones.

---

## Qué genera una

Cada evento tiene su propia opción, y está en **Desactivado**, para tus trabajos o para los de todos:

| Evento | Cuándo | Opciones | Al principio |
|---|---|---|---|
| **Fin de los trabajos** | Termina un trabajo que no lanzó una programación ni **Ejecutar más tarde**, sea cual sea su resultado | **Mis trabajos**, **Trabajos de todos** | **Mis trabajos** |
| **Trabajos fallidos** | Un trabajo, también uno programado, falla, se aborta, se rechaza o se abandona, o termina con un aviso | **Mis trabajos**, **Trabajos de todos** | **Desactivado** |
| **Inicio de los trabajos programados** | Una programación o **Ejecutar más tarde** lanza un trabajo | **Mis programaciones**, **Todas las programaciones** | **Desactivado** |
| **Fin de los trabajos programados** | Termina un trabajo que lanzó una programación o **Ejecutar más tarde** | **Mis programaciones**, **Todas las programaciones** | **Desactivado** |
| **Trabajos pendientes de aprobación** | Un trabajo se detiene para una aprobación | **Por aprobar por mí**, **De todos** | **Por aprobar por mí** |

- **Mis programaciones** son los trabajos que planificaste con **Ejecutar más tarde**. Las programaciones recurrentes no pertenecen a nadie, así que solo **Todas las programaciones** las incluye.
- **Por aprobar por mí** son los trabajos que puedes aprobar.
- Las opciones para los trabajos **De todos** solo se muestran si tu rol ve todos los trabajos (`showAllJobLogs` o `manageAllJobs`).

Un trabajo que encaja en varias opciones avisa una sola vez.

---

## Cuándo llegan

Las genera la propia aplicación, así que tiene que estar abierta:

- Solo mientras hay una pestaña de AnsibleForms abierta, aunque esté en segundo plano.
- Una vez, por muchas pestañas que haya abiertas.
- No para los pasos de un trabajo de varios pasos, solo para el propio trabajo.
- No para el trabajo que estás viendo, ni para la aprobación de un trabajo que lanzaste tú.

Un clic en una notificación abre su trabajo; un clic en una aprobación abre los trabajos que esperan aprobación.

---

## Aprobar y rechazar en la notificación

En Chrome y Edge, la notificación de una aprobación lleva **Aprobar** y **Rechazar**, que votan al momento, sin comentario.

- Firefox y Safari muestran la notificación sin ellos.
- Un sitio con un certificado autofirmado tampoco muestra botones.
- Desde la 7.12.0 se cierra sola cuando el trabajo ya no espera tu voto.

Las demás formas de responder están en [Responder a una aprobación](approvals/answering.html#where-you-can-answer).
