---
layout: default
title: "Terminarlos antes"
parent: "Sesiones y tokens"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Terminarlos antes
{: .no_toc }

Cerrar la sesión de un usuario, revocar un token o terminar todas las sesiones a la vez
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: un token termina normalmente cuando caduca. Estos eventos lo terminan al instante, en todos los nodos de la aplicación.

---

## Qué los termina antes

Cada evento termina un inicio de sesión, un token de API o todo lo que tiene el usuario:

| Evento | Qué termina |
|-------|-----------|
| **Cerrar sesión** | Solo ese inicio de sesión: su token de acceso y su token de refresco. Los demás navegadores y tokens de API del usuario siguen |
| Un cambio de contraseña, por el usuario o por un admin | Todas las sesiones y todos los tokens de API del usuario, en todos los dispositivos |
| El interruptor **Permitir inicio de sesión** de un usuario desactivado, o un usuario local eliminado | Todas las sesiones y todos los tokens de API del usuario |
| **Cerrar sesiones** en la página de un [usuario externo](../users-and-groups/external.html) (LDAP o SSO) | Todas las sesiones y todos los tokens de API del usuario; puede volver a iniciar sesión salvo que esté bloqueado |
| **Revocar** en un token de API | Solo ese token de API |

Un token de un proveedor de [Autenticación JWT](../authentication/jwt.html) no es de AnsibleForms: ni **Cerrar sesiones** ni una revocación lo terminan. Desactivar **Permitir inicio de sesión** del usuario hace que se rechace en 30 segundos como mucho; si no, dura hasta la caducidad que le puso el proveedor.

---

## Cuál usar

Elige el más pequeño que resuelva el caso:

| Situación | Qué hacer |
|---|---|
| Un usuario dejó un navegador abierto en algún sitio | Un usuario LDAP o SSO: **Cerrar sesiones**. Un usuario local: pon una contraseña nueva, en su página |
| Un usuario deja la empresa | Desactiva **Permitir inicio de sesión**: consulta [Bloquear un inicio de sesión](../users-and-groups/blocking-a-sign-in.html) |
| Se ha filtrado un token de API | Usa **Revocar** en la pestaña **Tokens de API** del usuario, y crea uno nuevo |
| No sabes qué se ha filtrado | [Termina todas las sesiones a la vez](#ending-every-session-at-once) |

Solo un admin puede hacer esto con una cuenta que nombra el rol admin: consulta [Cuentas que conceden admin](../users-and-groups/admin-accounts.html).

---

## Desde un script

Un script termina su propio token de API cerrando la sesión con él, por ejemplo al final de un pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

El script de un admin lista y revoca los tokens de un usuario, o termina sus sesiones, con estas llamadas:

| Llamada | Qué hace |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Lista los tokens de API de un usuario local, cada uno con su `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Revoca uno de ellos |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | La misma lista para un usuario externo, con `ldap`, `azuread` u `oidc` como origen |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Revoca uno de ellos |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Termina todas las sesiones y todos los tokens de API de un usuario externo |

---

## Terminar todas las sesiones a la vez

Cambiar [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) termina todas las sesiones y todos los tokens de API de la instancia en el siguiente arranque. Todos vuelven a iniciar sesión, y cada script necesita un token de API nuevo. Consulta [La clave de firma](signing-key.html).
