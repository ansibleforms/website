---
layout: default
title: Solicitudes de aprobación
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Solicitudes de aprobación
{: .no_toc }

Pedir una aprobación por correo o canal, y decidir desde el mensaje
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A quién se pregunta

Cuando un job llega a un [punto de aprobación](../forms/approval.html), espera y sale la solicitud de la aprobación:

- `notifications`: las direcciones de correo que reciben el correo de aprobación;
- `channels`: los [canales de notificación](../notification-channels.html) que reciben el mensaje de aprobación, Slack, Microsoft Teams, Telegram o un webhook. Un canal de correo de la lista envía el correo de aprobación por ese servidor en lugar del predeterminado.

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

Con [etapas](../forms/approval.html#approvers-and-stages), cada etapa envía su propia solicitud al empezar, titulada con la etapa ("Título: DBAs (etapa 2 de 2)"). Una etapa puede nombrar sus propias `notifications` y `channels`; sin ellas usa las de la aprobación.

---

## Enlaces Aprobar y Rechazar

Desde 7.12.0 la solicitud tiene tres botones, **Aprobar**, **Rechazar** y **Abrir el job**: en la tarjeta de Teams, en el mensaje de Slack, en el correo, y como enlaces en el texto de Telegram. Un webhook recibe los dos primeros como `{{approveLink}}` y `{{rejectLink}}`.

**Aprobar** y **Rechazar** abren el diálogo de revisión del job con esa opción marcada, tras iniciar sesión si hace falta (inicio de sesión único también):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Un enlace no decide nada por sí solo: el aprobador aún pulsa la opción en el diálogo, comprobada como cualquier otro voto, así que un escáner de correo que lo abra no cambia nada. Un enlace de una etapa terminada dice que la aprobación ya está decidida, y a quien no puede decidir se le avisa. Sin **URL raíz pública** (**Sistema > General**, pestaña **Servidor**, ver [Proxy inverso](../production/reverse-proxy.html)), los mensajes no llevan enlaces.

---

## Cuando una etapa se decide

Desde 7.12.0 los canales saben cómo terminó:

| Canal | Qué recibe |
|---|---|
| Microsoft Teams, Slack | Un breve seguimiento cuando termina la etapa: "Job 42: approved by maria at 10:42", o rechazado, caducado, abortado, eliminado |
| Telegram | Su mensaje editado en cada voto, con quién votó y cuándo, y sin sus enlaces Aprobar y Rechazar cuando termina la etapa |
| Correo, webhook | Nada más |

Las horas están en la zona horaria de la aplicación (**Configuración > Apariencia > Valores predeterminados**). Un seguimiento llega una vez por etapa, voten cuantos voten. El voto de un delegado dice por quién: "approved by john, for ldap/maria" (ver [Delegación](../forms/approval.html#delegation)).
