---
layout: default
title: "Telegram"
parent: "Canales"
nav_order: 5
translated_from: e89c713cb55a6ed8a869dd7283de08d53f42a9a5
---

# Telegram
{: .no_toc }

Un mensaje de un bot en un chat, grupo o canal de Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirve

Un canal de Telegram hace que un bot tuyo publique en un chat, grupo o canal de Telegram, por ejemplo el grupo de guardia: una ejecución nocturna de parches fallida, o una solicitud de aprobación con sus enlaces. AnsibleForms llama a la Bot API de Telegram; Telegram nunca necesita llegar a AnsibleForms.

---

## Qué necesitas antes

Un bot y el id del chat en el que publica:

1. En Telegram, habla con **@BotFather**, envía `/newbot` y responde a sus preguntas. Te contesta con el token del bot, como `123456789:AAE...`.
2. Añade el bot al grupo o canal en el que debe publicar. En un canal, hazlo admin con permiso para publicar mensajes.
3. Busca el id del chat: envía un mensaje en el grupo, abre `https://api.telegram.org/bot<token>/getUpdates` en un navegador y lee `chat.id` en la respuesta. El id de un grupo o de un canal es un número negativo, como `-1001234567890`.

En AnsibleForms, guarda el token en una credencial: en [Conexiones > Credenciales](../credentials.html), crea una credencial **api** cuya contraseña sea el token del bot.

---

## Añadirlo

En **Conexiones > Notificaciones**, **Añadir canal de notificación**, ponle un nombre como `oncall-telegram` y elige el tipo **Telegram**. Siguen dos pasos:

- **Credenciales**: el **Token del bot**, la credencial api que creaste.
- **Bot**: el **Id del chat** en el que publica el bot, y la **Dirección de la Bot API**, que dejas vacía salvo que tengas un servidor Bot API propio; vacía significa `api.telegram.org`.

---

## Qué publica

Cada mensaje tiene su título en negrita, su texto y enlaces debajo:

- Una [notificación de trabajo](../notifications/jobs.html) tiene un enlace al trabajo.
- Una [solicitud de aprobación](../notifications/approvals.html) tiene, desde la 7.12.0, **Aprobar**, **Rechazar** y **Abrir el trabajo** como enlaces en el texto. Aprobar y Rechazar abren la revisión del trabajo en AnsibleForms con esa opción lista; el aprobador aún confirma allí. Son enlaces y no botones porque Telegram rechaza los botones hacia direcciones que considera no válidas, como un nombre de intranet, y descartaría el mensaje entero.
- A diferencia de Slack y Teams, un mensaje de Telegram se puede editar: desde la 7.12.0 la propia solicitud de aprobación se actualiza en cada voto, como "Approved by maria at 10:42. 1 of 2 approvals.", y pierde sus enlaces Aprobar y Rechazar una vez decidida la etapa.

Sin **URL raíz pública** (**Sistema > General**, pestaña **Servidor**) los mensajes no llevan enlaces.

---

## Como código

En un repositorio o en la semilla de configuración, el canal nombra su credencial:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Consulta [Como código](../notifications/as-code.html).

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, hace que el bot publique un mensaje de prueba en el chat. La prueba usa el canal tal como está guardado, así que guarda antes tus cambios, y funciona en un canal desactivado. Si falla, el diálogo dice por qué.
