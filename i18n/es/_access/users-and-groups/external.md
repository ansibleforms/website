---
layout: default
title: "Usuarios y grupos externos"
parent: "Usuarios y grupos"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Usuarios y grupos externos
{: .no_toc }

Los usuarios y grupos de LDAP, Entra ID y OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los usuarios y grupos externos vienen de LDAP, Entra ID u OIDC. Esta página dice qué guarda de ellos la aplicación.

---

## La página de un usuario externo

Un usuario de LDAP, Entra ID u OIDC tiene su página en `/settings/users/<source>/<name>`, con `ldap`, `azuread` u `oidc` como origen, por ejemplo `/settings/users/ldap/jdoe`. Muestra lo que se registró en el último inicio de sesión del usuario, en solo lectura, ya que el directorio o el proveedor de identidad es quien decide quién es el usuario y cuáles son sus grupos. Aquí solo se pueden cambiar el interruptor **Permitir inicio de sesión** y los roles.

Sus pestañas son las de un usuario local. **Detalles** tiene el interruptor **Permitir inicio de sesión**, el nombre de usuario, el origen, el nombre, el correo, cuándo se vio al usuario por primera vez y su último inicio de sesión. El interruptor se escribe con **Guardar**. **Grupos** lista los grupos del último inicio de sesión. **Roles** lista los roles del usuario, con **Agregar rol** y **Quitar del rol** para los que nombran al propio usuario. **Tokens de API** lista los tokens de API del usuario, y **Revocar** termina uno al instante.

---

## Cerrar las sesiones y olvidar a un usuario

Arriba a la derecha, **Cerrar sesiones** cierra la sesión del usuario en todas partes ahora mismo. **Olvidar** elimina el registro, que vuelve en su siguiente inicio de sesión; sus trabajos, trabajos almacenados y programaciones se conservan. Un usuario bloqueado no se puede olvidar, porque eso le dejaría entrar de nuevo: el servidor responde `409`, así que permite antes su inicio de sesión. Un usuario que aparece en la lista solo porque un rol lo nombra aún no tiene registro, así que no hay nada que olvidar.

Los grupos de este registro son también los grupos con los que trabaja la sesión del usuario, leídos en directo. Olvidar a un usuario que tiene la sesión iniciada lo deja sin grupos, y sin los roles que dan esos grupos, hasta que vuelva a iniciar sesión.

---

## La página de un grupo externo

Un grupo externo tiene su página en `/settings/groups/<source>/<name>`, con las pestañas **Detalles**, **Usuarios** (los usuarios vistos en él en su último inicio de sesión), **Roles** y **Formularios**. Es de solo lectura salvo por sus roles: **Agregar rol** y **Quitar del rol** en la pestaña **Roles** cambian qué roles nombran al grupo.
