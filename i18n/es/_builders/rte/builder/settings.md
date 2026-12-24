---
layout: default
title: "Ajustes"
parent: "Builder de AnsibleForms"
nav_order: 5
translated_from: 892ba19db2e160deaaf7f0c6f017df9a380b299a
---

# Ajustes
{: .no_toc }

Las variables de entorno del builder, y las compilaciones en paralelo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: qué lee un builder al arrancar, y cuántas compilaciones ejecuta a la vez.

---

## Configuración

Cada ajuste es una variable de entorno del contenedor del builder; solo `CONTROLLER_URL` y `RTE_TOKEN` son obligatorias.

| Variable | Qué ajusta |
|---|---|
| `CONTROLLER_URL` | La dirección del controlador, tal como la abren los usuarios |
| `RTE_NAME` | Su nombre en **Builders** (por defecto `builder-<hostname>-<port>`) |
| `RTE_TOKEN` | El token de su credencial, de al menos 16 caracteres |
| `RTE_JOIN_TOKEN` | Solo para un builder no añadido antes en **Builders**: un token de unión que lo aprueba la primera vez |
| `CONTROLLER_TLS_VERIFY` | `0` acepta el certificado autofirmado del controlador, solo en una red de confianza |
| `NODE_EXTRA_CA_CERTS` | Un archivo PEM con la CA que firmó el certificado del controlador, para una privada |
| `BUILDKIT_HOST` | Otro BuildKit con el que construir; vacío, su propio BuildKit rootless |
| `BUILDKIT_SNAPSHOTTER` | Solo con Podman rootless: el snapshotter de su buildkitd (`overlayfs`), `native` o `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | Su spool, los archivos de sus compilaciones y la caché de BuildKit (`/home/node/work`) |
| `BUILDER_MAX_JOBS` | Cuántas compilaciones ejecuta a la vez (1), mientras **Máximo de compilaciones simultáneas** de su página no se cambie |
| `HTTPS_PROXY`, `NO_PROXY` | El proxy a través del cual llama al controlador. Los pasos de una compilación (`apt-get`, `pip`, `ansible-galaxy`) no lo reciben: necesitan una salida propia |
| `PORT` | Su `/live` y su `/ready` (8000) |
| `LISTEN_HOST` | La dirección en la que escuchan `/live` y `/ready` (todas, `0.0.0.0`) |
| `LOG_LEVEL` | `debug`, `info`, `notice` (por defecto), `warning` o `error` |

---

## Compilaciones en paralelo

Por defecto un builder ejecuta una compilación a la vez; las demás esperan como trabajos en curso a que se libere un hueco, y fallan tras `RTE_QUEUE_MINUTES` (60 por defecto). Para compilar en paralelo, añade builders, o sube **Máximo de compilaciones simultáneas** en la pestaña **Configuración** del builder (Conexiones > Builders > el builder), en un host con la CPU, la memoria y el disco necesarios: cada compilación descarga sus imágenes base e instala sus colecciones y paquetes, y la otra arquitectura se ejecuta bajo QEMU, mucho más lenta. El campo muestra 1, o el `BUILDER_MAX_JOBS` propio del builder cuando define uno; un número guardado ahí prevalece sobre `BUILDER_MAX_JOBS` y llega al builder al instante, sin reiniciarlo.

---

## La página del builder

Un builder de **Configuración > Conexiones > Builders** se abre en una página propia, con **Probar conexión**, **Eliminar** y **Guardar** arriba:

| Pestaña | Qué contiene |
|---|---|
| Detalles | Su nombre, su descripción, su conexión y su versión, y luego **Activado**: desactivado, no recibe ninguna compilación, y sigue conectado |
| Ajustes | **Máximo de compilaciones simultáneas** |
| Credenciales | La credencial AnsibleForms con cuyo token inicia sesión |
| Compilaciones | Las compilaciones que ejecutó, cada una con su imagen, la referencia con la que se subió y su estado; una fila abre el trabajo de la compilación |

Una compilación va al builder conectado con menos compilaciones en curso, y se rechaza cuando no hay ninguno conectado.
