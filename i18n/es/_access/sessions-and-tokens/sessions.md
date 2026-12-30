---
layout: default
title: "Sesiones del navegador"
parent: "Sesiones y tokens"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sesiones del navegador
{: .no_toc }

Cómo se mantiene viva una sesión, cuánto dura y cuándo le llega un rol nuevo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué pasa entre un inicio de sesión y su cierre.

---

## Cómo funciona una sesión

Un inicio de sesión, con contraseña o mediante inicio de sesión único, da al navegador dos tokens:

| Token | Para qué sirve | Dura |
|---|---|---|
| Token de acceso | Se envía con cada petición | `30m` por defecto |
| Token de refresco | Obtiene un nuevo par de tokens cuando el token de acceso ha caducado | `24h` por defecto, y sirve una sola vez |

1. El navegador envía su token de acceso con cada petición.
2. Cuando ese token ha caducado, el navegador pide un nuevo par con su token de refresco y vuelve a enviar la petición. El usuario no nota nada.
3. El nuevo token de refresco vuelve a durar todo su tiempo, así que una sesión en uso no termina.
4. Un navegador que está ausente más tiempo del que dura el token de refresco vuelve a la página de inicio de sesión.

Los tokens se guardan en el almacenamiento local del navegador: todas las pestañas comparten la sesión, y cerrar el navegador no la termina. **Cerrar sesión** sí.

---

## Cuánto dura

Lo deciden dos ajustes. Un cambio guardado en **Configuración > Sistema > Seguridad**, en la pestaña **Tokens** (**General**, en la pestaña **Autenticación**, hasta la 7.13), se aplica sin reiniciar, a los tokens que se den a partir de entonces:

| Ajuste | Predeterminado | Qué decide |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Cuánto tiempo se podría usar un token de acceso interceptado, y lo pronto que un rol nuevo llega al usuario |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Cuánto tiempo conserva la sesión un navegador inactivo |

Escribe la unidad con el número: `15m`, `8h` o `7d`. Un número solo se lee como milisegundos.

Por ejemplo, esto cierra la sesión de un navegador tras ocho horas sin uso, así que los usuarios inician sesión una vez por día laborable:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

En cualquier caso, un token de refresco se olvida a los 30 días, por la [tarea del sistema](../jobs/system-tasks.html) **Eliminar tokens caducados**. Por eso un `ACCESS_TOKEN_REFRESH_EXPIRATION` más largo mantiene la sesión de un navegador inactivo 30 días como mucho.

---

## Cuándo le llega un cambio de roles

Los roles y las opciones de rol de una sesión se vuelven a calcular cada vez que el navegador obtiene un nuevo par de tokens:

| Qué ha cambiado | Cuándo lo recibe un usuario con la sesión iniciada |
|---|---|
| Un rol, en la aplicación o en git | Con el siguiente par nuevo, es decir, dentro de `ACCESS_TOKEN_EXPIRATION` |
| Los grupos de un usuario local | Lo mismo |
| Los grupos de un usuario LDAP o SSO, en su directorio o proveedor | En su siguiente inicio de sesión, ya que los grupos se leen entonces |

Un usuario que no pueda esperar cierra la sesión y vuelve a iniciarla. Para quitar el acceso al instante, [termina sus sesiones](ending.html).
