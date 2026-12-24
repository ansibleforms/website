---
layout: default
title: "Versiones"
parent: "Aviso legal"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versiones
{: .no_toc }

Añadir, habilitar, cambiar y eliminar una versión del aviso legal
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: cada versión guarda un texto tal como se aceptó, así que siempre puedes saber qué aceptó un usuario.

---

## La lista de versiones

Desde la 7.3.0 **Configuración > Acceso > Aviso legal** lista las versiones, la más reciente primero:

| Columna | Significado |
|---|---|
| **Habilitado** | Si es la versión que aceptan los usuarios; como mucho hay una habilitada |
| **Versión** | Su número, contando desde 1 |
| **Título** | El título de su diálogo |
| **Publicado por** | Quién la añadió |
| **Publicado** | Cuándo |
| **Aceptaciones** | Cuántos usuarios la aceptaron |

Un clic en una fila, o **Editar** en su menú, abre la [página de la versión](#a-versions-page). El menú también ofrece **Activar** o **Desactivar**, y **Eliminar**.

---

## Añadir una versión

**Añadir aviso** abre un diálogo para una versión nueva, con el número siguiente, que no queda habilitada hasta que la habilites:

| Campo | Significado |
|---|---|
| **Título** | El título del diálogo, como Condiciones de uso, de 200 caracteres como máximo |
| **Texto** | Lo que aceptan los usuarios, como mucho 20000 caracteres. Texto plano: se conservan los saltos de línea |
| **Casilla** | Lo que marcan los usuarios antes de poder aceptar, al principio "He leído y acepto estas condiciones.", de 200 caracteres como máximo |

Los tres son obligatorios. La versión habilitada hasta entonces sigue siendo la que aceptan los usuarios, así que puedes preparar un texto nuevo con antelación.

---

## La página de una versión

Desde la 7.3.0 cada versión tiene su propia página, con dos pestañas:

| Pestaña | Qué contiene |
|---|---|
| **Detalles** | El título, el texto, el texto de la casilla y el interruptor **Habilitado**, todo escrito por **Guardar** |
| **Aceptaciones** | Quién aceptó esta versión, consulta [Aceptaciones](acceptances.html) |

**Vista previa** muestra el diálogo tal como lo verán los usuarios, con tus cambios antes de guardarlos. El cuadro de búsqueda sobre las pestañas busca en ambas a la vez: los campos de **Detalles** y las filas de **Aceptaciones**.

---

## Habilitar una versión

**Activar** en el menú de una fila, o el interruptor **Habilitado** en la página de la versión, convierte esa versión en la que aceptan los usuarios y deshabilita las demás.

A los usuarios que ya aceptaron esa versión no se les vuelve a pedir, así que se puede habilitar de nuevo una versión anterior sin pedírselo a todos.

**Deshabilitar** en la versión habilitada desactiva el aviso legal hasta que se vuelva a habilitar una versión; las versiones y las aceptaciones se conservan.

---

## Cambiar el texto

**Guardar** sobre un título, un texto o un texto de la casilla modificados que los usuarios ya aceptaron pregunta **¿Volver a pedirlo a todos?**:

| Respuesta | Qué ocurre |
|---|---|
| **Pedirlo a todos de nuevo** | Se borran las aceptaciones de esta versión, y cada usuario vuelve a aceptarla |
| **Mantener como corrección** | El texto se reescribe, por ejemplo para corregir una errata, y las aceptaciones siguen contando: no se vuelve a pedir a nadie |

Una versión que nadie ha aceptado todavía se guarda sin preguntar.

Las dos respuestas sustituyen el texto que aceptaron los usuarios. Cuando necesites conservarlo, y quién lo aceptó, [añade una versión nueva](#adding-a-version) y habilita esa.

---

## Eliminar una versión

**Eliminar**, en el menú de la fila o en la página de la versión, borra la versión **y el registro de quién la aceptó**. Eliminar la versión habilitada desactiva el aviso legal.

Para dejar de pedirlo a los usuarios pero conservar el registro, deshabilita la versión.
