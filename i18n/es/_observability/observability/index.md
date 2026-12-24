---
layout: default
title: "Las páginas de observabilidad"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Las páginas de observabilidad
{: .no_toc }

Cómo va la instancia ahora, y qué ha ocurrido en ella
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las páginas

Desde la 7.13.0, **Observabilidad** en la cabecera abre las páginas que muestran cómo va la instancia y qué ha ocurrido en ella. Allí no se configura nada: eso sigue en **Configuración**. Cada página necesita una [opción de rol](../repositories/role-options.html):

| Página | Qué muestra | Opción de rol |
|---|---|---|
| [**Resumen**](summary.html) | Qué se ejecuta ahora, cómo ha ido el día y qué requiere atención | `showObservability` |
| [**Topología**](topology.html) | Los nodos controladores, los runners y los builders, y cómo está conectado cada uno | `showObservability` |
| [**Recursos**](resources.html) | La CPU, la memoria y el disco que usa el servidor | `showObservability` |
| [**Estado**](status.html) | La salud de la instancia y de los sistemas de los que depende | `showObservability` |
| [**Registro de auditoría**](audit-log.html) | Quién cambió qué, y si estaba permitido | `showAuditLog` |
| [**Registro del servidor**](../production/logs.html) | El propio registro del servidor, para resolver problemas | `showLogs` |

`showSettings` las abre todas salvo **Registro del servidor**, que siempre necesita `showLogs`. Antes de la 7.13.0, **Estado**, **Registro de auditoría** y **Registro del servidor** estaban en **Configuración**.

---

## Para otras herramientas

Un sistema de monitorización, una herramienta de trazas o un SIEM recibe sus datos sin estas páginas:

| Página | Qué muestra |
|---|---|
| [Monitorización](../production/monitoring.html) | Sondas de salud y métricas de Prometheus |
| [Trazas](../production/tracing.html) | Una traza OpenTelemetry de cada trabajo |
| [Syslog](../production/logs.html#syslog) | El registro del servidor y las entradas de auditoría, enviados según se escriben |
