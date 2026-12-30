---
layout: default
title: "Apariencia"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Apariencia
{: .no_toc }

Los valores predeterminados, el nombre, el logotipo, el icono del navegador, los enlaces de la cabecera y las etiquetas junto al logotipo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: dale a la instancia tu propio aspecto, en **Configuración > Apariencia**, con la opción de rol `showSettings`. La opción de rol `showAppearanceSettings` por sí sola también abre estas páginas, anuncios incluidos, sin el resto de la configuración.

Las páginas de este grupo son **Valores predeterminados**, **Marca**, **Enlaces**, **Etiquetas** y **Anuncios**; los anuncios tienen una página propia, [Anuncios](announcements.html). Desde la 7.12.0 **Marca** contiene el nombre, el logotipo y el icono en tres pestañas, **Nombre**, **Logo** e **Icono**; antes, cada uno tenía su propia página. Un valor predeterminado, nombre, enlace o etiqueta guardado se muestra al instante en todos los navegadores abiertos.

Estos ajustes también se pueden guardar en la [semilla de configuración](seed/) o en un repositorio, como [Configuración como código](repositories/config-as-code.html). Un campo que declara la semilla es de solo lectura en su página.

---

## Valores predeterminados

**Valores predeterminados** define cómo se ve la aplicación para un usuario que no ha elegido nada en sus [preferencias](profile/preferences.html); lo que elige el propio usuario siempre tiene prioridad:

