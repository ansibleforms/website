---
layout: default
title: "Resolución de problemas"
parent: "Sesiones y tokens"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Resolución de problemas
{: .no_toc }

Usuarios cuya sesión se cierra demasiado pronto, y scripts que reciben un 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: empieza por lo que ve el usuario o el script.

---

## La sesión de los usuarios se cierra demasiado pronto

| Cuándo ocurre | Por qué | Qué hacer |
|---|---|---|
| Tras cada reinicio | `ACCESS_TOKEN_SECRET` no está definido, así que cada arranque crea una clave nueva | [Defínela](signing-key.html#setting-it) |
| Tras una noche o un fin de semana | El navegador estuvo inactivo más tiempo del que dura el token de refresco | Sube [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| De vez en cuando, con varios nodos del controlador | Los nodos no tienen el mismo `ACCESS_TOKEN_SECRET` | Dales a todos el mismo |
| Justo después de cambiar la contraseña | Una contraseña nueva termina todas las sesiones, incluida esta | Nada: inicia sesión con la nueva |
| A los pocos segundos o minutos de cada inicio de sesión | Una caducidad sin unidad, leída como milisegundos | Escribe `30m` o `24h`, no un número solo |

---

## Un script recibe un 401

El token no se acepta. Comprueba esto por orden:

1. **Ha caducado, o se ha terminado.** Entonces ya no está en la pestaña **Tokens de API** del usuario: crea uno nuevo.
2. **El usuario cambió su contraseña, o fue bloqueado.** Cualquiera de las dos cosas termina todos sus tokens de API.
3. **`ACCESS_TOKEN_SECRET` ha cambiado**, o no está definido y la aplicación se reinició. Puede que la pestaña siga listando el token.
4. **La cabecera es incorrecta.** Es `Authorization: Bearer <token>`, en una sola línea.

---

## Se rechaza crear un token

| Mensaje | Por qué |
|---|---|
| `Your role does not allow API tokens` | Ninguno de los roles del usuario da `allowApiTokens`, o uno de ellos la pone a `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Un usuario SSO no ha confirmado en el proveedor en los últimos 10 minutos. Cerrar sesión y volver a iniciarla no basta: usa **Nuevo token** en el perfil, que vuelve a pedir el inicio de sesión al proveedor |
| `An API token cannot make another API token` | La petición se envió con un token de API, o con el token de un [proveedor JWT](../authentication/jwt.html), en lugar de con una sesión |

---

## La respuesta es 429

Han fallado demasiados inicios de sesión, o han llegado demasiadas peticiones de inicio de sesión desde una dirección: la cuenta o la dirección se retiene un rato. Los límites se describen en [Bastionado](../security/hardening.html).
