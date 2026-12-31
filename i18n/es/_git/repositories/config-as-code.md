---
layout: default
title: "Configuración en git"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# Configuración en git
{: .no_toc }

Cada ajuste guardado en un repositorio git, leído y escrito en ambos sentidos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que quieren los ajustes, los usuarios y las conexiones de AnsibleForms revisados y versionados en git, desde la 7.8.0.

---

## Los tipos de uso

El paso **Uso** de un repositorio, en su asistente y en la pestaña **Uso** de su página, indica qué toma la aplicación de él. Los tipos se agrupan bajo seis encabezados, cada uno con el número de tipos que contiene, por ejemplo **Diseñador (8)**. Cada tipo tiene su propia casilla y una línea corta que dice qué contiene el repositorio para él; la casilla de un encabezado marca o desmarca todos los tipos de ese encabezado que se pueden marcar.

| Encabezado | Tipos de uso (indicador) |
|---|---|
| **Diseñador** | **Categorías** (`use_for_categories`), **Constantes** (`use_for_constants`), **Formularios** (`use_for_forms`), **Inventarios** (`use_for_inventories`), **Playbooks** (`use_for_playbooks`), **Workflows** (`use_for_workflows`), **Entornos de ejecución** (`use_for_rte`, desde la 7.9.0), **Tipos de credencial** (`use_for_credential_types`, desde la 7.15.0) |
| **Trabajos** | **Programaciones** (`use_for_schedules`) |
| **Sistema** | **General** (`use_for_general`, que incluye también los ajustes de las páginas **Trabajos** y **Seguridad**) y, en **Conexiones** hasta la 7.13, **SSH** (`use_for_ssh`), **Asistente de chat** (`use_for_chat_assistant`) y **MCP** (`use_for_mcp`) |
| **Apariencia** | **Valores predeterminados** (`use_for_defaults`), **Logo** (`use_for_logo`), **Icono** (`use_for_icon`), **Nombre** (`use_for_name`), **Enlaces** (`use_for_links`), **Etiquetas** (`use_for_labels`), **Anuncios** (`use_for_announcements`) |
| **Acceso** | **Aviso legal** (`use_for_disclaimer`), **Usuarios** (`use_for_users`), **Grupos** (`use_for_groups`), **Roles** (`use_for_roles`), **Delegaciones** (`use_for_delegations`, desde la 7.12.0), **LDAP** (`use_for_ldap`), **SSO** (`use_for_sso`) |
| **Conexiones** | **Repositorios** (`use_for_repositories`), **Credenciales** (`use_for_credentials`), **Almacenes de secretos** (`use_for_secret_stores`), **Registros** (`use_for_registries`, desde la 7.9.0), **Bases de datos** (`use_for_databases`), **Runners** (`use_for_runners`), **Notificaciones** (`use_for_notifications`), **Syslog** (`use_for_syslog`), **Trazas** (`use_for_tracing`, desde la 7.13.0) |

**Formularios**, **Tipos de credencial**, **Inventarios**, **Playbooks**, **Workflows** y **Entornos de ejecución** pueden marcarse en varios repositorios. Un formulario ejecuta los playbooks del primer repositorio de **Playbooks**, salvo que nombre el suyo con `playbookRepository`. Cada uno de los demás tipos pertenece a un repositorio como máximo, y la API y la semilla de configuración rechazan un segundo. Un tipo que tiene otro repositorio se muestra marcado en gris y desactivado, con un tooltip que nombra ese repositorio: `Already managed by the "platform" repository`.

