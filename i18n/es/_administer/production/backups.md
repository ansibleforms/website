---
layout: default
title: "Copias de seguridad"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Copias de seguridad
{: .no_toc }

Copias nocturnas, qué contienen, cómo restaurarlas y qué más conviene guardar
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué copiar

La copia nocturna abarca la base de datos y los archivos locales del Diseñador. El resto lo tienes que copiar tú:

| Qué | En la copia nocturna | Qué hacer |
|---|---|---|
| La base de datos | Sí | Nada |
| Los formularios, roles, categorías, constantes, workflows, archivos de variables e inventarios locales | Sí | Nada |
| El archivo de entorno de las páginas de configuración, `.env` | Sí, sin sus secretos maestros | Guarda los secretos, como se indica abajo |
| `ENCRYPTION_SECRET` y `ACCESS_TOKEN_SECRET` | Nunca, por diseño | Guárdalos en tu gestor de secretos: sin el secreto de cifrado, las credenciales de una copia no se pueden leer |
| Las propias copias | No: están en el mismo volumen que la instancia | Copia [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) a otro host, o [descárgalas](#download-and-import) |
| Los playbooks locales, los archivos subidos, los certificados y los logs | No | Haz una copia de la [carpeta persistente](../how-it-works.html#in-the-persistent-folder), o guarda los playbooks en un repositorio |
| La clave SSH y los hosts conocidos | No | Haz una copia de la carpeta `.ssh` de [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Los clones de los repositorios git | No: se pueden volver a clonar | Haz **Push** de lo que esté pendiente, ya que un cambio sin enviar está solo en el clon |

Con el proyecto Docker Compose, una copia de toda la carpeta `data/` contiene todos los archivos, incluidas la clave SSH, las funciones propias y los roles y colecciones de Ansible.

---

## Copias nocturnas

AnsibleForms hace una copia de seguridad de sí mismo cada noche a medianoche, en la zona horaria de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC por defecto). Desde la 7.8.0 es la tarea del sistema **Copiar la base de datos**, cuya hora un administrador cambia en **Trabajos > Sistema** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); consulta [Tareas del sistema](../jobs/system-tasks.html). Estos ajustes la controlan:

| Variable | Predeterminado | Significado |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Dónde se escriben las copias, cada una en una carpeta con su marca de tiempo |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Cuántas copias automáticas se conservan, las nocturnas y las de antes de una actualización; `0` las conserva todas; el valor por defecto era `7` hasta la 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | El comando que vuelca la base de datos |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | El comando que reproduce un volcado al restaurar |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Cuánto tiempo pueden durar el volcado y la restauración |

Los usuarios con la opción de rol `allowBackupOps` también pueden hacer una copia en cualquier momento con **Crear copia de seguridad** en la página **Copias de seguridad**. La retención solo elimina estas copias automáticas, y solo cuentan para ella las copias con un volcado utilizable, así que una serie de noches fallidas nunca desplaza la última copia buena.

Antes de que una actualización cambie la base de datos, el worker hace primero una copia normal, una vez por versión, llamada *Before the upgrade to &lt;version&gt;*. Aparece en la página **Copias de seguridad**. Desde la 7.15.0 la retención la cuenta y la elimina junto con las nocturnas; antes no se eliminaba nunca. Si falla (no hay herramienta de volcado, no se puede escribir en `BACKUP_PATH`), la actualización se detiene e indica el motivo, de modo que la aplicación nunca arranca sobre una base de datos a medio actualizar. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` actualiza sin copia.

Los comandos pueden ser envoltorios como `docker exec <container> mysqldump`, siempre que su primera palabra exista localmente. Desde la 7.3.0 se ejecutan sin shell: las comillas y `$NAME` del entorno del comando funcionan, pero `;`, `|`, `&&`, `>` y `<` se rechazan.

---

## Permisos en la base de datos

El volcado se ejecuta como [`DB_USER`](../customization/server.html#env_DB_USER), y no necesita más permisos que los que necesita la propia aplicación:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

El volcado se hace con `--no-tablespaces`, así que no hace falta el permiso `PROCESS` de todo el servidor, y omite las tablas que describen los procesos en ejecución (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). La restauración lo reproduce con el mismo usuario. La página **Estado** muestra un aviso en su comprobación **Usuario de la base de datos** cuando el usuario tiene permisos sobre todas las bases de datos, como `root`.

---

## Qué contiene una copia

Cada copia es una carpeta dentro de `BACKUP_PATH`, con el nombre de su marca de tiempo UTC (`YYYYMMDDHHmmss`), que contiene:

| Archivo | Contenido |
|------|---------|
| `ansibleforms.sql` | El volcado de la base de datos `AnsibleForms`: usuarios, grupos, credenciales, trabajos, ajustes, el registro de auditoría |
| `config.yaml` | El archivo de [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), obsoleto desde la 7.11.0, mientras exista |
| `forms/` | La carpeta de [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Las carpetas de [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) y [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), desde la 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Las carpetas de [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) y [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), desde la 7.11.0 |
| `staging/` | La carpeta de [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), desde la 7.11.0 |
| `managed.env` | El archivo de entorno que escriben las páginas de configuración, sin `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` ni `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | La descripción de la copia |

Cada carpeta va con sus enlaces simbólicos, listados en `<folder>-links.json`; una carpeta no definida o inexistente se omite. La página de copias de seguridad muestra un campo por carpeta incluida.

Los playbooks de [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) **no** están en una copia de seguridad: son del runner y pueden ser grandes. Guárdalos en un repositorio, o haz tú mismo la copia de esa carpeta o del volumen persistente.

Una copia cuyo volcado falla se vuelve a eliminar y se registra como error. La página **Estado** avisa cuando no hay ninguna copia o la más reciente tiene más de dos días, muestra un problema cuando la más reciente no tiene un volcado utilizable, y comprueba que la herramienta de volcado existe.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS), en cambio, conserva los puntos de restauración del diseñador (60 días por defecto).

