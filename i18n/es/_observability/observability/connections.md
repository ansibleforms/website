---
layout: default
title: "Conexiones"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Conexiones
{: .no_toc }

Si funcionan los repositorios, los runners, los builders y las notificaciones
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Desde la 7.14.0 las páginas de Conexiones muestran qué ha sido de los sistemas configurados en **Configuración > Conexiones**. El [período, el gráfico y la tabla](./#the-period) funcionan igual en todas ellas.

---

## Repositorios

Todos los pulls y pushes de los [repositorios](../repositories/). Un clone y un restablecimiento cuentan como pulls:

| Tarjeta | Qué muestra |
|---|---|
| **Pulls** | Los pulls, incluidos los que fallaron |
| **Pushes** | Los pushes, incluidos los que fallaron |
| **Fallidas** | Los pulls y los pushes que fallaron |
| **Tiempo medio** | Cuánto tardaron los que terminaron bien |

La tabla tiene una fila para cada uno: el repositorio, quién o qué lo inició, cuánto tardó, si terminó bien y, cuando falló, el error de git. Lo que inicia uno es un usuario, una programación, un workflow, el arranque del servidor o un cambio de los ajustes. Uno cuyo nodo se detuvo a medias aparece como **Interrumpido**.

Las tarjetas y el gráfico cuentan todos los pulls y pushes, y la tabla lista los últimos 1000. El historial empieza con la 7.14.0 y se conserva 90 días.

---

## Runners

Si los runners dan abasto, o necesitan más plazas:

| Tarjeta | Qué muestra |
|---|---|
| **En curso** | Los trabajos en ejecución sobre las plazas de todos los runners, los que esperan una plaza, y cuántos runners están conectados. Se marca como **Desconectado** cuando uno no lo está, y como **Lleno** cuando no queda ninguna plaza |
| **Máximo a la vez** | El mayor número de trabajos que se ejecutaron al mismo tiempo en el período, y la media |
| **Trabajos terminados** | Los trabajos que terminaron, y cuántos de ellos fallaron |
| **Tiempo con espera** | Cuánto tiempo hubo al menos un trabajo esperando una plaza |

El gráfico muestra los trabajos terminados según cómo terminaron. La tabla tiene una fila para cada hora y runner, con las mismas cifras y el tiempo que el runner estuvo desconectado.

Cuando los trabajos esperan a menudo, da más plazas a los runners o añade un runner. AWX, Jenkins y los demás productos externos tienen una cola propia que AnsibleForms no ve: todos sus trabajos cuentan como en ejecución.

El historial empieza con la 7.14.0 y se conserva 90 días. Los trabajos terminados se leen de los trabajos, así que los días anteriores también los muestran.

---

## Builders

La misma página para los [builders](../rte/builder.html), sobre las imágenes que construyen: las tarjetas, el gráfico, la tabla y el historial son los de **Runners**.

---

## Notificaciones

Las notificaciones que AnsibleForms envió por los [canales](../notification-channels.html), y las que no:

| Tarjeta | Qué muestra |
|---|---|
| **Notificaciones** | Todas, una por cada canal |
| **Tasa de éxito** | La parte que se envió, de las enviadas o fallidas |
| **Fallida** | Las que no se pudieron enviar |
| **Omitida** | Las que no se intentaron, como cuando el canal está desactivado o no hay servidor de correo |

La tabla tiene una fila para cada una: el canal y su tipo, de qué trataba, el formulario, los destinatarios de un correo, el resultado y el motivo. El número del trabajo abre el trabajo. El mensaje en sí no se guarda.

El historial empieza con la 7.14.0 y se conserva 90 días.
