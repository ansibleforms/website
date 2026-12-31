---
layout: default
title: "Actualizar"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Actualizar
{: .no_toc }

Pasa AnsibleForms a una release más reciente
{: .fs-6 .fw-300 }

---

Para administradores de una instancia en marcha: pasa a una release más reciente, con el mismo método con el que la instalaste.

---

## En esta sección

El procedimiento de actualización depende de cómo instalaste AnsibleForms. Cada método se describe en su propia página:

| Página | Qué cubre |
|---|---|
| [Actualizar a la v7](../upgrade-7.html) | Qué cambiar cuando todavía estás en la 6.5, antes de pasar a la 7 |
| [Con el instalador](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, para una instalación que hizo el instalador o cuyo control puede tomar: copia de seguridad, notas de la release y vuelta atrás |
| [Docker](docker.html) | Descarga la nueva imagen y vuelve a crear el contenedor con los mismos ajustes |
| [Docker Compose](docker-compose.html) | Descarga la nueva imagen y reinicia el proyecto docker-compose |
| [Desde el código fuente](from-source.html) | Descarga el nuevo código, vuelve a compilarlo y reinicia la aplicación |
| [Kubernetes](kubernetes.html) | Actualiza el repositorio de charts y ejecuta `helm upgrade` con tus valores |

{: .note }
> **Primero, una copia de seguridad** Haz una copia de seguridad antes de actualizar (**Configuración → Copias de seguridad**). El esquema de la base de datos se actualiza en el primer arranque de la nueva release, así que la copia de seguridad es tu punto de vuelta atrás si algo sale mal. Desde la 7.3.0, el worker también hace una por sí mismo antes de actualizar desde una release anterior, con el nombre de la release, salvo que [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) sea `0`.

La release que recibes depende de la etiqueta de imagen que ejecutes: `latest` sigue la versión mayor más reciente, mientras que una etiqueta como `7` se queda en esa versión mayor. Todas las etiquetas aparecen en [Etiquetas de imagen](../installation/#image-tags).

---

## De la 7.13 a la 7.14

La 7.14.0 agrupa los ajustes según para qué sirven, y unos pocos desaparecen o se leen de otra manera. Revisa esto después de la actualización, sea cual sea el método:

* **Ajustes que se movieron**: los ajustes de los trabajos tienen una página propia, **Configuración > Sistema > Trabajos**, y los de inicio de sesión, tokens, HTTPS, cabeceras y expresiones están en **Configuración > Sistema > Seguridad**. **SSH**, **Asistente de chat** y **MCP** pasaron de **Conexiones** a **Sistema**. Sus valores siguen como están
* **El nivel de log de la consola**: la consola sigue [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Si `LOG_CONSOLE_LEVEL` (`notice` cuando no está definida) era distinta, `docker logs` y `kubectl logs` muestran más o menos líneas que antes
* **El filtro de la salida de los trabajos**: su valor predeterminado es la palabra `low`, ya no el texto `[low]`. Un valor que definiste tú se conserva (consulta [Seguir un trabajo](../jobs/following.html#follow-a-job))
* **La búsqueda del registro del servidor**: busca el texto que escribes, ya no una expresión regular

Cuatro variables ya no se leen. Quítalas del entorno: una que siga definida se nombra en el log al arrancar, y una que esté en el `controller_general:` de un repositorio se pasa por alto, y la salida del pull la nombra:

| Variable | Qué vale ahora |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` es también el nivel de la consola |
| `JOBS_LIST_SIZE` | La lista de trabajos muestra todos los trabajos, por páginas |
| `LOG_VIEW_LINES` | El registro del servidor muestra todas las líneas, por páginas |
| `RTE_FILES_MAX_MB` | Las carpetas que se envían a un runner no tienen límite de tamaño |

Las direcciones antiguas de las páginas que se movieron no se encuentran, y no redirigen. Cambia los marcadores y los enlaces que las usan:

| Hasta la 7.13 | Desde la 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, o `/settings/jobs` para la validación del lanzamiento, las extravars que se enmascaran y los campos del usuario |
| `/settings/general/jobs` | `/settings/jobs`, o `/settings/general/folders` para las carpetas |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` y `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Volver a una release anterior

Una release anterior arranca sobre una base de datos que actualizó una más reciente, y puede parecer que está bien, pero ya no encuentra todo lo que movió la actualización. Lo que restauras depende de la release a la que vuelves:

| Volver a | Qué restaurar | Por qué |
|---|---|---|
| 7.11.0 o más reciente | Nada | Estas releases leen la misma base de datos y los mismos archivos |
| 7.8.0 a 7.10.x | El `config.yaml` de la copia de seguridad, o la copia entera | Los roles pasaron de `config.yaml` a una carpeta propia en la 7.11.0, y las categorías y las constantes en la 7.9.0. Sin ellos no hay formularios, y no se ejecuta ningún trabajo |
| 7.7.x o anterior | La copia entera | La 7.8.0 también cambió cómo guarda su momento una programación de una sola vez, y la 7.6.0 cambió el nombre de una columna de los ajustes |
| 6.5 | La copia entera | Las conexiones AWX, los ajustes de correo y las definiciones de datasources se movieron o ya no están, y la 6.5 muestra su página del esquema en lugar de los formularios |

Usa una copia de seguridad hecha **antes** de la actualización: la tuya, o la que hace el propio AnsibleForms antes de actualizar la base de datos, desde la 7.3.0, con la descripción *Before the upgrade to* y la nueva versión. Desde la 7.15.0 la retención de copias acaba eliminando esta última, así que descárgala si puedes necesitarla más adelante. Una hecha en la nueva release contiene un `config.yaml` vacío. Todo lo que se guardó después de la copia, trabajos incluidos, se pierde con una restauración entera.

Tres cosas valen para todos los métodos:

* **Vacía primero la base de datos**, y después carga la copia de seguridad: si no, las tablas que solo tiene la release más reciente se quedarían, y confundirían a la próxima actualización
* **Elimina la carpeta `roles`** una vez que `config.yaml` haya vuelto, cuando bajas de la 7.11.0, y por debajo de la 7.9.0 también `categories` y `constants`, nunca en la 7.9 ni en la 7.10, que las usan: la release anterior ignora lo que eliminas, pero la próxima actualización las usaría en lugar de tu `config.yaml`
* **Mantén MySQL en la 9.7** si la actualización lo pasó a ella: MySQL 8.4 se niega a arrancar sobre los archivos de la 9.7, mientras que las releases anteriores de AnsibleForms funcionan con la 9.7

Los pasos de cada método están en **Volver atrás** en su página: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Desde el código fuente](from-source.html#roll-back) y [Kubernetes](kubernetes.html#roll-back). El [instalador](../installation/installer.html#load-a-backup-by-hand) ofrece su propia vuelta atrás cuando la nueva versión no responde, que restaura la base de datos y, desde el instalador 7.14.0, el `config.yaml` de una versión anterior a la 7.11.0. Una base de datos externa en Kubernetes la restauras tú.
