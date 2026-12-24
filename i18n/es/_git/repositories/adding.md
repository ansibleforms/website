---
layout: default
title: "Añadir un repositorio"
parent: "Repositorios git"
nav_order: 1
translated_from: 17ec06903b7e6a7ccf99d031ad2d5d97bd7cf639
---

# Añadir un repositorio
{: .no_toc }

La página Repositorios, cada campo de un repositorio y cómo declarar uno en la semilla de configuración
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La página Repositorios

Los repositorios se gestionan en **Configuración > Conexiones > Repositorios**, que necesita la [opción de rol](../repositories/role-options.html) `showSettings` o, desde la 7.3.0, `showConnectionsSettings`. Algunos cambios son solo para un administrador, consulta [más abajo](#who-may-change-a-repository).

![Repositorios](../assets/screenshots/git.jpg)

La lista muestra **Habilitado** (desde la 7.9.0), **Nombre**, **Rama**, **Carpeta** (desde la 7.10.0), **Cabeza** (el hash corto del commit en el que está), **Descripción**, **Pull** y **Push**. En una pantalla estrecha se omiten la rama, la carpeta y la cabeza. La pestaña **Detalles** de un repositorio muestra las mismas insignias de Pull y Push sobre su cabeza:

| Columna | Qué indica |
|---|---|
| **Pull** | El último clone, pull o reset: **En ejecución** mientras git trabaja, luego **Correcto** o **Fallido**; un guion antes del primero |
| **Push** | **Fallido** cuando el último push falló; **Cambios pendientes** cuando los cambios guardados aquí, por el diseñador, aún no se han enviado al remoto; **Correcto** cuando no hay nada pendiente; un guion antes del primer push |

Desde la 7.11.0 un repositorio cuyo último pull o push falló también cuenta en la [campana](../notifications/in-the-app.html#the-bell) de la cabecera, hasta que el siguiente funcione.

**Correcto** en la columna Push solo significa que no hay nada pendiente de enviar: el remoto puede tener aún commits más recientes que trae un pull. El menú de cada fila contiene estas acciones:

| Acción | Qué hace |
|---|---|
| **Editar** | Cambiar los campos de abajo |
| **Pull** | Clonar el repositorio, o hacer pull cuando el árbol de trabajo ya existe; se rechaza mientras tenga cambios sin enviar, consulta [Cambios locales](pulling.html#local-changes) |
| **Push** | Hacer commit y push del árbol de trabajo; solo en repositorios con algún tipo de uso marcado, y activo solo mientras haya cambios aún sin enviar |
| **Restablecer** | Borrar el árbol de trabajo y volver a clonarlo, lo que descarta los cambios locales. Un objeto creado en la aplicación y nunca enviado con un push se queda en la aplicación, [desvinculado](config-as-code.html#both-ways-git-and-the-app) |
| **Cambiar credenciales** | Abrir la pestaña **Credenciales** del repositorio, para elegir la credencial que usa git |
| **Activar** o **Desactivar** | La activa o la desactiva al instante, según corresponda (desde la 7.9.0), consulta [Desactivar un repositorio](#turning-a-repository-off) |
| **Mostrar salida del último pull** | Mostrar la salida de git del último clone, pull o reset, con la contraseña enmascarada |
| **Mostrar salida del último push** | Mostrar la salida de git del último push, con la contraseña enmascarada |
| **Eliminar** | Quitar el registro y su árbol de trabajo bajo `REPO_PATH`; solo un administrador |

Dos botones encima de la lista actúan sobre todos los repositorios, salvo los desactivados:

| Botón | Qué hace |
|---|---|
| **Pull de todos** | Hace pull de todos: primero los que contienen ajustes y conexiones, uno tras otro, las credenciales antes que lo que inicia sesión con ellas, y luego los demás a la vez. Un repositorio con cambios sin enviar se omite, y un mensaje lo nombra |
| **Push de todos** | Desde la 7.7.0, hace push de cada repositorio con cambios sin enviar, uno tras otro; atenuado mientras no hay ninguno |

Desde la 7.9.0 cada fila tiene una casilla: las filas marcadas se eliminan juntas, salvo un repositorio que contiene objetos de la aplicación, cuya eliminación hace su propia pregunta desde su fila.

Solo se ejecuta una operación de git a la vez en un repositorio. Una segunda se rechaza con `Repository '<name>' not found or already running, try again later`.

---

## Añadir un repositorio

Haz clic en **Añadir repositorio**: un asistente pide los campos en cuatro pasos (**Repositorio**, **Credenciales**, **Uso**, **Programación del pull**), y AnsibleForms inicia el clone en segundo plano en cuanto guardas.

![Editar repositorio](../assets/screenshots/git-edit.jpg)

| Paso | Campo | Obligatorio | Significado |
|---|---|---|---|
| Repositorio | **Nombre** | sí | El nombre de la carpeta bajo `REPO_PATH`; letras, dígitos, guion, guion bajo y punto |
| Repositorio | **Descripción** | no | Una descripción de texto libre; la propia página del repositorio pide una antes de guardar |
| Repositorio | **Rama** | sí | La rama que se clona, de la que se hace pull y a la que se hace push, por ejemplo `main`; obligatoria desde la 7.3.0. Solo un repositorio de la semilla de configuración puede omitirla, para clonar la rama predeterminada del remoto |
| Repositorio | **Carpeta** | no | Desde la 7.10.0, por ejemplo `prod`. Todo se lee desde esta carpeta hacia abajo. Vacía: todo el repositorio. Ver [Una carpeta como raíz](#one-folder-as-the-root) |
| Repositorio | **Uri** | sí | El remoto, `https://...` o SSH (`git@git.example.com:team/forms.git`, `ssh://...`) |
| Credenciales | **Credencial** | no | Una credencial de [Conexiones > Credenciales](../credentials.html) con la contraseña o el token que usa git, con el usuario opcional; **Añadir credencial** crea una |
| Uso | **Uso** | no | Los tipos de uso, lo que contiene el repositorio: una casilla cada uno, bajo seis encabezados, consulta [Configuración en git](config-as-code.html#the-usage-types) |
| Programación del pull | **Activar el pull programado** | no | Hacer pull del repositorio según una programación |
| Programación del pull | **Programación del pull** | no | Cuándo hacer pull, como expresión cron; se muestra, y es obligatoria, una vez activado el pull programado |
| Programación del pull | **Hacer pull al iniciar la aplicación** | no | Clonar el repositorio, o hacer pull, cada vez que AnsibleForms se inicia |

Desde la 7.9.0 la propia página del repositorio tiene también **Habilitado**, al final de su pestaña **Detalles** y activado por defecto: consulta [Desactivar un repositorio](#turning-a-repository-off).

Renombrar un repositorio mueve su árbol de trabajo a la nueva carpeta y mueve también su programación de pull. Un repositorio de antes de la 7 que aún tiene su propio usuario lo indica en su pestaña **Credenciales**: elige una credencial para sustituirlo.

---

## Una carpeta como raíz

Desde la 7.10.0 un repositorio puede leer una de sus carpetas como si fuera el repositorio entero: su campo **Carpeta** (`path` en la semilla). Así, varias instancias pueden compartir un repositorio de configuración y una rama, cada una leyendo su propia carpeta. Por ejemplo, una instancia dev y una prod, cada una con su propio runner, sus credenciales, su proveedor de SSO, su etiqueta y sus programaciones:

```
dev/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the dev controller's URL
  sso/entraid.yaml                # controller_sso: the dev app registration
  labels/env.yaml                 # controller_labels: DEV
  schedules/                      # empty: dev runs no schedules
prod/
  forms/…
  roles/admin.yaml …
  credentials/controller.yaml     # controller_credentials: the prod controller's URL
  sso/entraid.yaml                # controller_sso: the prod app registration
  labels/env.yaml                 # controller_labels: PRODUCTION
  schedules/patching.yaml         # controller_schedules: the recurring jobs
```

El repositorio de la instancia de dev tiene la carpeta `dev`, el de la instancia de prod `prod`. Una promoción es entonces una simple pull request que copia un cambio de `dev/` a `prod/`, sin una rama por entorno. Con una carpeta:

| Qué | Cómo funciona |
|---|---|
| **Lectura** | Los formularios, playbooks, inventarios, workflows, roles, categorías, constantes y los objetos de cada tipo de uso se leen solo de la carpeta; los archivos de fuera se ignoran, así que dos carpetas pueden tener un objeto del mismo nombre |
| **Escritura** | Lo que la aplicación vuelve a escribir va a la carpeta: los guardados del diseñador, los objetos creados o editados en la aplicación y los archivos que muestran los [exploradores del diseñador](designer.html), todos relativos a ella |
| **Push** | Prepara y hace commit solo de la carpeta: la aplicación nunca hace commit de otra carpeta del repositorio |
| **Git** | El clone, el pull, el restablecimiento y el historial de un archivo siguen trabajando sobre el repositorio entero, cuyo árbol de trabajo sigue en `REPO_PATH/<name>` |
| **Carpeta ausente** | Un pull de una rama sin la carpeta falla, y lo dice en su salida; no se lee nada y los objetos que contiene quedan como estaban |
| **Cambiarla** | Vuelve a leer el repositorio desde la nueva carpeta, como un restablecimiento: un objeto que da la nueva carpeta se retoma, uno que le falta se desvincula y se conserva en la aplicación. Se rechaza mientras el repositorio tenga cambios sin enviar |

La carpeta es relativa al repositorio: `dev` o `envs/prod`, letras, dígitos, puntos, guiones y guiones bajos, sin `/` inicial, `..`, `//` ni carpetas ocultas. Una `/` final se quita. Como la **Uri** y la **Rama**, solo un admin la cambia.

La carpeta ya debe existir en la rama: la aplicación no la crea, así que haz antes su commit en git.

---

## Desactivar un repositorio

Desde la 7.9.0 un repositorio desactivado conserva sus ajustes y su árbol de trabajo, pero la aplicación ni hace pull de él ni lo lee. Desactívalo con **Desactivar** en el menú de su fila, al instante, o con el interruptor **Habilitado** al final de su pestaña **Detalles**, que escribe **Guardar**. Mientras está desactivado:

- no se hace pull de él: ni en su programación, ni al iniciar, ni con **Pull de todos**, y un **Pull**, **Push** o **Restablecer** suyo se rechaza, con el mensaje `The repository '<name>' is disabled`;
- no se lee nada de él: sus formularios, playbooks, inventarios, workflows, roles, categorías, constantes, entornos de ejecución y los objetos de sus tipos de uso se dejan fuera, como si no estuviera;
- no se guarda nada en él: se rechaza un guardado del diseñador o de un objeto que contiene, y lo dice.

Al volver a activarlo, se hace pull de él al instante en segundo plano, o se clona si nunca lo estuvo. Un repositorio añadido desactivado no se clona hasta que se activa.

---

## Quién puede cambiar un repositorio

El contenido de un repositorio pasa a ser lo que AnsibleForms carga y ejecuta, así que desde la 7.3.0 un usuario sin el rol `admin` ya no puede:

- añadir ni eliminar un repositorio;
- cambiar su **Uri**, su **Rama** ni, desde la 7.10.0, su **Carpeta**;
- marcar ni desmarcar ninguno de sus tipos de uso.

Sí puede cambiar su descripción, su programación de pull y su credencial, y hacer pull, push o reset. No puede elegir una credencial que use un runner, una conexión o un inicio de sesión; el rechazo la nombra, y no dice nada de lo que contiene.

---

## Declarar repositorios en la semilla de configuración

Los repositorios también se pueden declarar en la [semilla de configuración](../seed/), para que una instancia nueva los clone en su primer inicio.

```yaml
repositories:
  items:
    - name: forms
      description: Forms and configuration
      uri: https://git.example.com/team/forms.git
      branch: main
      credential: git-bot
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      rebase_on_start: true
      cron: "*/15 * * * *"
```

Los campos son los de la página, incluidos `credential` (una credencial de la semilla o de la aplicación), `path` (la **Carpeta**, desde la 7.10.0), `rebase_on_start` (**Hacer pull al iniciar la aplicación**) y `cron` (la programación del pull); `user` y `password` se siguen aceptando en lugar de una credencial. Un repositorio de la semilla es de solo lectura en la interfaz, y se vuelve a clonar al arrancar cuando falta su árbol de trabajo; consulta [Objetos gestionados](../seed/managed-objects.html).

Con una carpeta, la semilla es todo lo que una instancia guarda fuera del repositorio. La instancia prod del ejemplo de arriba declara:

```yaml
repositories:
  items:
    - name: casc
      uri: https://git.example.com/org/forms-config.git
      branch: main
      path: prod            # dev on the dev instance
      credential: git
      use_for_forms: true
      use_for_roles: true
      use_for_categories: true
      use_for_constants: true
      use_for_schedules: true
      use_for_credentials: true
      use_for_sso: true
      use_for_labels: true
      cron: "*/5 * * * *"
```

Un repositorio con `enabled: false` está desactivado, y la entrada `controller_repositories:` de un repositorio lo escribe cuando lo está. Cada tipo de uso es un indicador `use_for_<type>`, como `use_for_credentials`. Desde la 7.8.0 `use_for_config` es un alias obsoleto de `use_for_roles`, `use_for_categories` y `use_for_constants`, que aún se lee con un aviso y se elimina en 8.0.
