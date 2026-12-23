---
layout: default
title: "Canales"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Canales de notificación
{: .no_toc }

Adónde van los mensajes: correo, Slack, Teams, Telegram, webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué es un canal

Un canal de notificación es un sitio al que AnsibleForms puede enviar un mensaje: un servidor de correo, un canal de Slack, un canal de Microsoft Teams, un chat de Telegram o cualquier dirección web que acepte JSON. Un admin añade los canales una vez, y los formularios los nombran luego en sus `notifications` y en su `approval` con `channels:`. Un formulario de parches nocturnos puede nombrar `ops-teams`, y cuando cambia el webhook de Teams, lo cambias en ese único canal, no en cada formulario.

Un mensaje que no se puede enviar se escribe en el registro. Nunca hace fallar el trabajo ni la aprobación de la que trataba.

---

## Los tipos

Cada canal tiene un tipo, elegido al crearlo. Cada tipo tiene aquí su propia página:

- [Correo](notification-channels/mail.html): correo a través de un servidor SMTP, la opción más habitual para las solicitudes de aprobación.
- [Microsoft 365](notification-channels/microsoft-365.html): correo a través de Microsoft 365 con un registro de aplicación en lugar de una contraseña, desde la 7.6.0.
- [Slack](notification-channels/slack.html): un mensaje en un canal de Slack, mediante un webhook entrante o, desde la 7.12.0, una app de Slack.
- [Microsoft Teams](notification-channels/teams.html): una tarjeta en un canal de Teams, mediante un webhook de Workflows.
- [Telegram](notification-channels/telegram.html): un mensaje de un bot en un chat de Telegram.
- [Webhook](notification-channels/webhook.html): una petición JSON a cualquier endpoint HTTP, como una herramienta de tickets, construida a partir de una plantilla.

Desde la 7.12.0, una solicitud de aprobación enviada a Slack, Teams, Telegram o por correo lleva **Aprobar** y **Rechazar** además del enlace al trabajo. Consulta [Solicitudes de aprobación](notifications/approvals.html).

---

## Añadir un canal

Los canales están en **Conexiones > Notificaciones**. La lista muestra si cada canal está activado, su nombre, su tipo y su descripción; el servidor de correo predeterminado lleva una etiqueta **Predeterminado** tras su tipo.

**Añadir canal de notificación** abre un diálogo por pasos. Primero el **Canal**: su nombre, que es lo que los formularios escriben en `channels:`, y una descripción opcional. Luego el **Tipo**, que no se puede cambiar después. Los pasos siguientes dependen del tipo y se explican en su página: un canal de correo pide su credencial y su remitente, un canal de Slack su forma de entrega y después su webhook o su app de Slack, un canal de Teams su webhook, un canal de Telegram su bot, un webhook su endpoint y su contenido.

Una vez creado, una fila abre la página del canal, con los demás pasos como pestañas tras **Detalles**, y **Enviar prueba**, **Eliminar** y **Guardar** arriba a la derecha. En **Detalles**, el interruptor **Activado** activa o desactiva el canal; un canal desactivado se omite y el registro lo indica. Un canal de correo tiene ahí también el interruptor **Predeterminado**; solo se desactiva al hacer predeterminado otro canal. Ambos se guardan con **Guardar**. El menú de la fila ofrece las mismas acciones: **Editar**, **Activar** o **Desactivar**, **Usar como predeterminado** para el correo, **Enviar prueba** y **Eliminar**.

---

## Quién puede cambiar los canales

Los admins, y los usuarios con la opción de rol `showConnectionsSettings`. Un usuario así no puede elegir una credencial que solo un admin puede nombrar (consulta [Quién puede cambiar una credencial](credentials.html#who-may-change-a-credential)). Cuando cambia adónde envía un canal, como la dirección de un webhook o la dirección de la Bot API de Telegram, el canal pierde la credencial que nombraba salvo que elija una en el mismo cambio, así que nunca se envía un token a un sitio nuevo sin que alguien lo decida. En un canal de correo que envía a través de Microsoft 365, solo un admin puede cambiar **Correo de** y **Enviar a través de**.

Un canal declarado en la [semilla de configuración](seed/) es de solo lectura en esta página, y aun así se puede probar. Los canales también pueden guardarse en un repositorio; consulta [Como código](notifications/as-code.html).
