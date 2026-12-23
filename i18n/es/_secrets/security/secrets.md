---
layout: default
title: "Claves de cifrado"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Claves de cifrado
{: .no_toc }

Los dos secretos maestros, qué protegen y cómo cambiarlos
{: .fs-6 .fw-300 }

---

Para administradores: las claves que necesita el propio AnsibleForms. Los secretos con los que inicia sesión en otros sistemas son [credenciales](../credentials.html), y cómo les llega un secreto está en [Secretos desde el entorno](../secrets-from-the-environment.html).

---

## Los dos secretos maestros

Dos secretos protegen todo lo demás, y cada uno tiene su propia función:

| Secreto | Qué protege | Si no está definido | Si cambia |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Las contraseñas y los tokens guardados en la base de datos | Se usa una clave predeterminada, que es pública en el código fuente | Los secretos guardados se [vuelven a cifrar](secrets/changing.html), si das también la clave antigua |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Las sesiones y los tokens de API | Se crea una clave aleatoria en cada arranque, así que cada reinicio cierra la sesión de todos | Terminan todas las sesiones y todos los tokens de API |

Define ambos antes de que la instancia contenga datos reales:

1. Crea dos valores aleatorios distintos, uno para cada uno.
2. Ponlos en el entorno del servidor, nunca en un archivo del que hagas commit.
3. Guarda una copia de ambos en tu gestor de secretos: AnsibleForms nunca los muestra, y no los incluye en sus copias de seguridad.

Mientras falte uno, cada arranque registra un aviso `[SECURITY]`, y la comprobación **Secretos** de [Monitorización](../production/monitoring.html) está en ámbar.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [El secreto de cifrado](secrets/encryption-secret.html) | Qué cifra, cómo crear uno bueno y qué servidores lo necesitan |
| [Cambiarlo](secrets/changing.html) | Definirlo por primera vez, o sustituirlo, sin perder ningún secreto guardado |
| [Copias de seguridad y una clave perdida](secrets/backups-and-loss.html) | Restaurar en otro host, o empezar de nuevo sin la clave antigua |
| [Resolución de problemas](secrets/troubleshooting.html) | Los mensajes al arrancar, y qué hacer |
| [La clave de firma](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, en la sección Sesiones y tokens |
