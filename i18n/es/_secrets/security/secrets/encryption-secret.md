---
layout: default
title: "El secreto de cifrado"
parent: "Claves de cifrado"
nav_order: 1
translated_from: 98557f4c081f8acaa6321aed4fbfc051df9f45b6
---

# El secreto de cifrado
{: .no_toc }

Qué cifra, cómo crear uno bueno y qué servidores lo necesitan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) es la clave de todos los secretos guardados en la base de datos.

---

## Qué cifra

Cada secreto guardado se cifra con AES-256, con un valor inicial aleatorio propio, así que dos contraseñas iguales no se parecen en la base de datos:

| Secreto guardado | Dónde lo introduces |
|---|---|
| Contraseñas, tokens, claves de cliente y frases de contraseña de claves | [Credenciales](../../credentials.html) |
| Direcciones de webhooks de Slack y Teams | [Canales de notificación](../../notification-channels.html) |
| La clave de API del modelo, cuando se dio sin una credencial | El [asistente de chat](../../chat/) en la semilla de configuración o en un repositorio; la aplicación pide una credencial |
| Los facts y las variables de un playbook en pausa, hasta que termina su trabajo | En ningún sitio: los guardan los [puntos de control](../../jobs/pausing.html) |
| Los campos de contraseña de un trabajo lanzado, desde la 7.13.0 | El formulario |

Los campos de contraseña de los trabajos no se vuelven a cifrar cuando [cambia la clave](changing.html). El relanzamiento de un trabajo hecho con la clave antigua se rechaza entonces, salvo que [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) aún tenga esa clave: lanza el formulario de nuevo e introduce la contraseña.

Estos no dependen de él:

- **Las contraseñas de los usuarios locales** se guardan como un hash de un solo sentido, así que nadie puede volver a leerlas, con o sin la clave.
- **Las sesiones y los tokens de API** se firman con [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Los secretos de un [almacén de secretos](../../secret-stores/)** se quedan allí; solo el inicio de sesión del propio almacén está en la base de datos.

---

## Crear uno bueno

Esto crea 32 caracteres aleatorios, que es todo lo que cabe en la clave:

```bash
openssl rand -base64 24
```

| Regla | Por qué |
|---|---|
| 32 caracteres | Solo cuentan los 32 primeros. Una clave más corta se completa con un texto que es público en el código fuente, así que es más débil de lo que parece |
| Letras sin acentos, dígitos y signos | Con una letra acentuada en ella, no se puede cifrar nada |
| Distinta de `ACCESS_TOKEN_SECRET` | Si se filtra una, no revela la otra |

---

## Definirla

Defínelo en el entorno del servidor, antes de guardar la primera credencial:

| Dónde se ejecuta el servidor | Dónde definirlo |
|---|---|
| Kubernetes | Los valores del chart, un `Secret` generado o uno propio: consulta [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker y Podman | El archivo de entorno de la aplicación: consulta [Docker](../../installation/docker.html) |
| Instalación nativa | `app.env`: consulta [Nativa](../../installation/native.html) |

Las páginas de configuración se niegan a editarlo, y la API nunca lo devuelve.

---

## Qué servidores lo necesitan

Todos los servidores que leen la base de datos necesitan el mismo valor:

| Servidor | Lo necesita |
|---|---|
| Cada nodo del controlador y el worker | Sí, el mismo en todos: consulta [Escalado](../../production/scaling.html) |
| Un runner en un modo de socket, `outbound` o `inbound` | No |
| Un [runner de Node](../../rte/run.html) en el obsoleto modo base de datos que se registra a sí mismo | Sí, consulta [Modos](../../rte/modes.html) |

No lo des a nada más: con la clave y una copia de la base de datos, cualquiera puede leer todos los secretos guardados.
