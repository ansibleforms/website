---
layout: default
title: Qué se envía
nav_order: 1
permalink: /notifications/
translated_from: 967ee22691da03037f4922cfd4e1802f8f1ed961
---

# Qué se envía
{: .no_toc }

Cada mensaje que envía AnsibleForms, cuándo y a quién
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Mensajes sobre trabajos

Un formulario puede contar a la gente cómo van sus trabajos. Sus notificaciones envían novedades por correo, Slack, Microsoft Teams, Telegram o un webhook: cuando un trabajo termina con un estado dado, o cuando le pasa algo, como su lanzamiento o su aprobación. Una ejecución nocturna de parches que falla puede enviar un correo al equipo de operaciones y publicar en su canal de Teams, mientras que una que sale bien no dice nada. Consulta [Notificaciones de jobs](jobs.html).

---

## Solicitudes de aprobación

Un trabajo que necesita una aprobación la pide. La `approval` del formulario nombra las direcciones de correo y los canales a los que preguntar, para cada etapa cuando la aprobación tiene varias, y cada etapa pregunta al empezar. Desde la 7.12.0 el mensaje lleva **Aprobar** y **Rechazar**, que abren la revisión del trabajo en AnsibleForms con esa opción lista, así que un aprobador decide en dos clics desde un correo o un chat. Una vez decidida la etapa, Slack y Teams reciben un breve seguimiento que dice quién la decidió y cuándo, y el mensaje de Telegram se edita para decirlo. Consulta [Solicitudes de aprobación](approvals.html).

---

## En la aplicación

Algunos avisos nunca salen de AnsibleForms. La campana de la cabecera cuenta lo que te espera, como un trabajo que espera tu aprobación, un trabajo en pausa o un pull de repositorio fallido; sigue tus roles y no necesita ningún ajuste. Las notificaciones de escritorio aparecen en tu navegador cuando termina un trabajo que lanzaste o un trabajo espera tu aprobación; las activas en **Perfil > Preferencias**. Consulta [En la aplicación](in-the-app.html).

---

## Por dónde se envía

Los correos y los mensajes de chat salen por los [canales de notificación](../notification-channels.html) que un admin añade en **Conexiones > Notificaciones**: servidores de correo, Microsoft 365, Slack, Microsoft Teams, Telegram y webhooks. Un formulario nombra un canal por su nombre, así que el webhook o la contraseña de un canal se cambia en un solo sitio. Los canales también pueden guardarse en un repositorio o en el config seed, como se describe en [Como código](as-code.html).

Un mensaje que no se puede enviar se escribe en el registro. Nunca hace fallar un trabajo ni una aprobación.
