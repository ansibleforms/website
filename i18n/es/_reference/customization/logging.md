---
layout: default
title: "Registro"
parent: "Variables de entorno"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Registro
{: .no_toc }

Niveles de log, archivos, syslog y colores de la consola
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Cambia estas variables para ajustar cuánto se registra, adónde van los archivos de log o para mostrar las marcas de tiempo en tu propia zona horaria.

---

## Ejemplo

Registra más, en los archivos y en la consola, y escribe las marcas de tiempo del log en hora de Ámsterdam. En el `.env` del proyecto compose:

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Desde la 7.14.0 la consola sigue `LOG_LEVEL`, igual que los archivos. Hasta la 7.13 tenía un nivel propio, `LOG_CONSOLE_LEVEL`, que ya no se lee.

---

## Syslog

Los servidores syslog ya no se configuran aquí: añádelos en **Configuración > Conexiones > Syslog**, consulta [Logs](../production/logs.html#syslog). Las variables `LOG_SYSLOG_*` de abajo están obsoletas desde la 7. El primer arranque que encuentra `LOG_SYSLOG_HOST` definida las importa una vez como el servidor syslog `syslog`, que recibe el registro del servidor, y a partir de entonces las ignora.

---

## Variables

Todas las variables de este grupo, con su tipo, su valor predeterminado y su descripción:

{% include env_vars_table.html group="logging" %}
