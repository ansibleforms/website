---
layout: default
title: "Usuarios y grupos"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: d1f1559f8c0326e162e5cef1a611e26fff2ed5ba
---

# Usuarios y grupos
{: .no_toc }

Los usuarios y grupos locales, junto a los de LDAP y de inicio de sesión único, y cómo bloquear un inicio de sesión
{: .fs-6 .fw-300 }

---

Para administradores: gestiona quién puede iniciar sesión en **Configuración > Acceso > Usuarios** y **Grupos**, con la opción de rol `showSettings`. Desde la 7.13.0 basta con la [opción](repositories/role-options.html) `showAccessSettings`, para las cuentas y los grupos sin más permisos que los tuyos.

El admin integrado, el orden de inicio de sesión y la asignación de roles de las cuentas locales están en [Cuentas locales](authentication/local.html).

---

## Las listas

Las listas **Usuarios** y **Grupos** muestran los usuarios y grupos locales y, junto a ellos, los de LDAP y de inicio de sesión único. Un usuario o grupo de LDAP, Entra ID u OIDC aparece en la lista en cuanto ha iniciado sesión (o se ha visto en un inicio de sesión), o en cuanto un rol lo nombra. La columna **Origen** dice de dónde viene cada uno: Local, LDAP, Microsoft Entra ID u OIDC. Desde la 7.3.0 la lista **Usuarios** tiene además una columna **Último inicio de sesión**, que dice cuándo inició sesión cada usuario por última vez.

Una fila abre la página de su usuario o grupo. **Agregar usuario** y **Agregar grupo** crean uno local. Desde la 7.8.0 los usuarios y grupos locales también se pueden guardar en un repositorio git, consulta [Configuración como código](repositories/config-types.html#users-and-groups).

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Usuarios locales](users-and-groups/local-user.html) | Añadir un usuario, su página y sus grupos |
| [Grupos locales](users-and-groups/local-group.html) | Añadir un grupo, sus usuarios y sus roles |
| [Usuarios y grupos externos](users-and-groups/external.html) | Los usuarios y grupos de LDAP, Entra ID y OIDC |
| [Bloquear un inicio de sesión](users-and-groups/blocking-a-sign-in.html) | Dejar fuera a un usuario sin eliminar nada |
| [Cuentas que conceden admin](users-and-groups/admin-accounts.html) | Los usuarios y grupos que solo un admin puede cambiar |