Activar o desactivar un tipo de uso es un cambio solo para administradores, como lo son la **Uri** y la **Rama** (consulta [Quién puede cambiar un repositorio](adding.html#who-may-change-a-repository)).

---

## Dónde los guarda un repositorio

Un repositorio contiene un tipo en cualquier archivo YAML, con cualquier nombre y en cualquier carpeta: la clave de nivel superior del archivo dice qué tipo contiene. Esa clave es `controller_` y la clave del tipo: `controller_credentials:`, `controller_roles:`, `controller_defaults:`. Solo los entornos de ejecución tienen otra, `runner_execution_environments:`. Se examinan todos los archivos `.yaml` o `.yml` del repositorio, a cualquier profundidad, salvo los archivos y carpetas ocultos. Un archivo puede contener varios tipos, y un tipo puede repartirse en muchos archivos.

| Clave | Contiene |
|---|---|
| `controller_general:`, `controller_mcp:`, `controller_ssh:`, `controller_chat_assistant:`, `controller_defaults:`, `controller_logo:`, `controller_icon:`, `controller_name:`, `controller_links:` | un mapa, para lo que la aplicación tiene uno solo; lo da un archivo como máximo |
| `controller_users:` | una lista de usuarios, cada uno identificado por su `type` (local si se omite) y su `username` |
| `controller_disclaimer:` | una lista de versiones, cada una identificada por su `version` |
| `controller_approval_delegations:` | una lista de delegaciones, cada una identificada por su `user` y su `start` |
| `controller_roles:`, `controller_categories:`, `controller_constants:` | los roles y las categorías como listas, las constantes como un mapa: consulta [Roles](roles.html), [Categorías](categories.html), [Constantes](constants.html) |
| `runner_execution_environments:` | una lista de [entornos de ejecución](../rte/designer.html), cada uno identificado por su `name`, único entre los repositorios (`runner_rte:` antes de la 7.10.0, que se sigue leyendo) |
| `controller_credential_types:` | una lista de [tipos de credencial personalizados](../credentials/custom-types.html), cada uno localizado por su `name`, único entre los repositorios; desde la 7.15.0 |
| cualquier otra clave `controller_` | una lista de entradas, cada una identificada por su `name` |

Un objeto se identifica por su nombre dentro de su tipo, nunca por su archivo: una entrada movida a otro archivo conserva su objeto. Una clave simple (`credentials:`, el `roles:` de un archivo de requisitos de Galaxy, el `labels:` de un archivo de variables) no es de ningún tipo, y la aplicación nunca la lee ni la escribe. Un formulario nunca es el archivo de un tipo, y una clave de un tipo para el que no se usa el repositorio se deja tal cual, con una indicación en la salida del pull.

### Roles, categorías y constantes

Cada uno de los tres es un tipo de uso propio, que contiene un repositorio como máximo, y tiene su propia página: [Roles](roles.html), [Categorías](categories.html) y [Constantes](constants.html).

Cada uno se lee de los archivos de su repositorio que dan su clave en el nivel superior, con cualquier nombre y en cualquier carpeta; un archivo puede dar los tres. Cada uno puede repartirse en varios archivos, dando cada rol, categoría o constante una sola vez: el diseñador muestra los archivos de las categorías y de las constantes junto a sus editores, donde añades una carpeta o un archivo y eliminas uno. Una clave que no contiene ningún repositorio sigue siendo local, en archivos de su carpeta local: [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) o [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH). Las que `config.yaml` aún contiene, obsoleto desde la 7.11.0, se mueven allí al arrancar.

{: .note }
> El archivo combinado de antes de un repositorio, con claves simples `roles:`, `categories:` y `constants:`, aún se lee en la 7.x para una clave que no da ningún archivo: obsoleto desde la 7.8.0 y ya no se lee en la 8.0, como indican el registro del servidor, la salida del pull y la página del repositorio. Mueve cada clave a un archivo propio, por ejemplo `roles.yaml` con `controller_roles:`. Desde la 7.9.0 la configuración base pasa sus categorías y constantes a sus carpetas locales al arrancar, y conserva los roles que no contiene ningún repositorio.

El interruptor **¿Usar para configuración?** de antes desaparece: una instancia actualizada da **Roles**, **Categorías** y **Constantes** al repositorio que lo tenía. La semilla de configuración, las entradas `controller_repositories:` de un repositorio y la API aún aceptan `use_for_config` como alias obsoleto de los tres, con un aviso.

---

## En ambos sentidos: git y la aplicación

Un repositorio usado para un tipo se mantiene sincronizado con la aplicación en ambos sentidos, y la base de datos de la aplicación sigue siendo lo que se ejecuta.

| Sentido | Qué ocurre |
|---|---|
| De git a la aplicación | Tras cada pull, clone o reset del repositorio, y al iniciar el servidor, se leen sus archivos: un nombre nuevo crea un objeto, una entrada cambiada lo cambia, una entrada eliminada lo elimina. Tras un reset, en cambio, un objeto sin entrada se conserva en la aplicación, desvinculado del repositorio |
| De la aplicación a git | Un guardado en la aplicación se escribe de vuelta en el archivo de la entrada: solo los campos que cambió, conservando los comentarios del archivo, las demás claves y las demás entradas. Un objeto nuevo va al final del primer archivo que da la clave del tipo, y si no a un archivo con el nombre del tipo en la raíz (`credentials.yaml`, `delegations.yaml`), que se crea; un borrado elimina su entrada. Queda a la espera del **Push** del repositorio |

Lo que una entrada omite, o elimina a propósito, sigue dos reglas, aparte de los roles, las categorías y los entornos de ejecución:

- **Una clave eliminada** de una entrada de una lista vuelve al valor que recibe un objeto nuevo; solo se conserva un secreto. En un tipo que es un único mapa, como `controller_defaults:`, lo que el archivo omite se queda como lo tiene la aplicación.
- **`state: absent`** en una entrada de una lista elimina su objeto, igual que al eliminar la entrada, también tras un reset. La semilla de configuración no lo admite.

Algunas entradas no se aplican tal cual, y la salida del pull lo dice:

| Entrada | Qué ocurre |
|---|---|
| No válida | Se rechaza solo esa, con su lugar y el motivo; el objeto de ese nombre se queda como estaba, y las demás entradas se aplican |
| Dos con el mismo nombre | Se rechazan las dos, nombrando ambos lugares |
| Nombra un objeto que aún no existe, como un runner su credencial | Espera, y se vuelve a leer en el siguiente pull de ese tipo |
| Eliminada, mientras algo aún usa su objeto | Se rechaza: el objeto se conserva hasta que nada lo use |
| Renombrada en git | Se sigue cuando un nombre desaparece de un archivo y aparece en él un solo nombre nuevo, con el resto sin cambios: el objeto conserva sus secretos y lo que lo usa |
| Declarada también por la [semilla de configuración](../seed/) | No se aplica: el objeto de la semilla, o el campo de la página que declara, sigue siendo de la semilla |

### Activar o desactivar un uso

Guardar un repositorio con un tipo activado o desactivado pregunta primero qué hacer, y muestra lo que hará el cambio.

| Cambio | Pregunta | Qué hace |
|---|---|---|
| Activar | **Activar Credenciales**: `¿Usar platform para Credenciales?` | Se hace pull del repositorio y se leen sus entradas; git gana en un nombre que tienen ambos; los demás objetos de la aplicación se escriben en el repositorio, a la espera del **Push**, sin sus secretos |
| Desactivar | **Desactivar Credenciales**: `¿Dejar de usar platform para Credenciales?` | Se hace pull del repositorio una vez más y luego se desvinculan sus objetos: se quedan en la aplicación tal como están, y los archivos de git no se tocan |
| Varios | **Cambiar el uso**: `¿Cambiar para qué se usa platform?` | Una sola pregunta, con una sección por tipo, confirmada con **Guardar el uso** |

La pregunta también lista lo que se queda en la aplicación: los objetos de la semilla de configuración, los runners que [se registraron por sí mismos](../runners/list.html#registration-in-database-mode) en modo base de datos y los que esperan aprobación. Después, un mensaje dice qué tomó cada tipo, por ejemplo `Credenciales: 2 leídos de sus archivos, 3 escritos en el repositorio (a la espera del Push), 1 sustituidos por git, 0 conservados en esta aplicación.`

### Qué dice la salida del pull

El **Mostrar salida del último pull** del repositorio contiene una línea por tipo después de la propia salida de git.

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

Un objeto guardado en un repositorio muestra **Repositorio: platform** en su página (el nombre de su repositorio), con el archivo de su entrada en el tooltip. Guardarlo escribe ese archivo, y el **Push** del repositorio lo envía a git.

---

## Secretos

Git nunca contiene un secreto en claro: un campo secreto de una entrada es solo una referencia `${ENV}`, resuelta desde el entorno. Las contraseñas, los tokens, los client secrets y las claves se escriben como `${SEED_RTE_TOKEN}`, igual que en la [semilla de configuración](../seed/). Una entrada con un secreto en claro, o que nombra una variable no definida, se rechaza y se nombra en la salida del pull; lo mismo ocurre con una variable del propio servidor (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …). Un secreto omitido en una entrada conserva el de la base de datos de la aplicación, y la aplicación escribe sus propios objetos en git sin sus secretos.

Un secreto escrito en la aplicación para un objeto cuya entrada lo da como referencia `${ENV}` se rechaza: cambia la variable, o la entrada en git. Cómo definir las variables en cada plataforma está en [Secretos desde el entorno](../secrets-from-the-environment.html).

---

## El diseñador y estos archivos

El diseñador se mantiene fuera de los archivos de los tipos de uso, así que editar un formulario nunca cambia un ajuste. Nunca lista, lee, escribe ni elimina un archivo que da la clave de un tipo que contiene su repositorio, ni las imágenes que nombra ese archivo. También se niega a escribir un archivo cuyo contenido daría la clave de un tipo, y la carga de formularios nunca lee ese archivo como formulario.

---

## Cada tipo, con un ejemplo

Las entradas de cada tipo están en el formato de la semilla de configuración, así que un elemento de la semilla y una entrada de repositorio son intercambiables. [Cada tipo, con un ejemplo](config-types.html) muestra el YAML de cada uno:

- [Categorías, constantes y roles](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [Entornos de ejecución](config-types.html#execution-environments){: #execution-environments}
- [Programaciones](config-types.html#schedules){: #schedules}
- [General](config-types.html#general){: #general}
- [Valores predeterminados, logo, icono, nombre y enlaces](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [Etiquetas y anuncios](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [Aviso legal](config-types.html#disclaimer){: #disclaimer}
- [Usuarios y grupos](config-types.html#users-and-groups){: #users-and-groups}
- [Delegaciones de aprobación](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP y SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [Repositorios](config-types.html#repositories){: #repositories}
- [Credenciales, almacenes de secretos y bases de datos](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [Registros](config-types.html#registries){: #registries}
- [Runners](config-types.html#runners){: #runners}
- [Desactivados](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [Notificaciones y syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [Asistente de chat y MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
