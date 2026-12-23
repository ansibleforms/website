---
layout: default
title: "Aprobaciones"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Aprobaciones
{: .no_toc }

Aprueba o rechaza los trabajos que esperan tu respuesta, y delega tus aprobaciones mientras no estás
{: .fs-6 .fw-300 }

---

Para todos los que aprueban trabajos: qué espera tu respuesta, y quién responde mientras no estás.

---

## Cómo funcionan las aprobaciones

Un formulario puede pedir una aprobación antes de ejecutarse, o entre dos de sus pasos. Su trabajo espera entonces hasta que las personas que nombra el formulario hayan respondido, y sigue o termina según su respuesta.

Puedes responder en la aplicación, o empezar desde un mensaje: desde la 7.12.0, una solicitud en Slack, Microsoft Teams, Telegram o tu correo lleva **Aprobar** y **Rechazar**. Con una [app de Slack](../notification-channels/slack.html#voting-from-slack) votas en el propio Slack; los demás abren el trabajo en AnsibleForms, donde confirmas (consulta [Dónde puedes responder](approvals/answering.html#where-you-can-answer)).

Mientras no estás, una delegación permite que otra persona responda por ti. Cómo pide un formulario una aprobación está en [Puntos de aprobación](../forms/approval.html), para quien crea los formularios.

---

## Qué puede hacer una aprobación

Todo esto llegó con la versión 7.12.0. El formulario define los aprobadores, las etapas y el límite de tiempo; lo demás está disponible en todas las aprobaciones:

| Qué | Qué significa para ti | Más información |
|---|---|---|
| **Varios aprobadores (quórum)** | El trabajo espera hasta que hayan aprobado suficientes personas distintas, por ejemplo 2 de 3 | [Varios aprobadores](../forms/approval.html#several-approvers) |
| **Etapas** | Un grupo aprueba después de otro, cada etapa con sus propios aprobadores y su propio quórum | [Aprobadores y etapas](../forms/approval.html#approvers-and-stages) |
| **Grupos y usuarios** | Los aprobadores se nombran por grupo o por usuario, además de por rol | [Aprobadores y etapas](../forms/approval.html#approvers-and-stages) |
| **Límite de tiempo** | Cuando nadie decide a tiempo, el trabajo se rechaza, o se aprueba, por sí solo | [Un límite de tiempo](../forms/approval.html#a-time-limit) |
| **Delegación** | Un usuario, un grupo o un rol responde por ti mientras no estás | [Delegar tus aprobaciones](approvals/delegating.html) |
| **Responder desde un mensaje** | Slack, Teams, Telegram y el correo llevan **Aprobar** y **Rechazar** | [Dónde puedes responder](approvals/answering.html#where-you-can-answer) |
| **Comentarios y votos** | Dices por qué, y el trabajo muestra quién votó, cuándo y en nombre de quién | [Quién votó](approvals/answering.html#who-voted) |

Dos reglas garantizan que lo mire una segunda persona: desde la 7.3.0 no apruebas un trabajo que lanzaste tú, y desde la 7.12.0 no apruebas dos etapas del mismo trabajo. Un formulario puede levantar cualquiera de las dos.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Responder a una aprobación](approvals/answering.html) | Aprobar o rechazar un trabajo en la aplicación, en Slack, o desde un mensaje en Teams, Telegram o tu correo |
| [Delegar tus aprobaciones](approvals/delegating.html) | Dejar que otra persona apruebe por ti mientras no estás |
| [Gestionar delegaciones](approvals/managing.html) | Quién puede delegar, y las delegaciones de todos los usuarios |
