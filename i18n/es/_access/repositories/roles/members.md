---
layout: default
title: "Quién recibe un rol"
parent: "Roles"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Quién recibe un rol
{: .no_toc }

Nombrar usuarios y grupos, locales o externos, en un rol
{: .fs-6 .fw-300 }

---

Para admins: cómo encuentra un rol a sus miembros, por origen y nombre.

Un rol nombra a sus miembros por su origen y su nombre, y un usuario recibe cada rol que lo nombra a él o a uno de sus grupos.

| Prefijo | Nombra | Asignación |
|---|---|---|
| `local/` | Un usuario o grupo local | [Cuentas locales](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un usuario LDAP por su nombre de usuario, un grupo por su CN, ambos distinguiendo mayúsculas | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un usuario de Microsoft Entra ID por su UPN, un grupo por su object id (preferido) o su nombre visible | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un usuario OIDC por su `preferred_username`, un grupo tal como lo da el claim de grupos del proveedor | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, el prefijo de Entra ID de antes de la 7.3, sigue funcionando igual que `entraid/`, obsoleto y eliminado en la 8.0; la aplicación escribe `entraid/`. Un token bearer [JWT](../../authentication/jwt.html) se trata como un inicio de sesión OIDC. Cómo encuentra un inicio de sesión los grupos de un usuario se describe en [Del usuario a los roles](../../authentication/#from-user-to-roles), y las vistas [Cuenta](../../profile/account.html) y [Permisos](../../profile/permissions.html) del perfil muestran a cada usuario lo que ha recibido.
