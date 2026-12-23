---
layout: default
title: "Resolución de problemas"
parent: "Secretos desde el entorno"
nav_order: 6
translated_from: 8020a36256fc9828ddf526c5c29a19e751d6b625
---

# Resolución de problemas
{: .no_toc }

Una variable que falta, que se rechaza o que no es lo que esperas
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: los mensajes de la semilla están en el registro del servidor, los de un repositorio en la salida de su pull.

---

## Los mensajes

El mensaje nombra la variable o el campo:

| Mensaje | Qué hacer |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | En la semilla: define la variable donde se ejecuta la aplicación, y vuelve a arrancarla. Un valor vacío cuenta como definido |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | Lo mismo, para una entrada de un repositorio: defínela, reinicia y vuelve a hacer pull |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Sustituye el secreto en claro por una variable, y cambia ese secreto, ya que git conserva su historial |
| `it references DB_PASSWORD, the server's own` | Usa una variable con otro nombre: un repositorio nunca lee las del propio servidor |

---

## ¿Está la variable?

Estos comandos dicen si una variable ha llegado al servidor, sin mostrar su valor:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## El valor está definido, pero el inicio de sesión falla

El valor que ha llegado probablemente no es el que escribiste:

| Dónde se define | Qué comprobar |
|---|---|
| Un `env_file` de Compose | Un `$` en el valor se sustituye: pon el valor entre comillas simples |
| Un archivo para `docker run --env-file` | Las comillas pasan a formar parte del valor: no las pongas |
| Un `Secret` de Kubernetes creado a partir de un archivo o con `base64` | Un salto de línea al final forma parte del valor: usa `--from-literal`, o `printf '%s'` en lugar de `echo` |
| En cualquier sitio, tras un cambio | El servidor aún tiene el valor antiguo: [reinícialo](changing-a-secret.html#restarting-the-server) |
