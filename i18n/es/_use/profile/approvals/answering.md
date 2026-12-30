---
layout: default
title: "Responder a una aprobación"
parent: "Aprobaciones"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Responder a una aprobación
{: .no_toc }

Aprobar o rechazar un trabajo en la aplicación, en Slack, o desde un mensaje en Teams, Telegram o tu correo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los que aprueban trabajos: dónde te llegan las solicitudes, cómo responder y qué hace tu respuesta.

---

## Los trabajos que esperan tu respuesta

Un formulario puede tener un [punto de aprobación](../../forms/approval.html): su trabajo se detiene ahí, en el estado `approve`, hasta que las personas que nombra hayan respondido. Te enteras en varios sitios:

- **La campana** de la cabecera cuenta los trabajos que esperan una aprobación que puedes dar (consulta [En la aplicación](../../notifications/in-the-app.html)).
- **Trabajos > Esperando aprobación** los lista.
- **Una notificación de escritorio**, si las activaste (consulta [Notificaciones](../notifications.html)).
- **Un mensaje** en Slack, Microsoft Teams, Telegram o tu correo, cuando el formulario envía uno allí.

---

## Dónde puedes responder

Desde la 7.12.0 un mensaje lleva también **Aprobar** y **Rechazar**, así que puedes empezar allí donde lo leas:

| Dónde | Qué hacen Aprobar y Rechazar |
|---|---|
| **La aplicación** | Decides en la revisión del trabajo, con un comentario si quieres |
| **Slack**, mediante una app de Slack | Votas en el propio Slack, después de que Slack te pida que confirmes |
| **Slack**, mediante un webhook | Abren la revisión del trabajo en AnsibleForms, donde confirmas |
| **Microsoft Teams** | Abren la revisión del trabajo en AnsibleForms, donde confirmas |
| **Telegram** | Abren la revisión del trabajo en AnsibleForms, donde confirmas; son enlaces en el texto |
| **Correo** | Abren la revisión del trabajo en AnsibleForms, donde confirmas |
| **Una notificación de escritorio**, en Chrome y Edge | Votas al momento, sin abrir la aplicación |

Si no has iniciado sesión, un enlace te lleva primero por el inicio de sesión y después a la revisión. Un enlace cuya aprobación ya está decidida lo indica y no cambia nada.

Un admin elige cómo funciona Slack al añadir el canal (consulta [Votar desde Slack](../../notification-channels/slack.html#voting-from-slack)). Para votar en Slack, tu cuenta de Slack necesita la misma dirección de correo que tu usuario de AnsibleForms. Si inicias sesión mediante un directorio o un inicio de sesión único, tienes que haber iniciado sesión antes en AnsibleForms. El aspecto de cada mensaje está en [Solicitudes de aprobación](../../notifications/approvals.html).

---

## Aprobar o rechazar

**Revisar aprobación**, en la página del trabajo o en el menú de su fila, muestra qué se pide, el formulario, quién lanzó el trabajo y cuándo. También muestra cuántas aprobaciones tiene hasta el momento y cuándo caduca, si el formulario lo define o, desde la 7.14.0, la instancia tiene un [límite de tiempo](../../forms/approval.html#a-time-limit).

| Respuesta | Qué ocurre |
|---|---|
| **Aprobar** | El trabajo sigue, o espera a los demás aprobadores o a su siguiente etapa |
| **Rechazar** | El trabajo termina como `rejected`, digan lo que digan los demás aprobadores. En un [workflow](../../workflows/running.html#approvals) solo falla la aprobación, y el workflow sigue por sus enlaces *si falla* |

Desde la 7.12.0 puedes añadir un **Comentario**, como un número de ticket o el motivo de un rechazo. Se guarda con tu voto. Un voto desde Slack o desde una notificación de escritorio no lleva comentario.

Votas una sola vez en una aprobación, y después no puedes cambiar tu voto.

---

## Qué no puedes aprobar

Un aprobador puede verse rechazado en dos casos, para que más de una persona mire un trabajo:

- **Un trabajo que lanzaste tú**, salvo que su formulario defina `allowSelf`. Si eres uno de sus aprobadores, aún puedes rechazarlo, para retirarlo.
- **Una segunda etapa del mismo trabajo** (desde la 7.12.0), cuando aprobaste una anterior, salvo que su formulario defina `allowSameApprover`.

Ninguno de los dos se aplica a un admin, que puede aprobar cualquier trabajo.

---

## Varios aprobadores, etapas y límites de tiempo

Desde la 7.12.0 un formulario puede pedir más de una respuesta, o una respuesta a tiempo:

- **Varios aprobadores**: el trabajo espera hasta que hayan aprobado suficientes personas distintas, por ejemplo 2 de 3. Un solo rechazo basta para denegarlo.
- **Etapas**: un grupo aprueba después de otro, por ejemplo un jefe de equipo y luego los DBA. Se te pregunta cuando empieza tu etapa.
- **Un límite de tiempo**: cuando nadie decide a tiempo, el trabajo se rechaza o se aprueba por sí solo, según diga el formulario.

Mientras no estás, otra persona puede responder por ti: consulta [Delegar tus aprobaciones](delegating.html). Cómo define un formulario lo demás está en [Puntos de aprobación](../../forms/approval.html#approvers-and-stages).

---

## Quién votó

Desde la 7.12.0 la página del trabajo lista los **Votos**: quién aprobó o rechazó, cuándo, en nombre de quién si era un delegado, y su comentario. Si hay etapas, muestra cada una y en qué punto está.

La salida del trabajo también lo dice, como `approved by maria, 1 of 2`, e `in Slack` para un voto dado allí. Telegram, y Slack cuando funciona mediante su app, editan su mensaje en cada voto; Teams y un webhook de Slack reciben un mensaje breve cuando se decide una etapa.

Los votos sobreviven al trabajo: se conservan cuando este se limpia. Un admin, o cualquiera que pueda ver el registro de auditoría, los lee todos en la API con `GET /api/v2/approval-votes`.
