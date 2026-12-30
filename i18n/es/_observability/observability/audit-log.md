---
layout: default
title: "Registro de auditoría"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Registro de auditoría
{: .no_toc }

Quién cambió qué, y si estaba permitido
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Registro de auditoría

La página **Registro de auditoría** (en **Observabilidad > Registros**) guarda quién cambió qué, algo que los archivos de log no responden bien. Registra:

* cada cambio hecho a través de la API (`POST`, `PUT`, `PATCH`, `DELETE`), incluidos los intentos rechazados con 401 o 403
* los inicios de sesión, con el nombre de usuario que se intentó
* los eventos de la propia aplicación, como las copias nocturnas, las copias eliminadas, los trabajos purgados y las aplicaciones de la semilla de configuración

Cada entrada tiene su hora, el actor (un usuario, o la propia aplicación para sus tareas), la dirección IP del cliente, la acción, su objetivo y su resultado: `success`, `failure` o `denied`. La flecha de una fila muestra su objetivo y sus detalles tal como están guardados. Las entradas no se pueden cambiar ni eliminar desde la página. La pueden abrir los usuarios con la opción de rol `showSettings` o `showAuditLog`.

La dirección IP es la que ve AnsibleForms, que es la del proxy cuando funciona detrás de uno. Pon [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) al número o a las direcciones de tus proxies, y AnsibleForms registrará en su lugar la dirección del cliente que el proxy indica en `X-Forwarded-For`; consulta [Proxy inverso](../production/reverse-proxy.html).

---

## Leerlo

Desde la 7.14.0 la página muestra las entradas del [período](./#the-period) elegido junto al título, hoy al abrirse. Sus tarjetas comparan el período con el anterior:

| Tarjeta | Qué muestra |
|---|---|
| **Entradas** | Las entradas del período |
| **Usuarios** | De cuántos usuarios distintos son |
| **Error** | Las acciones que fallaron |
| **Denegado** | Las acciones que se rechazaron |

El gráfico muestra las entradas por resultado, y un clic en un día muestra solo ese día. Los días y las horas están en la zona horaria de tus [preferencias](../profile/preferences.html).

La búsqueda encuentra las entradas que tienen cada una de sus palabras en alguna de las columnas. Un clic en la cabecera de una columna ordena por ella, o filtra: **Hora** por un primer y un último día, que entonces sustituyen al período, y **Usuario**, **Acción** y **Resultado** por un valor.

**Columnas** oculta columnas, y **Exportar CSV** guarda todas las entradas que dejan la búsqueda y los filtros, no solo la página mostrada. Hasta la 7.13 los filtros estaban encima de la tabla, con un año, un mes y un día en lugar del período, y el botón se llamaba **Descargar**.

Un script obtiene el mismo archivo de `/api/v2/audit/download`, y los recuentos de las tarjetas y del gráfico, desde la 7.14.0, de `/api/v2/audit/summary`.

---

## Conservarlo fuera de la instancia

Para conservar el registro de auditoría fuera de la instancia, para un SIEM, añade un servidor syslog que reciba las entradas de auditoría (consulta [Syslog](../production/logs.html#syslog)). Cada entrada se envía en cuanto ocurre, como una línea `audit {...}` con la entrada en JSON, sea cual sea el nivel del servidor. La copia de syslog no la elimina la [retención](../production/logs.html#retention), ni la sustituye una restauración de la base de datos.
