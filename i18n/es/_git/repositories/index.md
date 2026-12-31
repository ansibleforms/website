---
layout: default
title: "Repositorios git"
nav_order: 1
has_children: true
has_toc: false
redirect_from:
  - /repositories.html
permalink: /repositories/
translated_from: 6762398b920d65890ce2fa58569de1eaac0aaee9
---

# Repositorios git
{: .no_toc }

Guarda formularios, playbooks, ajustes y conexiones en git
{: .fs-6 .fw-300 }

---

Para administradores que guardan formularios, playbooks y la configuración de la aplicación en git: qué puede contener un repositorio y qué origen prevalece.

---

## Para qué sirve un repositorio

Un repositorio es un remoto git que AnsibleForms clona y mantiene al día, y sus tipos de uso dicen qué toma de él la aplicación. Desde la 7.8.0 el paso **Uso** de un repositorio lista los tipos de uso bajo seis encabezados: **Diseñador**, **Trabajos**, **Sistema**, **Apariencia**, **Acceso** y **Conexiones**. Los tipos de **Diseñador** son los archivos que la aplicación lee tal como están:

| Tipo de uso | Qué lee AnsibleForms de él | Dónde en el repositorio |
|---|---|---|
| **Formularios** | Los archivos de formulario, que el diseñador también guarda de vuelta en él, y sus archivos de variables | `forms`, o la raíz; archivos de variables en `vars` |
| **Playbooks** | Los playbooks de Ansible que ejecutan los trabajos | `playbooks`, o la raíz |
| **Workflows** | Los archivos de [workflow](../workflows/), que el diseñador también guarda de vuelta en él | cualquier carpeta |
| **Inventarios** | Un inventario, con el nombre del repositorio, que un formulario nombra con `inventory:` | la raíz: `inventory.yaml`, `group_vars`, `host_vars` |
| **Entornos de ejecución** | Los [entornos de ejecución](../rte/designer.html) que compila un builder, que el diseñador también guarda de vuelta en él; desde la 7.9.0 | cualquier carpeta: los archivos que dan `runner_execution_environments:` |
| **Tipos de credencial** | Los [tipos de credencial personalizados](../credentials/custom-types.html), que el diseñador también guarda en él; desde la 7.15.0 | cualquier carpeta: los archivos con `controller_credential_types:` |
| **Categorías**, **Constantes** | Las categorías y las constantes, que el diseñador también guarda de vuelta en su archivo | el archivo que da `controller_categories:` o `controller_constants:` |

Todos los demás tipos guardan ajustes, usuarios o conexiones de la aplicación en archivos YAML, leídos y escritos en ambos sentidos: las programaciones, los ajustes de General, las páginas de Apariencia, los usuarios, grupos y roles, los inicios de sesión, las credenciales, los runners y las demás conexiones. Se describen en [Configuración en git](config-as-code.html).

