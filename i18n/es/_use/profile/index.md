---
layout: default
title: "Tu perfil"
nav_order: 7
has_children: true
has_toc: false
description: "Tu cuenta, preferencias, notificaciones, contraseña, permisos, aprobaciones y tokens de API"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# Tu perfil
{: .no_toc }

Tu cuenta, preferencias, notificaciones, contraseña, permisos, aprobaciones y tokens de API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los usuarios: tu propia cuenta, preferencias, notificaciones, contraseña, permisos, aprobaciones y tokens de API.

Abre tu perfil desde el avatar de la parte superior derecha: **Perfil**.

---

## Abrir una vista

El menú de la izquierda lista las vistas del perfil en orden alfabético. Cada vista tiene su propia dirección, así que puedes enlazarla directamente:

| Vista | Dirección |
|---|---|
| Cuenta | `/profile/account` |
| Tokens de API | `/profile/token` |
| Aprobaciones | `/profile/approvals` |
| Notificaciones | `/profile/notifications` |
| Contraseña | `/profile/password` |
| Permisos | `/profile/permissions` |
| Preferencias | `/profile/preferences` |

`/profile` a secas abre la primera vista del menú. Las vistas que tus roles no permiten están ocultas; su dirección abre la primera vista en su lugar. **Tokens de API** solo se muestra cuando uno de tus roles tiene la opción de rol `allowApiTokens`, y **Notificaciones** solo cuando uno tiene `showJobs`.

**Aprobaciones** y **Notificaciones** son nuevas en la 7.12.0. **Aprobaciones** delega tus aprobaciones en otra persona mientras no estás: consulta [Delegar tus aprobaciones](approvals/delegating.html).

---

## En esta sección

Cada tema se describe en su propia página:

| Página | Qué cubre |
|---|---|
| [Cuenta y contraseña](account.html) | Con qué usuario has iniciado sesión, y cómo cambiar la contraseña de una cuenta local |
| [Preferencias](preferences.html) | Idioma, tema, fechas y ancho del menú |
| [Notificaciones](notifications.html) | Notificaciones de escritorio sobre tus trabajos, y qué trabajos generan una |
| [Permisos](permissions.html) | Qué te permiten hacer tus roles |
| [Aprobaciones](approvals.html) | Aprobar trabajos, y delegar tus aprobaciones mientras no estás |
| [Token de API](api-token.html) | Crear un token para scripts y agentes de IA |
