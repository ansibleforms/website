---
layout: default
title: Configuración
parent: Variables de entorno
nav_order: 5
translated_from: 764eecd198486ecf90c20c13cf5df2062957cd53
---

# Configuración
{: .no_toc }

La semilla de configuración, dónde se guarda el contenido del Diseñador, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cambia estas variables para declarar la configuración en una semilla de configuración y para usar git o plantillas ytt.

---

## Ejemplo

Aplica una semilla de configuración montada, y compruébala cada cinco minutos. En `docker-compose.yml`:

```yaml
    environment:
      - CONFIG_SEED_PATH=/seed/seed.yaml
      - "CONFIG_SEED_RELOAD_CRON=*/5 * * * *"
      - ALLOW_ENV_EDIT=0              # the environment is declared here, not on the settings pages
    volumes:
      - ./seed:/seed:ro
```

Una semilla no válida impide que el servidor arranque. Consulta [Semilla de configuración](../seed/) para el formato del archivo.

---

## Dónde se guarda el contenido del Diseñador

Desde la 7.11.0 el contenido del Diseñador se guarda en la base de datos: los formularios, los roles, las categorías, las constantes, los workflows, los archivos de variables, los inventarios y los entornos de ejecución. Los playbooks siguen siendo archivos, en [`ANSIBLE_PATH`](paths.html#env_ANSIBLE_PATH) o en el árbol de trabajo de un repositorio.

| Contenido | De dónde sale |
|---|---|
| Los archivos de un repositorio | Su árbol de trabajo, leído en la base de datos tras cada clone, pull y push. Un guardado en el Diseñador escribe también el archivo en el árbol de trabajo, así que **Push** lo confirma |
| Los archivos locales | Solo la base de datos. Cada uno conserva sus últimas diez versiones, y el **Restaurar** del Diseñador los devuelve desde una copia de seguridad |

Los inventarios y los archivos de variables locales se escriben también en [`INVENTORY_PATH`](paths.html#env_INVENTORY_PATH) y [`VARS_FILES_PATH`](paths.html#env_VARS_FILES_PATH) en cada cambio, para un runner que comparte los archivos de la aplicación y para un playbook que lee uno por su ruta.

### Actualizar a la 7.11.0
{: .no_toc }

El primer arranque de la 7.11.0 importa una sola vez el contenido de antes, tras la copia de seguridad de la actualización:

1. La configuración base, su copia en la base de datos cuando se guardaba allí, si no el `config.yaml` de un repositorio de formularios, si no el archivo de `CONFIG_PATH`: sus roles, categorías y constantes pasan a ser los archivos locales `roles.yaml`, `categories.yaml` y `constants.yaml`, salvo que un repositorio ya dé esa clave.
2. Las carpetas locales: `FORMS_FOLDER_PATH` (cuando no se usa ningún repositorio para formularios), `VARS_FILES_PATH`, `INVENTORY_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH` y `CONSTANTS_PATH`.
3. Los formularios que esperan en `FORMS_STAGING_PATH`, movidos al primer repositorio de formularios.

No se elimina nada del disco, y la importación no se repite. `CONFIG_PATH`, `ENABLE_CONFIG_IN_DATABASE`, `FORMS_FOLDER_PATH`, `FORMS_STAGING_PATH`, `WORKFLOWS_PATH`, `CATEGORIES_PATH`, `CONSTANTS_PATH` y `OLD_BACKUP_DAYS` están obsoletas: el servidor registra una advertencia al arrancar mientras una esté definida, y desaparecen en la 8.0. Configuración > General ya no tiene una pestaña **Configuración**; **Config seed file** está en su pestaña **Servidor**.

`GET /api/v2/settings/config` sigue devolviendo los roles como `config_yaml`, para Configuración > Roles; `PUT /api/v2/settings/importConfig`, `PUT /api/v2/settings/exportConfig` y `GET /api/v2/config/mode` responden `410 Gone`.

---

## Variables

Todas las variables de este grupo, con su tipo, su valor predeterminado y su descripción:

{% include env_vars_table.html group="configuration" %}