**Formularios**, **Tipos de credencial**, **Playbooks**, **Workflows**, **Inventarios** y **Entornos de ejecución** pueden marcarse en varios repositorios, y cada uno de los demás tipos en un repositorio como máximo. Un formulario ejecuta los playbooks del primer repositorio de **Playbooks**, salvo que nombre el suyo con `playbookRepository`. Cada repositorio se clona en una subcarpeta con su nombre, bajo [`REPO_PATH`](../customization/paths.html#env_REPO_PATH).

El interruptor **¿Usar para configuración?** de antes de 7.8.0 se sustituye por **Roles**, **Categorías** y **Constantes**, cada uno leído del archivo que da su clave; el archivo combinado de antes de un repositorio aún se lee, obsoleto (consulta [Roles, categorías y constantes](config-as-code.html#roles-categories-and-constants)), y cada uno tiene su página: [Roles](roles.html), [Categorías](categories.html), [Constantes](constants.html).

### Un repositorio para todo

Un único repositorio puede contener formularios, archivos de variables, configuración y playbooks, con los tipos de uso marcados y una subcarpeta por tipo.

```
forms-repo/
├── config/            # categories.yaml, constants.yaml, roles.yaml
├── forms/             # form files (*.yaml)
├── playbooks/         # Ansible playbooks and roles
└── vars/              # vars files used by forms
```

### Un repositorio por finalidad

Los repositorios separados permiten que cada equipo sea dueño de su parte, cada uno con sus propios tipos de uso y los archivos directamente en la raíz.

| Repositorio | Tipos de uso | Contenido en la raíz |
|---|---|---|
| `af-platform` | **Roles**, **Categorías**, **Constantes**, **Credenciales**, **Runners** | `roles.yaml`, `categories.yaml`, `constants.yaml`, `connections.yaml` |
| `af-forms-network`, `af-forms-storage` | **Formularios** | Los archivos de formulario de cada equipo, combinados en una sola lista |
| `af-playbooks` | **Playbooks** | Los playbooks y roles |

Los archivos de variables vienen de la carpeta `vars` del primer repositorio de formularios que tenga una.

---

## Cómo se combinan los repositorios con las carpetas locales

El contenido de un repositorio sustituye a la carpeta local correspondiente; esta tabla resume de dónde se lee cada tipo de archivo.

| Contenido | Se lee de, gana la primera coincidencia |
|---|---|
| Roles, categorías, constantes | Cada clave por separado: 1. el archivo que da `controller_roles:`, `controller_categories:` o `controller_constants:` en el repositorio con ese tipo de uso <br> 2. el archivo combinado de antes de ese repositorio (obsoleto) <br> 3. los archivos de su carpeta local: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH) (desde la 7.11.0), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) (desde la 7.9.0) <br> 4. lo que queda en `config.yaml` (obsoleto desde la 7.11.0, consulta [Dónde se guardan los roles, las categorías y las constantes](../customization/configuration.html#where-the-roles-categories-and-constants-are-kept)) |
| Formularios | Todos los repositorios **Formularios** más `FORMS_STAGING_PATH`; [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) solo cuando no hay ninguno |
| Playbooks | El repositorio de **Playbooks** que nombra el formulario con `playbookRepository`, si no el primero, y si no hay ninguno [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) |
| Archivos de variables | La carpeta `vars` del primer repositorio **Formularios** que tenga una, si no [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) |
| Workflows | Todos los repositorios **Workflows** más [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), juntos |
| Inventarios | Todos los repositorios de **Inventarios**, un inventario cada uno, más los [inventarios locales](../designer/#local-inventories), juntos |
| Entornos de ejecución | Todos los repositorios de **Entornos de ejecución**, juntos; no tienen carpeta local |
| Tipos de credencial | Todos los repositorios de **Tipos de credencial**, juntos; no tienen carpeta local |

Los formularios de varios repositorios se leen en el orden en que se añadieron los repositorios. Cuando dos de ellos contienen un formulario con el mismo nombre, se usa la copia del repositorio añadido primero y un aviso nombra ambas copias, así que mantén los nombres de formulario únicos entre repositorios.

---

## Solución de problemas

La mayoría de los problemas se ven en la columna **Pull** y en **Mostrar salida del último pull** (o **Mostrar salida del último push**), que contienen el propio mensaje de error de git.

- [Falla el clonado o el pull de un repositorio](../troubleshooting.html#a-repository-clone-or-pull-failed): autenticación, hosts conocidos y cambios locales.
- [El repositorio de formularios aún no está clonado](../troubleshooting.html#the-forms-repository-is-not-cloned-yet): el diseñador no puede guardar antes del primer clone.
- Un repositorio atascado en `running` se restablece a `failed`: tras un reinicio, en el siguiente inicio; en un minuto cuando el nodo que ejecuta su operación de git deja de responder durante 2 minutos; y en cualquier caso tras 2 horas. Vuelve a ejecutar **Pull**.

---

## En esta sección

Cada tema tiene su propia página:

| Página | Qué cubre |
|---|---|
| [Añadir un repositorio](adding.html) | La página Repositorios, cada campo de un repositorio y cómo declarar uno en la semilla de configuración |
| [Autenticación](authentication.html) | HTTPS con un token, SSH con la clave generada y comandos de git personalizados |
| [Traer cambios](pulling.html) | Pulls programados, manuales y por API, y cambios locales |
| [Diseñador y push](designer.html) | Edita formularios en el diseñador y haz push de ellos al repositorio |
| [La estructura propia de Ansible](ansible-layout.html) | Guardar los playbooks e inventarios en las carpetas que usa el propio Ansible |

Lo que contiene un repositorio se describe con su tema:

| Página | Qué cubre |
|---|---|
| [Configuración en git](config-as-code.html) | Cada ajuste guardado en un repositorio git, leído y escrito en ambos sentidos |
| [Roles](roles.html) | Asigna usuarios y grupos a roles, guardados bajo `controller_roles:` |
| [Categorías](categories.html) | Agrupa los formularios de la página Formularios, guardadas bajo `controller_categories:` |
| [Constantes](constants.html) | Valores que todo formulario puede reutilizar, guardados bajo `controller_constants:` |
