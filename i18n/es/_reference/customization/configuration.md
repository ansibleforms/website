---
layout: default
title: "Configuración"
parent: "Variables de entorno"
nav_order: 5
translated_from: 9bc9a56287827f155bfa6ff2594b13ec09cc95f1
---

# Configuración
{: .no_toc }

La semilla de configuración, dónde se guarda la configuración, git e ytt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cambia estas variables para decidir de dónde sale la configuración: una semilla de configuración, la base de datos, git o plantillas ytt.

---

## Ejemplo

Aplica una semilla de configuración montada y compruébala cada cinco minutos. En `docker-compose.yml`:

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

## Dónde se guardan los roles, las categorías y las constantes

Los roles, las categorías y las constantes se leen cada uno de sus propios archivos, en este orden:

1. El repositorio con el tipo de uso **Roles**, **Categorías** o **Constantes**: sus archivos que dan `controller_roles:`, `controller_categories:` o `controller_constants:`, y si no el archivo combinado de antes en su raíz (obsoleto).
2. Si no, los archivos de su carpeta local que dan esa clave: [`ROLES_PATH`](paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](paths.html#env_CONSTANTS_PATH).
3. Si no, lo que queda en `config.yaml` (obsoleto, consulta más abajo).

Consulta [Configuración en git](../repositories/config-as-code.html#roles-categories-and-constants), [Roles](../repositories/roles.html), [Categorías](../repositories/categories.html) y [Constantes](../repositories/constants.html).

### config.yaml está obsoleto
{: .no_toc }

Desde la 7.11.0 `config.yaml` está obsoleto, y en la 8.0 ya no se lee. Al arrancar, tras un punto de restauración, la aplicación mueve sus `roles:`, `categories:` y `constants:` a `roles.yaml` de `ROLES_PATH`, `categories.yaml` de `CATEGORIES_PATH` y `constants.yaml` de `CONSTANTS_PATH`, con sus comentarios. Hace lo mismo con la copia guardada en la base de datos por [`ENABLE_CONFIG_IN_DATABASE`](#env_ENABLE_CONFIG_IN_DATABASE). Una clave solo se mueve mientras ningún repositorio la contiene y su carpeta aún no tiene un archivo que la dé.

Lo que no se puede mover se queda en `config.yaml` y se lee de él hasta la 8.0, como indica el registro del servidor: una plantilla ytt, o un archivo que la aplicación no puede escribir, como uno montado desde un ConfigMap. Mueve esas claves a mano a archivos propios, o a un repositorio usado para ellas.

`CONFIG_PATH` y `ENABLE_CONFIG_IN_DATABASE` escriben un aviso al arrancar mientras están definidas, igual que cada llamada a `PUT /api/v2/settings/importConfig` y `PUT /api/v2/settings/exportConfig`. **Configuración > Sistema > General** ya no tiene la pestaña **Configuración**: **Config seed file** está en su pestaña **Servidor**, con la que se abre.

---

## Variables

Todas las variables de este grupo, con su tipo, su valor predeterminado y su descripción:

{% include env_vars_table.html group="configuration" %}