---

## Descargar e importar

Una copia sale del host, y vuelve o va a otro host, como un único archivo `.tar.gz` desde la página **Copias de seguridad**:

| Acción | Qué hace |
|---|---|
| **Descargar** | En el menú de la fila de una copia y en su página, desde la 7.4.0. Guarda la carpeta de la copia como `ansibleforms-backup-<folder>.tar.gz`. |
| **Importar copia de seguridad** | Sobre la lista, desde la 7.11.0. Toma un archivo descargado y una descripción opcional, que sustituye a la del propio archivo, y lo añade a la lista como una copia nueva. Todavía no se restaura nada. |

Una importación acepta como mucho 10 GiB, y 20 GiB una vez descomprimida. Se rechaza un archivo que no sea una copia hecha por AnsibleForms, o que no tenga un volcado de la base de datos. Ambas acciones se escriben en el [registro de auditoría](../observability/audit-log.html). Un archivo descargado contiene toda la base de datos y el archivo de entorno con sus demás credenciales, como `DB_PASSWORD`, así que protégelo tanto como la propia instancia.

---

## Restaurar una copia

Restaura desde la [página **Copias de seguridad**](../gui/administration.html#restore), con **Crear una nueva copia de seguridad antes de restaurar** marcado. Una restauración:

* reproduce `ansibleforms.sql`, que sustituye toda la base de datos; desde la 7.3.0, una copia de una versión anterior se vuelve a actualizar después, como al arrancar una versión nueva, y se informa de cualquier parche que falle. Desde la 7.14.0, las tablas que la copia no contiene, añadidas por una versión más reciente, se eliminan antes de esa actualización; si no, se podrían perder el token de una conexión AWX y el inicio de sesión del servidor de correo
* vuelve a copiar `config.yaml` cuando la copia tiene uno, y reemplaza cada carpeta que contiene por su copia: los archivos que no están en la copia se eliminan en lugar de conservarse, los enlaces y el modo de la carpeta se mantienen, y una copia fallida devuelve la carpeta a su estado anterior. Una carpeta que la copia no contiene, como en una copia de antes de la 7.11.0 que solo contiene los formularios, se queda como está
* **no** restaura `managed.env`, porque describe el host del que procede la copia. El botón **Restaurar entorno** lo recupera si se le pide, guarda el archivo actual como `.env.bak` y requiere un reinicio.

Para volver a una release anterior, restaura la copia con **esa** release en marcha, o a mano, nunca con la más reciente, que vuelve a actualizar la base de datos al momento: consulta [Volver a una release anterior](../upgrading/index.html#going-back-to-an-older-release).

Una copia sin un volcado utilizable se rechaza; desde la 7.14.0 también una cuyo volcado está cortado, antes de tocar nada. Una restauración que falla a medias deja la base de datos restaurada en parte: corrige la causa y vuelve a ejecutar la restauración, antes de que AnsibleForms se reinicie.

Los trabajos que estaban en curso cuando se hizo la copia vuelven como `abandoned`, ya que nada los sigue ya.

En un host nuevo, define el mismo `ENCRYPTION_SECRET` antes de restaurar, o las credenciales guardadas no se podrán descifrar. Con otra clave, consulta [Restaurarla](../security/secrets/backups-and-loss.html#restoring-it).
