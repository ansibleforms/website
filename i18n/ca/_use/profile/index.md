---
layout: default
title: El teu perfil
nav_order: 4
description: El teu compte, preferències, contrasenya, permisos, aprovacions i tokens d'API
has_children: true
has_toc: false
permalink: /profile/
translated_from: 39a0cb71e45ba689dc18f3b0baac828be95222cb
---

# El teu perfil
{: .no_toc }

El teu compte, les preferències, la contrasenya, els permisos, les aprovacions i els tokens d'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tots els usuaris: el teu propi compte, les preferències, la contrasenya, els permisos, les aprovacions i els tokens d'API.

Obre el teu perfil des de l'avatar de la part superior dreta: **Perfil**.

---

## Obrir una vista

El menú de l'esquerra mostra les vistes del perfil per ordre alfabètic. Cada vista té la seva pròpia adreça, de manera que hi pots enllaçar directament:

| Vista | Adreça |
|---|---|
| Compte | `/profile/account` |
| Tokens d'API | `/profile/token` |
| Aprovacions | `/profile/approvals` |
| Contrasenya | `/profile/password` |
| Permisos | `/profile/permissions` |
| Preferències | `/profile/preferences` |

`/profile` sol obre la primera vista del menú. Les vistes que els teus rols no permeten estan amagades; la seva adreça obre la primera vista. **Tokens d'API** només es mostra quan un dels teus rols té l'opció de rol `allowApiTokens`.

Des de la 7.12.0 **Aprovacions** cedeix les teves aprovacions a un altre usuari mentre no hi ets: vegeu [Aprovacions](approvals.html).

---

## En aquesta secció

Cada tema es descriu a la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Compte](account.html) | Amb quin usuari has iniciat la sessió |
| [Preferències](preferences.html) | Idioma, tema, dates, amplada del menú i notificacions d'escriptori |
| [Contrasenya](password.html) | Canviar la contrasenya d'un compte local |
| [Permisos](permissions.html) | Què et permeten fer els teus rols |
| [Tokens d'API](api-token.html) | Crear un token per a scripts i agents d'IA |
