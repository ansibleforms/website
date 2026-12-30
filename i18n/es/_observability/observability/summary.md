---
layout: default
title: "Resumen"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Resumen
{: .no_toc }

Qué requiere atención, los trabajos de un período y el sistema de un vistazo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qué requiere atención

Estas líneas aparecen arriba en la página, solo mientras hay algo que mirar. Un clic en una de ellas abre su página, y la × las cierra hasta que vuelves a abrir la página:

| Línea | Aparece cuando |
|---|---|
| **Jobs terminados hoy que requieren atención** | Un trabajo del período terminó con un aviso |
| **Runners esperando aprobación** | Un runner o un builder pidió unirse |
| **No conectados** | Un runner o un builder activado no está conectado |
| **Repositorio con un pull fallido** | El último pull de un repositorio falló |
| **Repositorio con un push fallido** | El último push de un repositorio falló |
| **Disco casi lleno** | El disco de la carpeta de datos está lleno al 85 % o más |
| **Comprobaciones con aviso** | Una comprobación de la página [Estado](status.html) está en ámbar; una en rojo tiene su propia línea |

---

## Los trabajos

Desde la 7.14.0 la página muestra el [período](./#the-period) elegido junto al título, hoy al abrirse. Sus tarjetas cuentan los trabajos programados, en ejecución, en pausa y pendientes de aprobación ahora, y los que terminaron bien y los que fallaron en el período. Un clic en una tarjeta abre su pestaña en la página [Trabajos](jobs.html). En la 7.13 la propia página listaba los trabajos de hoy.

Debajo de las tarjetas están las ejecuciones del período, como un gráfico según cómo terminaron, con su número, la tasa de éxito y las fallidas. Un clic en un día del gráfico muestra solo ese día, también en las tarjetas y en los últimos fallos. El título lleva a [Ejecuciones de formularios](insights.html#form-runs), para el mismo período.

---

## El sistema

Cuatro tarjetas muestran cómo va la instancia ahora, sea cual sea el período. Cada una abre su página:

| Tarjeta | Qué muestra |
|---|---|
| **Runners** | Cuántos están conectados de los que están activados, con los trabajos que ejecutan y los que esperan uno |
| **Cómputo** | La CPU en uso |
| **Memoria** | La memoria en uso |
| **Almacenamiento** | Cómo de lleno está el disco de la carpeta de datos |

---

## Los últimos fallos

Los últimos cinco trabajos que fallaron en el período, cada uno con el host en el que falló y el motivo. Un clic en uno abre el trabajo, y el título lleva a [Fallos en hosts](insights.html#host-failures).

---

## Cada cuánto se actualiza

La página lee los trabajos cada 30 segundos, y al momento cuando cambia un trabajo, un runner o un repositorio. El gráfico los sigue cada minuto como máximo. Las comprobaciones de la página **Estado** preguntan a otros sistemas, así que se ejecutan con menos frecuencia: al abrir la página, cada 5 minutos después, y con **Actualizar**.
