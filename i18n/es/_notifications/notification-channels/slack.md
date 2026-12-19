---
layout: default
title: Slack
parent: Canales de notificación
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Un mensaje en un canal de Slack, mediante un webhook entrante
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Crear el webhook

Slack publica mediante un webhook entrante de una app de Slack:

1. En [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) en tu espacio de trabajo.
2. En **Incoming Webhooks**, activa **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, elige el canal y autorízalo.
4. Copia la URL del webhook, `https://hooks.slack.com/services/...`.

---

## El canal

En **Conexiones > Notificaciones**, **Añadir canal de notificación** con el tipo **Slack**. Su paso **Webhook** tiene un campo:

| Campo | Significado |
|---|---|
| Webhook | La URL del webhook entrante. |

La dirección es el secreto que permite a cualquiera publicar en el canal: se guarda cifrada y no se vuelve a mostrar una vez guardada.

En un repositorio o en el config seed, el canal es `type: slack` con `webhook_url: ${SLACK_WEBHOOK}`; ver [Como código](../notifications/as-code.html).

---

## Qué publica

Un mensaje con el título en negrita, el texto y botones:

| Qué | Botones |
|---|---|
| Una [notificación de job](../notifications/jobs.html) | Uno al job |
| Una [solicitud de aprobación](../notifications/approvals.html) | **Aprobar**, **Rechazar** y **Abrir el job** (desde 7.12.0) |
| Una etapa decidida | Un breve seguimiento, "Job 42: approved by maria at 10:42", con un botón al job (desde 7.12.0) |

**Aprobar** y **Rechazar** abren el diálogo de revisión del job en AnsibleForms con esa opción; el voto sigue siendo un clic allí. Sin **URL raíz pública** los mensajes no llevan botones.

Un mensaje publicado mediante un webhook entrante tampoco se puede cambiar: lo que pasó con una aprobación llega como seguimiento.

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, publica un mensaje de prueba en el canal: ver [Probar un canal](testing.html).
