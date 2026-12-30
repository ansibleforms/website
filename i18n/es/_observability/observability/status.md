---
layout: default
title: "Estado"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Estado
{: .no_toc }

La salud de la instancia y de los sistemas de los que depende
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Comprobaciones

La página **Estado**, en **Observabilidad > Vista general**, muestra a los usuarios con la opción de rol `showSettings` o `showObservability` cómo va la instancia. Solo lee, así que actualizarla nunca envía correo ni lanza un trabajo. Tiene dos pestañas, y el número de problemas aparece en la etiqueta de la pestaña **Comprobaciones**.

Cada comprobación está en verde (correcta), ámbar (requiere atención) o rojo (un problema), con sus detalles al desplegar la fila:

| Comprobación | Qué examina |
|-------|------------------|
| Conexión a la base de datos | La base de datos responde |
| Usuario de la base de datos | Ámbar cuando el usuario tiene permisos sobre todas las bases de datos, como `root`, en lugar de solo sobre `AnsibleForms.*` |
| Esquema de base de datos | Existen todas las tablas, columnas e índices de esta versión, y, si no, qué parche falló; en ámbar cuando solo falta un índice |
| Planificador | Un worker ejecuta las tareas del sistema, y ninguna ha dejado de programarse |
| Nodos | Los procesos registrados en la base de datos, en ámbar cuando ejecutan versiones distintas |
| Trabajos | Los trabajos en ejecución y los pendientes de aprobación, en ámbar cuando un trabajo lleva más de 24 horas en ejecución |
| Herramientas de copia de seguridad | El comando de volcado de [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) existe, y su versión |
| Última copia de seguridad | Ámbar cuando no hay ninguna o la más reciente tiene más de dos días, rojo cuando no tiene un volcado utilizable |
| Bloqueo del diseñador | Quién tiene el bloqueo del diseñador, en ámbar cuando lo tiene desde hace más de 8 horas |
| Repositorios | Rojo cuando un repositorio falló o no tiene copia de trabajo en disco |
| Seed de configuración | El archivo de la [semilla de configuración](../seed/) se puede leer y analizar, y su última recarga funcionó |
| Almacenes de secretos | Todos los almacenes de secretos responden, en ámbar cuando el token de un HashiCorp Vault caduca en 7 días o menos |
| Runners | Todos los runners responden y pueden ejecutar trabajos, en ámbar cuando no hay ninguno o no hay un runner de AnsibleForms predeterminado |
| Expresiones del servidor | Ámbar cuando [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) vale `legacy` |
| Secretos | Ámbar cuando `ENCRYPTION_SECRET` es el valor público predeterminado o `ACCESS_TOKEN_SECRET` no está definido |
| LDAP | Se puede llegar a los servidores de cada directorio LDAP activado, sin iniciar sesión en ellos. En ámbar cuando uno de varios no responde o un certificado TLS caduca en 14 días o menos, en rojo cuando ya ha caducado |
| Almacenamiento de trabajos | El tamaño de las tablas de trabajos, en ámbar por encima de 1 GB cuando no hay retención de trabajos definida |
| Carpetas con permiso de escritura | Se puede escribir en todas las carpetas configuradas |
| Espacio en disco | El disco que contiene las copias de seguridad, en ámbar desde el 85% de uso y en rojo desde el 95% |

Un repositorio, un almacén de secretos o un runner desactivado no se comprueba, desde la 7.13.0: los detalles de su fila lo nombran.

---

## Información

Datos de la instancia que no llevan veredicto, lo primero que se pide en una conversación de soporte: la versión de AnsibleForms, la URL base, la versión y el host de la base de datos, el origen de la configuración, la semilla de configuración, los ajustes de retención, los métodos de autenticación, el servidor del [canal de correo](../notification-channels.html) activo, el nivel y la ruta del log, el tiempo en marcha, la zona horaria, la versión de Node.js y la plataforma.

La página lee `/api/v2/health`, que requiere un usuario con sesión iniciada y `showSettings` o `showObservability`. Para un sistema de monitorización, usa las sondas y las métricas de [Monitorización](../production/monitoring.html).
