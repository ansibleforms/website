---
layout: default
title: "Solicitudes de aprobación"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Solicitudes de aprobación
{: .no_toc }

Pedir una aprobación por correo o chat, y decidir desde el mensaje
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cómo funciona

Cuando un trabajo llega a un [punto de aprobación](../forms/approval.html), se detiene y espera una decisión. AnsibleForms envía entonces una solicitud de aprobación a las personas que pueden decidir, por correo, en un chat, o de las dos formas. Leen lo que el trabajo quiere hacer y responden desde el propio mensaje.

Un cambio en una base de datos de producción, por ejemplo:

1. Ann lanza el formulario; el trabajo se detiene en su aprobación.
2. El equipo de DBA recibe un correo y un mensaje en su canal de Teams.
3. Maria pulsa **Aprobar** en su móvil, confirma, y el trabajo se ejecuta.
4. El canal de Teams recibe una breve nota: "Job 42: approved by maria at 10:42".

---

## A quién se pregunta

La aprobación nombra adónde va su solicitud, en dos listas:

- `notifications`: las direcciones de correo que reciben el correo de aprobación.
- `channels`: los [canales de notificación](../notification-channels.html) que la reciben como mensaje.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Algunos detalles:

- Un canal de correo en `channels` envía el correo de aprobación por ese servidor.
- Quién puede decidir sale de `roles`, `groups` y `users`, no de estas listas.
- Enviar una solicitud a alguien no lo convierte en aprobador.

### Con etapas

Cuando la aprobación tiene [etapas](../forms/approval.html), cada etapa pregunta al empezar:

- Su título dice qué etapa es: "Production database change: DBAs (stage 2 of 2)".
- Una etapa puede nombrar sus propias `notifications` y `channels`.
- Una etapa que no nombra ninguna usa las de la aprobación.

Así se puede preguntar al jefe de equipo por correo, y a los DBA más tarde en su propio canal.

---

## Decidir desde el mensaje

Desde la 7.12.0 cada solicitud lleva tres botones:

- **Aprobar**: abre la revisión del trabajo con Aprobar listo.
- **Rechazar**: abre la revisión del trabajo con Rechazar listo.
- **Abrir el trabajo**: abre la página del trabajo.

Dónde aparecen:

- **Correo, Microsoft Teams y Slack**: como botones.
- **Telegram**: como enlaces en el texto.
- **Webhook**: como {% raw %}`{{approveLink}}`{% endraw %} y {% raw %}`{{rejectLink}}`{% endraw %}, para su contenido.

Aprobar y Rechazar llevan a AnsibleForms, donde el aprobador confirma con un clic. Quien no ha iniciado sesión la inicia primero, también con inicio de sesión único, y llega al mismo diálogo. Con una [app de Slack](../notification-channels/slack.html#voting-from-slack), los aprobadores votan en cambio en el propio Slack.

### Por qué un enlace es seguro

- El enlace no decide nada por sí solo: el aprobador aún confirma.
- El voto se comprueba como cualquier otro, así que solo un aprobador de esa etapa puede darlo.
- Un escáner de correo o una vista previa de chat que abra el enlace no cambia nada.
- Un enlace de una etapa ya terminada dice que la aprobación ya está decidida.

Un enlace tiene este aspecto: `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Qué necesitan los enlaces

Los enlaces se construyen a partir de la dirección propia de la aplicación, la **URL raíz pública** en **Sistema > General**, en la pestaña **Servidor** (consulta [Detrás de un proxy inverso](../production/reverse-proxy.html)). Sin ella, no se envía ningún correo de aprobación, y las solicitudes en Teams, Telegram y Slack no llevan enlaces. Solo una [app de Slack](../notification-channels/slack.html#voting-from-slack) conserva sus botones Aprobar y Rechazar, que votan en Slack.

---

## Cuando se decide una etapa

Desde la 7.12.0 los canales también se enteran de cómo terminó cada etapa, para que nadie abra una solicitud que otra persona ya respondió.

- **Microsoft Teams y Slack**: un breve seguimiento cuando termina la etapa.
- **Telegram**: su mensaje se edita en cada voto, y pierde sus enlaces al final.
- **App de Slack**: su mensaje se edita en cada voto, y pierde sus botones al final.
- **Correo y webhooks**: nada más tras la solicitud.

Un seguimiento dice cómo terminó la etapa y quién decidió:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- lo mismo para una etapa que caducó, se abortó o cuyo trabajo se eliminó.

Llega una vez por etapa, voten cuantos voten, así que una etapa que necesita tres aprobaciones no llena el canal. Las horas están en la zona horaria de la aplicación (**Configuración > Apariencia > Valores predeterminados**). El voto de un delegado dice por quién: "approved by john, for ldap/maria" (consulta [Delegación](../forms/approval.html)).
