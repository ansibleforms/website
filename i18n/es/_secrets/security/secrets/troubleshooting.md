---
layout: default
title: "Resolución de problemas"
parent: "Claves de cifrado"
nav_order: 4
translated_from: 0884dd258a26616ebd85c82aa661328a3f40d89b
---

# Resolución de problemas
{: .no_toc }

Los mensajes al arrancar, y qué hacer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los mensajes sobre la clave están en el registro del servidor, en el del worker cuando `AF_ROLE` divide el servidor. La mayoría empieza por `[SECURITY]`.

---

## Los mensajes

Cada uno dice si se ha cambiado algo:

| Mensaje | Qué hacer |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Solo un aviso. [Define una clave](encryption-secret.html#setting-it): los secretos guardados se vuelven a cifrar con ella |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | El servidor no arranca, y no se ha cambiado nada. Define `ENCRYPTION_SECRET_PREVIOUS` con la clave antigua, o vuelve a poner la clave antigua |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | El resto del mensaje dice por qué. Los secretos siguen con la clave antigua |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nada: ha funcionado |

---

## No se ha cambiado la clave, pero el servidor se niega a arrancar

El valor que llega al servidor no es entonces el que crees:

| Qué comprobar | Por qué |
|---|---|
| Comillas alrededor del valor | `docker run --env-file` las hace parte de la clave |
| Un `$` en el valor | Docker Compose lo sustituye: pon el valor entre comillas simples |
| Un salto de línea al final | Un `Secret` creado con `echo` contiene uno: usa `printf '%s'` |
| Otro archivo u otro `Secret` | El contenedor nuevo lee uno distinto que antes |

Hay más sobre esto en [Secretos desde el entorno](../../secrets-from-the-environment/troubleshooting.html).

---

## Fallan todos los inicios de sesión en otros sistemas

LDAP, los runners y los repositorios rechazan todos a la vez su contraseña cuando un nodo lee los secretos con otra clave:

- **Solo en un nodo**: no tiene el mismo `ENCRYPTION_SECRET` que los demás.
- **Tras una restauración**: la copia de seguridad se hizo con otra clave, consulta [Restaurarla](backups-and-loss.html#restoring-it).
- **`Invalid key length` en el registro**: la clave contiene una letra acentuada, consulta [Crear uno bueno](encryption-secret.html#making-a-good-one).
