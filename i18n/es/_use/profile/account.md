---
layout: default
title: Cuenta
parent: Tu perfil
nav_order: 1
translated_from: f70bede1728efd0d7cc26efcef2d4ff341ef5ca6
---

# Cuenta
{: .no_toc }

Con quién has iniciado sesión
{: .fs-6 .fw-300 }

---

La vista Cuenta muestra con qué usuario has iniciado sesión y qué determina tu acceso. Desde la 7.12.0 tiene tres pestañas, cada una una tabla de solo lectura como su lista en **Configuración > Acceso**, que solo te muestra a ti:

- **Usuario**: tu fila de la lista de usuarios, con tu nombre de usuario, su origen (cuenta local, LDAP, Microsoft Entra ID u OpenID Connect), correo y último inicio de sesión.
- **Grupos**: los grupos que vienen con tu inicio de sesión, como `local/admins` o `ldap/Domain Admins`.
- **Roles**: los [roles](../repositories/roles.html) que coinciden con esos grupos y tu usuario. Determinan qué formularios ves y qué opciones tienes.

Cada pestaña tiene su propia dirección (`/profile/account/groups`, `/profile/account/roles`) y su propia búsqueda, columnas y exportación, como cualquier lista. Antes de la 7.12.0 la vista era una tarjeta de filas.
