---
layout: default
title: "Slack"
parent: "Canales"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 8d2f2ee8ce1f454f4a39fa11bc06d3116e03c9e8
---

# Slack
{: .no_toc }

Un mensaje en un canal de Slack, mediante un webhook entrante
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirve

Un canal de Slack publica mensajes en un canal de tu espacio de trabajo de Slack, por ejemplo `#ops`: una ejecución nocturna de parches fallida, o una solicitud de aprobación que el equipo puede atender desde el móvil. AnsibleForms publica mediante un webhook entrante, una dirección secreta que Slack te da para ese canal, así que Slack nunca necesita llegar a AnsibleForms.

Publica de una de dos formas, su **Entrega**. Un **Webhook entrante** es lo más sencillo: sus botones Aprobar y Rechazar abren AnsibleForms, donde el aprobador confirma. Una **App de Slack**, desde la 7.12.0, permite a los aprobadores votar en el propio Slack, como explica [Votar desde Slack](#voting-from-slack).

---

## Crear el webhook en Slack

Un webhook entrante pertenece a una app de Slack, que creas una vez para tu espacio de trabajo:

1. En [api.slack.com/apps](https://api.slack.com/apps), elige **Create New App**, luego **From scratch**, y elige tu espacio de trabajo.
2. En **Incoming Webhooks**, activa **Activate Incoming Webhooks**.
3. Elige **Add New Webhook to Workspace**, elige el canal, como `#ops`, y autorízalo.
4. Copia la URL del webhook. Empieza por `https://hooks.slack.com/services/`.

Cada canal de Slack necesita su propio webhook: para `#ops` y `#dba-approvals`, añade dos webhooks y dos canales en AnsibleForms.

---

## Añadirlo

En **Conexiones > Notificaciones**, **Añadir canal de notificación**, ponle un nombre como `ops-slack` y elige el tipo **Slack**. En el paso **Entrega** (desde la 7.12.0), deja **Webhook entrante**. El paso **Webhook** pide una sola cosa, el **Webhook**: pega la URL que copiaste.

Cualquiera que tenga esa dirección puede publicar en tu canal, así que AnsibleForms la trata como un secreto: se guarda cifrada y no se vuelve a mostrar una vez guardada. Para cambiarla, pega una nueva.

---

## Qué publica

Cada mensaje tiene su título en negrita, su texto y botones debajo:

- Una [notificación de trabajo](../notifications/jobs.html) tiene un botón, al trabajo.
- Una [solicitud de aprobación](../notifications/approvals.html) tiene, desde la 7.12.0, **Aprobar**, **Rechazar** y **Abrir el trabajo**. Aprobar y Rechazar abren la revisión del trabajo en AnsibleForms con esa opción lista; el aprobador aún confirma allí, tras iniciar sesión si hace falta.
- Cuando se decide una etapa de aprobación, llega un breve seguimiento, como "Job 42: approved by maria at 10:42", con un botón al trabajo (desde la 7.12.0). Un mensaje publicado mediante un webhook no se puede cambiar después, así que el seguimiento es como el canal se entera del resultado.

Sin **URL raíz pública** (**Sistema > General**, pestaña **Servidor**) los mensajes no llevan botones, ya que no hay ninguna dirección a la que enlazar. Solo se mantienen los botones Aprobar y Rechazar de una app de Slack, ya que votan en Slack.

---

## Como código

En un repositorio o en la semilla de configuración, el webhook sale de una variable de entorno, así que nunca está en git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Consulta [Como código](../notifications/as-code.html).

---

## Probar

**Enviar prueba**, en la página del canal o en el menú de su fila, publica un mensaje de prueba en el canal de Slack. La prueba usa el canal tal como está guardado, así que guarda antes tus cambios, y funciona en un canal desactivado. Si falla, el diálogo dice por qué.

---

## Votar desde Slack

Desde la 7.12.0 un canal de Slack puede publicar mediante una app de Slack en lugar de un webhook. Sus solicitudes de aprobación llevan entonces botones **Aprobar** y **Rechazar** que votan en el propio Slack, después de que Slack pida al aprobador que confirme. El mensaje se edita en cada voto, como "Approved by maria at 10:42. 1 of 2 approvals.", y pierde sus botones una vez decidida la etapa.

Nada de internet necesita llegar a AnsibleForms. AnsibleForms abre él mismo una conexión con Slack (Slack lo llama Socket Mode), y los clics vuelven por ella.

### Crear la app de Slack

1. En [api.slack.com/apps](https://api.slack.com/apps), elige **Create New App**, luego **From an app manifest**, y elige tu espacio de trabajo.
2. Pega el manifiesto de abajo y crea la app.
3. En **Basic Information**, crea un **App-Level Token** con el ámbito `connections:write`. Empieza por `xapp-`.
4. En **Install App**, instálala en tu espacio de trabajo y copia el **Bot User OAuth Token**. Empieza por `xoxb-`.
5. En el canal de Slack, invita al bot con `/invite @AnsibleForms` y copia el ID del canal del final de sus detalles, como `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Crea una app de Slack para cada instancia de AnsibleForms. Slack entrega cada clic a una sola conexión de una app, así que una instancia de pruebas y una de producción que compartan una app perderían cada una parte de los clics.

### Añadirlo en AnsibleForms

Primero guarda cada token en una credencial de tipo **api** en **Conexiones > Credenciales**, con el token como contraseña: una para el token del bot y otra para el token de nivel de app. Luego añade el canal con el tipo **Slack** y la entrega **App de Slack**. Pide la credencial del **Token del bot** y la del **Token de la app**, y después el **ID del canal**.

Una vez guardado, la página del canal muestra su **Conexión**: conectado, o por qué no. **Enviar prueba** comprueba los dos tokens y publica un mensaje de prueba, así que un bot al que no se invitó al canal se nota enseguida.

### Quién vota

La persona que hace clic es el usuario de AnsibleForms con la misma dirección de correo que su cuenta de Slack: un usuario local, o un usuario de un directorio o de inicio de sesión único que ya inició sesión antes en AnsibleForms. Su voto cuenta como uno dado en la aplicación: se aplican los aprobadores de la aprobación, las delegaciones, el número de aprobaciones necesarias y la regla de que un solicitante no aprueba su propio trabajo. La salida del trabajo lo indica, como "approved by maria, in Slack".

Cuando un clic no puede contar, solo la persona que hizo clic ve el motivo en Slack: su correo no coincide con ningún usuario, lo tienen varios usuarios, la persona no es aprobador de esta etapa, o la etapa ya está decidida.

### Como código

Un canal con una app de Slack nombra sus dos credenciales, declaradas aquí junto a él, con los tokens en variables de entorno:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Un canal de app de Slack llama a `https://slack.com/api`. Para otro Slack, como GovSlack, define en él `api_url` con la dirección de su Web API: no tiene ningún campo en la aplicación.
