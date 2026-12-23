---
layout: default
title: "Anuncios"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Anuncios
{: .no_toc }

Mensajes bajo la cabecera para todos, como una ventana de mantenimiento, cada uno desde su inicio hasta su fin
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: informa a todos los usuarios de una ventana de mantenimiento o de un incidente, en **Configuración > Apariencia > Anuncios**.

La página necesita la opción de rol `showSettings` o `showAppearanceSettings`. Desde la 7.3.0 es una sola lista, y cada anuncio tiene su propia página y su interruptor Habilitado.

---

## Dónde se muestran

Los anuncios se muestran como una línea bajo la cabecera de cada página, para todos los usuarios que han iniciado sesión, cada uno con el color de su tipo.

Se pueden mostrar varios habilitados a la vez, el más reciente primero. La página de inicio de sesión y un formulario incrustado en otro sitio no muestran ninguno.

Cada uno tiene un botón de cierre. Un anuncio cerrado sigue cerrado en esa pestaña del navegador hasta que se cierra la pestaña, o hasta que cambia su mensaje o su fecha de fin. Un anuncio guardado llega a la vez a todos los navegadores abiertos; uno que alcanza su fecha de inicio o de fin se muestra u oculta en ellos en menos de un minuto.

---

## Añadir uno

**Añadir anuncio** abre un asistente de dos pasos. **Mensaje** pregunta qué dice:

| Campo | Significado |
|---|---|
| **Mensaje** | El texto, como máximo 500 caracteres. Obligatorio. |
| **Tipo** | Su color y su icono: azul para Información (el predeterminado), ámbar para Advertencia, rojo para Peligro |

**Cuándo** pregunta cuándo se muestra:

| Campo | Significado |
|---|---|
| **Fecha de inicio** | Se muestra a partir de este momento. Déjala vacía para mostrarlo de inmediato. |
| **Fecha de fin** | En este momento se oculta y se elimina. Déjala vacía para mantenerlo hasta que lo elimines. |

La fecha de fin debe ser posterior a la fecha de inicio y estar en el futuro.

---

## La lista

**Configuración > Apariencia > Anuncios** lista todos los anuncios que no han terminado, con estas columnas:

| Columna | Significado |
|---|---|
| **Habilitado** | Si se muestra bajo la cabecera desde su inicio hasta su fin (desde la 7.3.0) |
| **Mensaje** | El texto bajo la cabecera |
| **Tipo** | Información, Advertencia o Peligro |
| **Fecha de inicio** | Cuándo empieza a mostrarse; `–` cuando se muestra de inmediato |
| **Fecha de fin** | Cuándo termina; `–` cuando se muestra hasta que se elimine |
| **Creado por** | Quién lo añadió |

Un clic en una fila, o **Editar** en el menú de su fila, abre la página del anuncio. El menú también tiene **Habilitar** o **Deshabilitar**, y **Eliminar**.

Cuando pasa su fecha de fin, un anuncio se elimina: la lista solo conserva los que están por venir y los que se están mostrando.

---

## La página de un anuncio

Desde la 7.3.0, cada anuncio se abre en su propia página, en `/settings/announcements/<id>`, con una pestaña, **Detalles**.

Contiene el mensaje, el tipo, las fechas de inicio y de fin y el interruptor **Habilitado**, todo escrito por **Guardar**. **Eliminar** borra el anuncio. El título de la página lo nombra por los primeros caracteres de su mensaje.

---

## Activar o desactivar un anuncio

Desde la 7.3.0, cada anuncio se activa o desactiva por separado, con su interruptor **Habilitado**.

Un anuncio nuevo está habilitado. **Deshabilitar** en el menú de su fila lo oculta al instante bajo la cabecera y lo mantiene en la lista, y **Habilitar** lo vuelve a mostrar desde su fecha de inicio hasta su fecha de fin. El interruptor **Habilitado** de su página hace lo mismo una vez guardado con **Guardar**.

---

## Anuncios como código

Desde la 7.8.0 la [semilla de configuración](seed/) puede declarar anuncios en su sección `announcements`, y un repositorio puede guardarlos para la [Configuración como código](repositories/config-as-code.html).

Ahí un anuncio tiene además un nombre, por el que se le busca. Consulta [Etiquetas y anuncios](repositories/config-types.html#labels-and-announcements) para el formato. Uno declarado en la semilla se puede seguir editando en la aplicación, y la siguiente aplicación de la semilla vuelve a escribir sus valores donde difieran.

---

## El interruptor Mostrar anuncios de la 7.2

Hasta la 7.2, una pestaña **General** tenía un interruptor **Mostrar anuncios** que los activaba o desactivaba todos a la vez.

Desde la 7.3.0 ese interruptor ya no existe. Si estaba desactivado, la actualización deshabilita todos los anuncios, para que ninguno empiece a mostrarse: vuelve a habilitar los que quieras.
