---
layout: default
title: Microsoft Teams
parent: Canales de notificación
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Una tarjeta en un canal de Teams, mediante un webhook de Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Crear el webhook

Teams publica mediante un webhook de Workflows del canal:

1. En Teams, en el canal, abre **...** > **Workflows**.
2. Elige **Post to a channel when a webhook request is received**, ponle nombre y confirma el equipo y el canal.
3. Copia la URL que muestra el workflow una vez creado.

---

## El canal

En **Conexiones > Notificaciones**, **Añadir canal de notificación** con el tipo **Microsoft Teams**. Su paso **Webhook** tiene un campo:

| Campo | Significado |
|---|---|
| Webhook | La URL del webhook de Workflows. |

La dirección es el secreto que permite a cualquiera publicar en el canal: se guarda cifrada y no se vuelve a mostrar una vez guardada.

En un repositorio o en el config seed, el canal es `type: teams` con `webhook_url: ${TEAMS_WEBHOOK}`; ver [Como código](../notifications/as-code.html).

---

## Qué publica

Una Adaptive Card con el título en negrita, el texto y botones:

| Qué | Botones |
|---|---|
| Una [notificación de job](../notifications/jobs.html) | Uno al job |
| Una [solicitud de aprobación](../notifications/approvals.html) | **Aprobar**, **Rechazar** y **Abrir el job** (desde 7.12.0) |
| Una etapa decidida | Un breve seguimiento, "Job 42: approved by maria at 10:42", con un botón al job (desde 7.12.0) |

**Aprobar** y **Rechazar** abren el diálogo de revisión del job en AnsibleForms con esa opción; el voto sigue siendo un clic allí. Sin **URL raíz pública** los mensajes no llevan botones.

Una tarjeta publicada ya no se puede cambiar: lo que pasó con una aprobación llega como seguimiento.

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, publica un mensaje de prueba en el canal: ver [Probar un canal](testing.html).
