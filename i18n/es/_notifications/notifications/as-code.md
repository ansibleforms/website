---
layout: default
title: "Como código"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Como código
{: .no_toc }

Los canales de notificación en un repositorio o en la semilla de configuración
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Por qué guardarlos como código

Los canales se suelen añadir a mano en **Conexiones > Notificaciones**. También pueden estar en archivos: en un repositorio git, revisados y versionados como los formularios, o en la semilla de configuración, que configura una instancia nueva de una vez. Un equipo que tiene un AnsibleForms de pruebas y otro de producción puede así dar a ambos los mismos canales, cada uno apuntando a su propio webhook mediante una variable de entorno.

Los secretos nunca van en estos archivos. La dirección de un webhook es una referencia `${ENV}`, y una contraseña o un token es una credencial que el canal nombra.

---

## En un repositorio

Un repositorio con el tipo de uso **Notificaciones** (`use_for_notifications`) guarda los canales en una lista `controller_notifications:`, en cualquiera de sus archivos YAML. Cada entrada se encuentra por su `name`, así que renombrar una crea un canal nuevo (consulta [Configuración en git](../repositories/config-as-code.html)).

Un ejemplo de cada tipo:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # una credencial smtp: servidor, puerto, TLS e inicio de sesión
    from_address: ansibleforms@example.com
    is_active: true                  # el canal de correo con el que la aplicación envía su propio correo

  - name: m365
    type: mail
    credential: m365-mail            # una credencial entraid: correo a través de Microsoft 365
    send_through: graph              # graph (el predeterminado) o smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # un webhook entrante de Slack

  - name: dba-slack
    type: slack
    delivery: app                    # una app de Slack, desde la 7.12.0
    chat_id: C0123456789             # el ID del canal de Slack
    token_credential: slack-bot      # una credencial api cuya contraseña es el token del bot
    app_token_credential: slack-app  # una credencial api cuya contraseña es el token de nivel de app

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # un webhook de Workflows de Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # el chat, grupo o canal en el que publica el bot
    token_credential: telegram-bot   # una credencial api cuya contraseña es el token del bot

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # enviado como token bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Cada entrada puede indicar también `enabled: false` para mantener un canal desactivado, y `description` para una línea sobre él. Solo un canal de correo puede ser `is_active`.

---

## En la semilla de configuración

La [semilla de configuración](../seed/) declara las mismas entradas en su sección `notifications:`, bajo `items:` (`notification_channels` antes de la 7.8.0). Un canal que declara la semilla es de solo lectura en su página de la aplicación. El [ejemplo de semilla](../seed/example.html) muestra el archivo completo.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
