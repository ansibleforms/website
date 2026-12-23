---
layout: default
title: "Cuenta y contraseña"
parent: "Tu perfil"
nav_order: 1
redirect_from:
  - /profile/password.html
translated_from: ab3c7e87b08637f36762e4741aa481ed45ae19be
---

# Cuenta y contraseña
{: .no_toc }

Con qué usuario has iniciado sesión, y cómo cambiar la contraseña de una cuenta local
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos los usuarios: las vistas **Cuenta** y **Contraseña** de tu [perfil](./).

---

## Cuenta

La vista Cuenta muestra con qué usuario has iniciado sesión y qué determina tu acceso. Desde la 7.12.0 tiene tres pestañas, cada una con una tabla como su lista en **Configuración > Acceso**, que solo te muestra a ti:

- **Usuario**: tu fila de la lista de usuarios, con tu nombre de usuario, su origen (una cuenta local, LDAP, Microsoft Entra ID u OpenID Connect), tu correo y tu último inicio de sesión. Un clic en ella abre tu propia página, donde cambias tu descripción y, si es una cuenta local, el correo al que AnsibleForms te envía los mensajes. El correo de una cuenta de LDAP, Entra ID u OpenID Connect viene de su directorio en cada inicio de sesión.
- **Grupos**: los grupos que vienen con tu inicio de sesión, como `local/admins` o `ldap/Domain Admins`.
- **Roles**: los [roles](../repositories/roles.html) que coinciden con esos grupos y tu usuario. Determinan qué formularios ves y qué opciones tienes.

Cada pestaña tiene su propia dirección (`/profile/account/groups`, `/profile/account/roles`) y su propia búsqueda, columnas y exportación, como cualquier lista. Antes de la 7.12.0 la vista era una tarjeta de filas.

---

## Contraseña

Introduce tu contraseña actual y la nueva dos veces, y haz clic en **Cambiar contraseña**. Esto termina todas tus sesiones, así que tienes que volver a iniciar sesión con la contraseña nueva.

Las cuentas LDAP, Entra ID y OpenID Connect cambian su contraseña en ese proveedor.
