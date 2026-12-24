---
layout: default
title: "Registro de auditoría"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Cada entrada tiene su hora, el actor (un usuario, o la propia aplicación para sus tareas), la dirección IP del cliente, la acción, su objetivo y su resultado: `success`, `failure` o `denied`. La página filtra por actor, acción, resultado y, desde la 7.7.0, un año, mes o día, y **Descargar** guarda las entradas como archivo CSV. La pueden abrir los usuarios con la opción de rol `showSettings` o `showAuditLog`.

La dirección IP es la que ve AnsibleForms, que es la del proxy cuando funciona detrás de uno. Pon [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) al número o a las direcciones de tus proxies, y AnsibleForms registrará en su lugar la dirección del cliente que el proxy indica en `X-Forwarded-For`; consulta [Proxy inverso](../production/reverse-proxy.html).

---

## Conservarlo fuera de la instancia

Para conservar el registro de auditoría fuera de la instancia, para un SIEM, añade un servidor syslog que reciba las entradas de auditoría (consulta [Syslog](../production/logs.html#syslog)). Cada entrada se envía en cuanto ocurre, como una línea `audit {...}` con la entrada en JSON, sea cual sea el nivel del servidor. La copia de syslog no la elimina la [retención](../production/logs.html#retention), ni la sustituye una restauración de la base de datos.
