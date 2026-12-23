---
layout: default
title: "Sesiones y tokens"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sesiones y tokens
{: .no_toc }

Cuánto duran un inicio de sesión y un token de API, y qué los termina antes
{: .fs-6 .fw-300 }

---

Para administradores: decide cuánto tiempo siguen conectados los usuarios, y aprende a terminar una sesión o un token al instante.

---

## Qué da acceso

Todo lo que llama a AnsibleForms presenta un token, y los hay de tres tipos:

| Token | Quién lo usa | Cuánto dura |
|---|---|---|
| Una **sesión** | Un navegador, tras un inicio de sesión | Mientras se use; `24h` sin uso por defecto, consulta [Sesiones del navegador](sessions-and-tokens/sessions.html) |
| Un **token de API** | Un script, un pipeline o un agente de IA, como el usuario que lo creó | Los días elegidos al crearlo, `90` como mucho por defecto, o para siempre, consulta [Tokens de API](sessions-and-tokens/api-tokens.html) |
| Un **token de tu proveedor de identidad** | Una integración que ya tiene el token de su usuario, desde la 7.10.0 | Lo que le dé el proveedor, consulta [Autenticación JWT](authentication/jwt.html) |

AnsibleForms firma los dos primeros con una misma clave, y guarda una lista de los que ha terminado, compartida por todos los nodos de la aplicación. Así, una sesión o un token de API siempre se puede terminar antes de que caduque.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Sesiones del navegador](sessions-and-tokens/sessions.html) | Cómo se mantiene viva una sesión, cuánto dura y cuándo le llega un rol nuevo |
| [Tokens de API](sessions-and-tokens/api-tokens.html) | Quién puede crear uno, cuánto vive y de quién son sus roles |
| [Terminarlos antes](sessions-and-tokens/ending.html) | Cerrar la sesión de un usuario, revocar un token o terminar todas las sesiones a la vez |
| [La clave de firma](sessions-and-tokens/signing-key.html) | La clave que hay detrás de cada token, en un nodo o en varios |
| [Resolución de problemas](sessions-and-tokens/troubleshooting.html) | Usuarios cuya sesión se cierra demasiado pronto, y scripts que reciben un 401 |
