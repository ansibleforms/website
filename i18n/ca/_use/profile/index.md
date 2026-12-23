---
layout: default
title: "El teu perfil"
nav_order: 7
has_children: true
has_toc: false
description: "El teu compte, preferències, notificacions, contrasenya, permisos, aprovacions i tokens d'API"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# El teu perfil
{: .no_toc }

El teu compte, les preferències, les notificacions, la contrasenya, els permisos, les aprovacions i els tokens d'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tots els usuaris: el teu propi compte, les preferències, les notificacions, la contrasenya, els permisos, les aprovacions i els tokens d'API.

Obre el teu perfil des de l'avatar de la part superior dreta: **Perfil**.

---

## Obrir una vista

El menú de l'esquerra mostra les vistes del perfil per ordre alfabètic. Cada vista té la seva pròpia adreça, de manera que hi pots enllaçar directament:

| Vista | Adreça |
|---|---|
| Compte | `/profile/account` |
| Tokens d'API | `/profile/token` |
| Aprovacions | `/profile/approvals` |
| Notificacions | `/profile/notifications` |
| Contrasenya | `/profile/password` |
| Permisos | `/profile/permissions` |
| Preferències | `/profile/preferences` |

`/profile` sol obre la primera vista del menú. Les vistes que els teus rols no permeten estan amagades; la seva adreça obre la primera vista. **Tokens d'API** només es mostra quan un dels teus rols té l'opció de rol `allowApiTokens`, i **Notificacions** només quan un té `showJobs`.

**Aprovacions** i **Notificacions** són noves a la 7.12.0. **Aprovacions** passa les teves aprovacions a algú altre mentre ets fora: vegeu [Delegar les teves aprovacions](approvals/delegating.html).

---

## En aquesta secció

Cada tema es descriu a la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Compte i contrasenya](account.html) | Amb quin usuari has iniciat la sessió, i com canviar la contrasenya d'un compte local |
| [Preferències](preferences.html) | Idioma, tema, dates i amplada del menú |
| [Notificacions](notifications.html) | Notificacions d'escriptori sobre les teves tasques, i quines tasques en generen una |
| [Permisos](permissions.html) | Què et permeten fer els teus rols |
| [Aprovacions](approvals.html) | Aprova tasques, i passa les teves aprovacions a algú altre mentre ets fora |
| [Token d'API](api-token.html) | Crear un token per a scripts i agents d'IA |
