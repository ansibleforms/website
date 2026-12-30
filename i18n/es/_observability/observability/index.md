---
layout: default
title: "Las páginas de observabilidad"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Las páginas de observabilidad
{: .no_toc }

Cómo va la instancia ahora, y qué ha ocurrido en ella
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Las páginas

Desde la 7.13.0, **Observabilidad** en la cabecera abre las páginas que muestran cómo va la instancia y qué ha ocurrido en ella. Allí no se configura nada: eso sigue en **Configuración**. Desde la 7.14.0 están en cinco grupos:

| Grupo | Página | Qué muestra |
|---|---|---|
| **Vista general** | [**Resumen**](summary.html) | Qué requiere atención, los trabajos de un período y el sistema de un vistazo |
| | [**Trabajos**](jobs.html) | Los trabajos programados, en ejecución y en espera ahora, y los que terminaron en un período |
| | [**Topología**](topology.html) | Los nodos controladores, los runners y los builders, y cómo está conectado cada uno |
| | [**Estado**](status.html) | La salud de la instancia y de los sistemas de los que depende |
| **Análisis** | [**Ejecuciones de formularios**](insights.html#form-runs) | Cuántas veces se ejecuta cada formulario, cuántas ejecuciones terminan bien y cuánto tardan |
| | [**Cambios en hosts**](insights.html#host-changes) | Qué cambiaron los trabajos en cada host |
| | [**Fallos en hosts**](insights.html#host-failures) | Qué falló en cada host, y por qué |
| | [**Aprobaciones**](insights.html#approvals) | Cómo terminó cada aprobación, quién la decidió y cuánto esperó su trabajo |
| **Recursos** | [**Cómputo**](resources.html#compute) | La CPU que usa el servidor |
| | [**Memoria**](resources.html#memory) | La memoria que usa el servidor |
| | [**Red**](resources.html#network) | Las peticiones HTTP que recibe y hace el servidor |
| | [**Almacenamiento**](resources.html#storage) | El espacio en disco, y el tamaño de cada carpeta persistente |
| **Conexiones** | [**Repositorios**](connections.html#repositories) | Los pulls y los pushes, y por qué fallaron algunos |
| | [**Runners**](connections.html#runners) | Si los runners dan abasto con los trabajos |
| | [**Builders**](connections.html#builders) | Lo mismo para los builders |
| | [**Notificaciones**](connections.html#notifications) | Las notificaciones enviadas, las que no se enviaron, y por qué |
| **Registros** | [**Registro de auditoría**](audit-log.html) | Quién cambió qué, y si estaba permitido |
| | [**Registro del servidor**](../production/logs.html#the-server-log-page) | El propio registro del servidor, para resolver problemas |

En la 7.13 había **Resumen**, **Topología**, **Recursos** (una sola página), **Estado** y los dos registros. Antes de la 7.13.0, **Estado**, **Registro de auditoría** y **Registro del servidor** estaban en **Configuración**.

---

## Quién las ve

Cada página necesita una [opción de rol](../repositories/role-options.html):

| Opción de rol | Qué abre |
|---|---|
| `showObservability` | Todas las páginas salvo los dos registros |
| `showAuditLog` | **Registro de auditoría** |
| `showLogs` | **Registro del servidor** |

`showSettings` las abre todas salvo **Registro del servidor**, que siempre necesita `showLogs`. Un usuario que no puede ver los trabajos de todos los usuarios (`showAllJobLogs`) solo ve sus propios trabajos, y los que esperan una aprobación que puede dar, en **Resumen**, **Trabajos**, las páginas de Análisis y **Notificaciones**.

---

## El período

Desde la 7.14.0 un desplegable junto al título elige los días que muestra una página. **Topología** y **Estado** no lo tienen, porque muestran cómo están las cosas ahora:

| Opción | Qué abarca |
|---|---|
| **Hoy** | Desde medianoche; una página se abre con ella |
| **Esta semana**, **La semana pasada** | Una semana empieza el lunes |
| **Este mes**, **El mes pasado** | Un mes natural |
| **Últimos 90 días** | Todos los días conservados, así que el número depende de cuánto se conservan los datos de esa página, 365 días como máximo |

Los días son los de la zona horaria de tus [preferencias](../profile/preferences.html). Solo **Registro del servidor** los cuenta en la zona horaria del log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Tarjetas, gráfico y tabla

Las páginas con un período se leen de la misma manera, salvo **Resumen** y **Trabajos**, que tienen un diseño propio:

* **Las tarjetas** contienen las cifras del período, comparadas con las del período anterior. Un período que no ha terminado se compara con la misma parte del anterior, así que esta semana hasta ahora con la semana pasada hasta el mismo momento. Un guion significa que el período anterior no se conserva completo.
* **El gráfico** tiene una barra para cada día, o para cada hora cuando el período es un solo día. Un clic en una barra limita a ella las tarjetas y la tabla. En **Cómputo**, **Memoria**, **Red**, **Runners** y **Builders**, un clic en un día muestra también sus horas, y **Todos los días** vuelve atrás.
* **Una fila** de las páginas de Análisis, **Repositorios** y **Notificaciones** también se puede pulsar: las tarjetas y el gráfico muestran entonces solo esa fila.
* Un segundo clic en la misma barra o fila, un clic fuera de ella o Escape vuelve a mostrar el período entero.
* **La búsqueda** mira en todas las columnas, y un clic en la cabecera de una columna abre su [menú](../jobs/#the-jobs-page), para ordenar y filtrar.
* **Columnas** oculta y muestra columnas, y **Exportar CSV** guarda las filas que dejan la búsqueda y los filtros.

Las páginas de Análisis y **Notificaciones** leen como máximo las últimas 1000 filas del período, y lo dicen cuando hay más: elige un período más corto para ver las demás. **Ejecuciones de formularios** no tiene ese límite.

---

## Cuánto se conservan los datos

Lo que muestran las páginas viene de sitios distintos, cada uno con su propio límite de antigüedad:

| Páginas | Se conservan |
|---|---|
| **Resumen**, **Trabajos**, **Ejecuciones de formularios**, **Cambios en hosts**, **Fallos en hosts** | Tanto como los trabajos: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 días por defecto |
| **Aprobaciones**, las páginas de Recursos, las páginas de Conexiones | 90 días, registrados desde la 7.14.0 |
| **Registro de auditoría** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 días por defecto |
| **Registro del servidor** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 días por defecto |

---

## Desactivarla

Desde la 7.14.0 el interruptor **Observabilidad** en **Configuración > Apariencia > Enlaces** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), activado por defecto) oculta las páginas para todos, también para los admins. Se aplica sin reiniciar.

Los dos registros siguen para quien puede leerlos, y el enlace de la cabecera se llama entonces **Registros**. Mientras está desactivado, no se añade nada al historial de las aprobaciones, los recursos y las conexiones. Lo que se registró antes se elimina igualmente a los 90 días.

---

## Para otras herramientas

Un sistema de monitorización, una herramienta de trazas o un SIEM recibe sus datos sin estas páginas:

| Página | Qué muestra |
|---|---|
| [Monitorización](../production/monitoring.html) | Sondas de salud y métricas de Prometheus |
| [Trazas](../production/tracing.html) | Una traza OpenTelemetry de cada trabajo |
| [Syslog](../production/logs.html#syslog) | El registro del servidor y las entradas de auditoría, enviados según se escriben |
