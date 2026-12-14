---
layout: default
title: Preferencias
parent: Tu perfil
nav_order: 2
translated_from: 326bcdc3498fc5efa73894ac1d75d9df83b5338d
---

# Preferencias
{: .no_toc }

Idioma, tema, fechas, ancho del menú y notificaciones de escritorio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las preferencias

La vista Preferencias cambia cómo ves AnsibleForms. Cada elección se guarda en el navegador donde la haces, así que otro navegador u ordenador empieza con los valores predeterminados.

| Ajuste | Opciones | También se cambia desde |
|---|---|---|
| Idioma | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (japonés), 简体中文 (chino simplificado) | la bandera de la cabecera |
| Tema | Seguir el navegador, Claro, Oscuro o Color (una cabecera del color que elijas) | el icono del sol de la cabecera |
| Vista de formularios | Mosaicos o Lista | el botón de la página Formularios |
| Ancho del menú | De 16 a 32 rem | arrastrando el borde de un menú |
| Zona horaria | UTC, la zona de este navegador o cualquier zona por su nombre | solo aquí |
| Formato de fecha | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY` | solo aquí |
| Notificaciones de escritorio | Activadas o desactivadas | solo aquí |

Desde 7.11.0 la vista está en pestañas, cada una con su propia dirección (`/profile/preferences/<tab>`): primero **Tema**, y luego las demás en orden alfabético de su título en tu idioma, en español **Disposición** (vista de formularios y ancho del menú, en `/profile/preferences/appearance`), **Fecha y hora** (zona horaria y formato de fecha), **Idioma** y **Notificaciones**. El cuadro de búsqueda de encima lista los ajustes que coinciden bajo el nombre de su pestaña. Una elección es un borrador hasta **Guardar**, y salir de la vista con un cambio sin guardar pide confirmación antes.

**Seguir el navegador** pasa a claro u oscuro como lo hace el navegador, y cambia con él. Es el tema predeterminado desde 7.3.0, salvo que tu administrador elija otro. Pasar el puntero sobre un color del tema **Color**, aquí o en el menú de temas de la cabecera, previsualiza la aplicación en ese color, y el tema anterior vuelve cuando el puntero sale de la paleta; no cambia nada hasta que haces clic.

---

## Los menús de la izquierda

Desde 7.11.0 los menús de la izquierda del Diseñador, de Configuración, de Trabajos y de tu perfil, y la lista de categorías de la página de formularios, se pueden redimensionar y ocultar.

Arrastra el borde derecho de un menú de la izquierda para dejarlo entre 16 y 32 rem de ancho, 21 rem por defecto: todos los menús de la izquierda toman el nuevo ancho. Un doble clic en el borde vuelve al ancho predeterminado.

El botón del menú, tres líneas antes del logotipo en la cabecera, oculta el menú de la izquierda y lo vuelve a mostrar. Al pasar el puntero, sus líneas se convierten en una flecha que apunta hacia donde un clic lleva el menú: a la izquierda mientras se ve, a la derecha mientras está oculto. El botón solo aparece en las páginas con menú a la izquierda, y desde el ancho de una tableta, ya que en un móvil el menú queda encima de la página.

El ancho, y si el menú está oculto, se guardan en este navegador como las demás preferencias.

---

## Notificaciones de escritorio

Desde 7.3.0 la pestaña **Notificaciones** activa las notificaciones de escritorio en este navegador, para los usuarios cuyo rol define `showJobs`.

El navegador pide su permiso la primera vez. Cuando bloquea las notificaciones del sitio, el interruptor se queda desactivado e indica cómo permitirlas, y un sitio en `http` sin cifrar no puede mostrarlas en absoluto. Una vez activadas, llega una notificación:

| Cuándo | Qué dice | Al hacer clic en ella |
|---|---|---|
| Termina un trabajo que has lanzado | El formulario y su resultado, como *Patch Linux servers: Correcto*, con el número de trabajo y la duración | Trae la pestaña al frente en ese trabajo |
| Un trabajo espera tu aprobación | El formulario, el número de trabajo y quién lo lanzó, con los botones **Aprobar** y **Rechazar** | Abre los trabajos que esperan aprobación |

Los botones **Aprobar** y **Rechazar** aparecen en Chrome y Edge; Firefox y Safari muestran la notificación sin ellos, igual que un sitio con un certificado autofirmado, porque los botones necesitan un service worker. Las notificaciones solo llegan mientras hay una pestaña de AnsibleForms abierta, aunque esté en segundo plano: no se envía nada cuando todas las pestañas están cerradas. Cada una se muestra una vez, por muchas pestañas que haya abiertas, y los pasos de un trabajo de varios pasos y el trabajo que estás mirando no generan notificaciones.

---

## Zona horaria

Las fechas y horas de todo AnsibleForms se muestran en la zona horaria que selecciones. Esto incluye las horas de inicio y fin de los trabajos, el registro de auditoría, la página de estado, las copias de seguridad, los trabajos guardados y la caducidad de un token de API. Cambiar la zona horaria actualiza todas las páginas al instante, sin recargar.

Hasta que elijas una, se aplica la zona horaria que tu administrador definió para todos (**Configuración > Apariencia > Valores predeterminados**, consulta [Apariencia](../appearance.html)), **UTC** salvo que se haya cambiado. **Este navegador** sigue la zona horaria de tu ordenador, y la lista contiene todas las zonas por su nombre, como `Europe/Madrid`. La tarjeta muestra la hora actual en la zona y el formato seleccionados.

---

## Formato de fecha

El formato de fecha define cómo se lee la parte de fecha de cada fecha, y cada opción se muestra con la fecha de hoy: `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`. Hasta que elijas uno, se aplica el formato de fecha predeterminado de tu administrador, `YYYY-MM-DD` salvo que se haya cambiado. Como las demás elecciones, se guarda en este navegador.

---

## Qué conserva las horas del servidor

Dos excepciones conservan las horas propias del servidor:

- **El log del servidor y la salida de los trabajos** son texto que contiene las horas que el servidor escribió en ellos.
- **Las horas que introduces**, como cuándo debe ejecutarse un trabajo planificado, y las programaciones cron, funcionan como antes.
