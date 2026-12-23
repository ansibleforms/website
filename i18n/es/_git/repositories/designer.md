---
layout: default
title: "Diseñador y push"
parent: "Repositorios git"
nav_order: 4
translated_from: 28b6311b981eaca9e46e8e4fc93ada3bb2d7a08a
---

# Diseñador y push
{: .no_toc }

Edita formularios en el diseñador y haz push de ellos al repositorio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Editar y hacer push desde el diseñador

Con un repositorio usado para formularios, el diseñador edita los archivos de su árbol de trabajo y los envía de vuelta al remoto.

| Botón | Qué hace |
|---|---|
| **Guardar (local)** | Escribe los formularios, las categorías y las constantes en los árboles de trabajo, sin hacer commit |
| **Guardar (repositorio)** | Hace commit y push de los cambios guardados; activo cuando hay cambios sin enviar |
| **Cargar (repositorio)** | Hace pull de los repositorios de formularios y recarga el diseñador, tras una confirmación si hay ediciones sin guardar |

Los formularios se quedan en su repositorio; los nuevos esperan, ya utilizables, en [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) hasta que haces push. Un formulario guardado en una subcarpeta conserva su ruta relativa: `team/deploy.yaml` se envía a `team/deploy.yaml` bajo la carpeta de formularios del repositorio. Un formulario nuevo cuya ruta ya existe allí no se sobrescribe; se queda en staging, así que cámbiale el nombre. Con varios repositorios de formularios, **Guardar (repositorio)** y **Cargar (repositorio)** preguntan cuál, por defecto el que contiene el archivo de configuración combinado de antes, y si no el primero; desde la 7.9.0 el push pregunta en el diálogo de [Enviar contenido local](#pushing-local-content), con **Push de todos** junto a **Push**.

Un push pasa por estos pasos, tanto desde el diseñador como desde **Push** en la página Repositorios:

1. Prepara (stage) todos los cambios, o solo los de la [carpeta](adding.html#one-folder-as-the-root) del repositorio cuando lee una.
2. Hace commit de ellos como `AnsibleForms`, con un mensaje que dice qué se envió y quién lo hizo.
3. Hace fetch, rebase sobre el remoto y push, con hasta cinco intentos.
4. Los ajustes y conexiones que el rebase trajo del remoto se leen en la aplicación, como después de un pull.

| Enviado desde | Mensaje del commit |
|---|---|
| Los formularios, o el **Push** propio de un repositorio de **Formularios** | `Forms sync by <user>` |
| Otra sección del diseñador | `Playbooks sync by <user>`, y lo mismo con `Vars files`, `Inventories`, `Workflows` o `Execution environments` |
| Un repositorio que solo contiene ajustes y conexiones | Los tipos que contiene, como `Credentials, runners sync by <user>` |

Un conflicto de rebase se aborta y se listan los archivos en conflicto; corrígelos en el remoto, o usa **Restablecer** en la página Repositorios.

Cuando un único repositorio de formularios se clona vacío, AnsibleForms copia la configuración base y los formularios en su árbol de trabajo, para que un push (**Guardar (repositorio)**, o **Push** en la página Repositorios) los publique. Hay más sobre el diseñador en [Diseñador y git](../gui/designer-and-git.html).

---

## Enviar contenido local

Desde la 7.9.0 el contenido que aún no está en ningún repositorio también tiene un **Push**, que pregunta adónde va, en el mismo diálogo en todas las secciones. El contenido local es un formulario en modo local (sin repositorio de formularios), las categorías o las constantes que ningún repositorio contiene, un playbook, un archivo de variables o un archivo de workflow de las carpetas locales, y un [inventario local](../designer/#local-inventories). Una vez guardado, su **Push**, titulado **Enviar a un repositorio**, se vuelve naranja. Abre un diálogo: los repositorios de la sección en una lista desplegable, y **Nuevo repositorio** en su propia línea debajo, que abre el diálogo **Nuevo** de los repositorios con el uso de la sección marcado y elige el nuevo cuando está clonado. **Push** mueve entonces el contenido al repositorio elegido y hace push:

| Sección | Qué hace Push |
|---|---|
| **Formularios** | Un repositorio de formularios nuevo toma los formularios locales en su primer clone; luego se hace commit y push del repositorio de formularios |
| **Categorías**, **Constantes** | Sus archivos locales pasan al repositorio, en los mismos archivos, y luego se hace push |
| **Playbooks**, **Archivos de variables** | Cada archivo local pasa a la misma ruta del repositorio, y luego se hace push |
| **Flujos de trabajo** | El archivo abierto pasa a la misma ruta del repositorio, y luego se hace push |
| **Inventarios** | Solo un repositorio nuevo: cada repositorio de inventarios es un inventario. Lleva el nombre del inventario, que pasa a él cuando está clonado, y se hace push al instante |

Un archivo conserva su ruta en el repositorio. Cuando el repositorio ya tiene un archivo en una ruta movida, el movimiento se rechaza y no se mueve nada.

**Nuevo repositorio** necesita acceso a **Configuración > Conexiones > Repositorios**; sin él, la lista ofrece los repositorios que hay, y sin ninguno el diálogo dice `No repository yet: an admin adds one in Settings > Repositories.` El contenido que ya está en un repositorio conserva su **Push** de un clic, que no pregunta nada.