| Campo | Opciones | Sin elección |
|---|---|---|
| **Tema predeterminado** | Seguir el navegador, Claro, Oscuro o Color, con uno de 12 colores para Color | Seguir el navegador (Claro hasta la 7.2) |
| **Idioma predeterminado** | Los idiomas de la aplicación, guardado en [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Inglés |
| **Vista de formularios predeterminada** | Mosaicos o Lista, para la página de formularios | Mosaicos |
| **Ancho predeterminado del menú** | De 16 a 32 rem, para los menús de la izquierda | 21 rem |
| **Zona horaria predeterminada** | UTC, la del navegador de cada usuario o cualquier zona por su nombre | UTC |
| **Formato de fecha predeterminado** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`, mostrado con la fecha de hoy | `YYYY-MM-DD` |

El idioma es una variable de entorno y se aplica sin reiniciar. Con [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) a `0`, la página lo muestra en solo lectura.

El ancho del menú es el de los menús de la izquierda de los usuarios que no fijaron el suyo, arrastrando su borde o en sus [preferencias](profile/preferences.html).

Desde la 7.11.0 la página está en las pestañas de las preferencias del perfil: primero **Tema**, y luego las demás en orden alfabético de su título en el idioma del usuario, en español **Disposición** (vista de formularios y ancho del menú), **Fecha y hora** (zona horaria y formato de fecha, con una vista previa de la hora actual) e **Idioma**. Su cuadro de búsqueda lista las coincidencias bajo el nombre de cada pestaña.

### Seguir el navegador

Desde la 7.3.0 **Seguir el navegador** muestra a cada usuario el tema claro u oscuro que pide su navegador, y cambia con él.

Es el valor predeterminado cuando no se elige ningún tema, así que una instalación nueva sigue al navegador. Al pasar el puntero por uno de los colores de **Color**, la aplicación se previsualiza en ese color; el tema que tenías vuelve cuando el puntero sale, y no se guarda nada hasta pulsar **Guardar**.

---

## Nombre

**Marca > Nombre** contiene el **Nombre de la aplicación**, mostrado en la pestaña del navegador y en la página de inicio de sesión. Vacío, la pestaña del navegador muestra `AnsibleForms` y la página de inicio de sesión no muestra ningún nombre.

---

## Logo

**Marca > Logo** sustituye el logotipo de AnsibleForms de la cabecera por tu propia imagen, mostrada en todos los temas:

| Regla | Valor |
|---|---|
| Tipos | PNG, JPEG, WEBP, GIF y SVG |
| Tamaño máximo | 900 KB |
| Tamaño en la cabecera | Como máximo 200 × 33 px, manteniendo sus proporciones |

Elige un archivo, mira su vista previa en **Nuevo logo** y luego pulsa **Subir**. **Logo actual** muestra el logotipo en uso y el tamaño con el que lo muestra la cabecera. **Eliminar logo personalizado** recupera el logotipo predeterminado, que sigue al tema.

---

## Icono

**Marca > Icono** sustituye el icono de AnsibleForms en la pestaña del navegador y en los marcadores:

| Regla | Valor |
|---|---|
| Tipos | PNG, ICO, SVG, WEBP, GIF y JPEG |
| Tamaño máximo | 256 KB |
| Mejor resultado | Una imagen cuadrada de al menos 64 × 64 px, o un SVG |

Elige un archivo, mira su vista previa en **Icono nuevo** y luego pulsa **Subir**; **Eliminar el icono personalizado** recupera el icono predeterminado.

---

## Enlaces

**Enlaces** define los enlaces de la cabecera, para todos los usuarios con sesión iniciada, en dos pestañas.

**Integrados** tiene el interruptor **Diseñador**, guardado en [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) y aplicado sin reiniciar. Desactivado, el diseñador desaparece para todos: su enlace, su página y su API.

Desde la 7.14.0 tiene también el interruptor **Observabilidad**, guardado en [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), activado por defecto y aplicado también sin reiniciar. Desactivado:

- Las [páginas de observabilidad](observability/) desaparecen para todos, también para los admins, y sus direcciones no se encuentran.
- El [registro de auditoría](observability/audit-log.html) y el [registro del servidor](production/logs.html) siguen para quienes pueden leerlos, y el enlace de la cabecera se llama **Registros**.
- No se añade nada al historial que guardan estas páginas. Lo que se guardó antes se elimina a los 90 días.
- La API sigue respondiendo a quienes tienen la opción de rol.

**Personalizados** contiene tus propios enlaces, como una wiki, un runbook o un portal de soporte. **Añadir enlace** añade una fila con estos campos:

| Campo | Significado |
|---|---|
| **Icono** | El icono delante de la etiqueta, elegido de una lista |
| **Etiqueta** | El texto del enlace, de 30 caracteres como máximo |
| **Dirección** | Un sitio (`https://…`) o una página de la aplicación (`/forms/all`) |
| **Nueva pestaña** | Abre el enlace en una pestaña nueva del navegador |

Los botones de una fila la mueven: **→** mete el enlace dentro del enlace de encima, que entonces se abre como un menú en la cabecera, **←** lo vuelve a sacar a la cabecera, y las flechas arriba y abajo lo mueven (un menú con los enlaces que contiene). Un menú no necesita dirección propia.

La cabecera contiene como máximo 5 de tus enlaces después de los integrados, y como máximo 10 dentro de cada menú.

---

## Etiquetas

Las etiquetas junto al logotipo indican qué instancia es esta, como PRODUCTION o EU.

### La lista de etiquetas

Desde la 7.3.0 **Configuración > Apariencia > Etiquetas** contiene varias etiquetas junto al logotipo de la cabecera, como PRODUCTION y EU:

| Columna | Significado |
|---|---|
| **Habilitado** | Si la etiqueta se muestra junto al logotipo y en la página de inicio de sesión |
| **Etiqueta** | Su texto, mostrado como la píldora de color que muestra la cabecera |

Las filas siguen el orden de la cabecera. Un clic en una fila, o **Editar** en su menú de fila, abre la página de la etiqueta; el menú de fila también tiene **Habilitar** o **Deshabilitar**, según corresponda, **Subir** y **Bajar** para cambiar el orden, y **Eliminar**.

La cabecera y la página de inicio de sesión muestran las etiquetas habilitadas en su orden. A partir de tres, un **+N** gris agrupa las demás en su tooltip, y un teléfono muestra la primera etiqueta y el **+N**. Una etiqueta guardada aparece al instante en todos los navegadores abiertos.

### Añadir una etiqueta

**Añadir etiqueta** abre un diálogo con los dos campos de la etiqueta, ambos obligatorios:

| Campo | Significado |
|---|---|
| **Etiqueta** | El texto de la etiqueta, como PRODUCTION, de 40 caracteres como máximo |
| **Color** | Azul, verde, ámbar, naranja, rojo o gris, como muestras redondas; rojo al principio |

Una vista previa muestra la cabecera con todas las etiquetas habilitadas y la nueva tal como se escribe. Una etiqueta nueva está habilitada y va después de las demás. Su página tiene una pestaña, **Detalles**, con los mismos campos, su **Orden** entre las etiquetas (la menor primero), el interruptor **Habilitado** y la vista previa, todo escrito por **Guardar**.

### La etiqueta de entorno de la 7.2

Hasta la 7.2, **Configuración > Apariencia > Entorno** definía una sola etiqueta junto al logotipo.

Con una sola etiqueta, PRODUCTION EU y PRODUCTION US se leen ambas como PRODUCTION cuando hay varias instancias abiertas a la vez. Desde la 7.3.0 la actualización convierte esa etiqueta en la primera de la lista, con su texto, su color y si se mostraba, y hasta la 7.13 la antigua dirección de **Entorno** abre la lista.

### Etiquetas en la semilla de configuración

Desde la 7.3.0 la [semilla de configuración](seed/) declara etiquetas en su sección `labels`, cada una con su texto y, opcionalmente, su color:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` es uno de `blue`, `green`, `amber`, `orange`, `red` o `grey`, y `position` las ordena, la más baja primero. Una etiqueta declarada en la semilla es de solo lectura en su página, como todo [objeto gestionado](seed/managed-objects.html).
