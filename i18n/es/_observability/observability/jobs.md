---
layout: default
title: "Trabajos"
nav_order: 3
translated_from: 0fb57a26d7ef6369f15e9ec3c8cefdf15a26e3cf
---

# Trabajos
{: .no_toc }

Los trabajos programados, en ejecución y en espera ahora, y los que terminaron en un período
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las tarjetas

Desde la 7.14.0 esta página muestra los trabajos del [período](./#the-period) elegido junto al título, hoy al abrirse. En la 7.13 estaban en la página [Resumen](summary.html). Cada tarjeta tiene un número y abre su pestaña:

| Tarjeta | Qué cuenta |
|---|---|
| **Jobs previstos para hoy** | Las ejecuciones programadas que aún quedan hoy, una por cada ejecución; solo para los usuarios que pueden ver las programaciones |
| **Jobs en ejecución** | Los trabajos en ejecución ahora |
| **Jobs en pausa** | Los trabajos en pausa ahora |
| **Jobs por aprobar** | Los trabajos que esperan una aprobación ahora |
| **Jobs correctos hoy** | Los trabajos que terminaron bien; **Jobs correctos** para un período más largo |
| **Jobs fallidos hoy** | Los trabajos que fallaron; **Jobs fallidos** para un período más largo |

Las cuatro primeras son sobre ahora, así que aparecen atenuadas con **La semana pasada** y **El mes pasado**. Un trabajo que terminó con un aviso no está en ninguna de las dos últimas: [Resumen](summary.html) lo cuenta entre lo que requiere atención.

---

## Las tablas

La página se abre en la primera pestaña que tiene algo. Un clic en una fila abre el trabajo, o la programación de una ejecución programada. La búsqueda mira en todas las tablas a la vez, y cada pestaña cuenta entonces las filas que encuentra.

Una tabla muestra tantas filas como caben en la ventana, con los trabajos más recientes primero. Todos los trabajos, con sus filtros y sus acciones, están en [**Trabajos**](../jobs/) en la cabecera. La página se actualiza cada 30 segundos, y al momento cuando cambia un trabajo; un período que ha terminado se lee una sola vez.
