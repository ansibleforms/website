---
layout: default
title: Tu perfil
nav_order: 4
description: Tu cuenta, preferencias, contraseña, permisos, aprobaciones y tokens de API
has_children: true
has_toc: false
permalink: /profile/
translated_from: 39a0cb71e45ba689dc18f3b0baac828be95222cb
---

# Tu perfil
{: .no_toc }

Tu cuenta, preferencias, contraseña, permisos, aprobaciones y tokens de API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los usuarios: tu propia cuenta, preferencias, contraseña, permisos, aprobaciones y tokens de API.

Abre tu perfil desde el avatar de la parte superior derecha: **Perfil**.

---

## Abrir una vista

El menú de la izquierda lista las vistas del perfil en orden alfabético. Cada vista tiene su propia dirección, así que puedes enlazarla directamente:

| Vista | Dirección |
|---|---|
| Cuenta | `/profile/account` |
| Tokens de API | `/profile/token` |
| Aprobaciones | `/profile/approvals` |
| Contraseña | `/profile/password` |
| Permisos | `/profile/permissions` |
| Preferencias | `/profile/preferences` |

`/profile` a secas abre la primera vista del menú. Las vistas que tus roles no permiten están ocultas; su dirección abre la primera vista en su lugar. **Tokens de API** solo se muestra cuando uno de tus roles tiene la opción de rol `allowApiTokens`.

Desde la 7.12.0 **Aprobaciones** cede tus aprobaciones a otro usuario mientras no estás: ver [Aprobaciones](approvals.html).

---

## En esta sección

Cada tema se describe en su propia página:

| Página | Qué cubre |
|---|---|
| [Cuenta](account.html) | Con quién has iniciado sesión |
| [Preferencias](preferences.html) | Idioma, tema, fechas, ancho del menú y notificaciones de escritorio |
| [Contraseña](password.html) | Cambiar la contraseña de una cuenta local |
| [Permisos](permissions.html) | Qué te permiten hacer tus roles |
| [Tokens de API](api-token.html) | Crear un token para scripts y agentes de IA |
