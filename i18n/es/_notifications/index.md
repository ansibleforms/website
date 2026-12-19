---
layout: default
title: Notificaciones
nav_order: 1
permalink: /notifications/
translated_from: 88763d0ad478a07ded674cf26098f2d275df30e2
---

# Notificaciones
{: .no_toc }

Qué dice AnsibleForms a quién, cuándo, y por dónde lo envía
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué se envía

AnsibleForms informa de los jobs de tres maneras: un correo o mensaje de canal que pide un formulario, una solicitud de aprobación, y lo que se muestra en la propia aplicación.

| Qué | Cuándo | A quién | Se define en |
|---|---|---|---|
| [Notificaciones de jobs](jobs.html) | Un job termina, o le pasa algo (lanzado, aprobado, eliminado...) | Los `recipients` y `channels` del formulario | Las `notifications` del formulario |
| [Solicitudes de aprobación](approvals.html) | Un job espera una aprobación, en cada etapa; un breve seguimiento cuando la etapa se decide | Las `notifications` y `channels` de la aprobación | La `approval` del formulario |
| [La campana](in-the-app.html#the-bell) | Algo te espera: un job en pausa, una aprobación, un runner, un pull fallido | Tú, en la cabecera | Nada: sigue tus roles |
| [Notificaciones de escritorio](in-the-app.html#desktop-notifications) | Un job que lanzaste termina, un job espera tu aprobación | Tú, en este navegador | **Perfil > Preferencias** |

---

## Por dónde se envía

Los correos y mensajes de canal salen por los [canales de notificación](../notification-channels.html) que un admin añade en **Conexiones > Notificaciones**: servidores de correo, Microsoft 365, Slack, Microsoft Teams, Telegram y webhooks. Un formulario los nombra por su nombre. También pueden guardarse en un repositorio o en el config seed: ver [Como código](as-code.html).

Una notificación que no se puede enviar se escribe en el registro; nunca hace fallar un job ni una aprobación.

---

## En esta sección

| Página | Qué cubre |
|---|---|
| [Canales de notificación](../notification-channels.html) | Los servidores de correo y canales de chat, una página por tipo |
| [Notificaciones de jobs](jobs.html) | Las `notifications` de un formulario: quién se entera de sus jobs, y cuándo |
| [Solicitudes de aprobación](approvals.html) | Pedir una aprobación, Aprobar y Rechazar desde el mensaje, el seguimiento |
| [En la aplicación](in-the-app.html) | La campana y las notificaciones de escritorio |
| [Como código](as-code.html) | Los canales en un repositorio o en el config seed |
