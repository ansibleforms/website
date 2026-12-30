---
layout: default
title: "Administración"
parent: "Recorrido por la interfaz"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 6ec9ee75ea74b068a3176a6ea90526f731feaf60
---

# Administración
{: .no_toc }

El menú Configuración: el sistema, su apariencia, el acceso y las conexiones, y las páginas de observabilidad
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## El menú Configuración

**Configuración** en la cabecera abre las páginas de administración, agrupadas en el menú de la izquierda en **Sistema**, **Apariencia**, **Acceso** y **Conexiones**. Cada entrada solo se muestra a un usuario con la opción de rol que necesita su página: `allowBackupOps` para **Copias de seguridad** y `showSettings` para todas las demás páginas. Desde la 7.3.0, tres opciones abren una parte de ellas sin el resto:

| Opción de rol | Abre |
|---|---|
| `showAppearanceSettings` | Las páginas de **Apariencia** |
| `showAccessSettings` | Las páginas de **Acceso**, salvo **LDAP**, **SSO** y **Credenciales**, desde la 7.13.0; solo se puede cambiar lo que no tiene más permisos que el propio usuario |
| `showConnectionsSettings` | Las páginas de **Conexiones**, salvo **Syslog** y **Trazas**, y **Credenciales** (en **Acceso** desde la 7.15.0), **SSH**, **Asistente de chat** y **MCP** (en **Sistema** desde la 7.14.0); los repositorios, los almacenes de secretos y las credenciales protegidas solo los puede cambiar un administrador |

Consulta [Roles](../repositories/role-options.html) para ver las opciones de rol.

---

## Listas y páginas de registro

Desde la 7.3.0, las listas de configuración y las páginas de cada registro comparten un mismo diseño, con sus controles en una fila propia bajo el título:

| Parte | Cómo funciona |
|---|---|
| Cuadro de búsqueda | El primero de esa fila en todas las páginas de configuración y de registro. Una palabra filtra todas las pestañas a la vez: los campos, filas o líneas que coinciden se muestran bajo el nombre de su pestaña |
| Tamaño de página | Una tabla muestra tantas filas como caben en la pantalla hasta que se elige un tamaño de página: 10, 20, 50 o 100 |
| Columnas | Todas las columnas con nombre se pueden ordenar, y una celda vacía muestra `–`. Desde la 7.1.0, arrastra la línea a la derecha del encabezado de una columna para cambiar su ancho; un doble clic le devuelve el suyo |
| Botón **Columnas** | Muestra u oculta columnas. **Guardar ajuste** conserva la elección con un nombre, en este navegador |
| **Exportar CSV** | Guarda las filas marcadas, o todas las que deja la búsqueda cuando no hay ninguna marcada, con todas sus columnas |
| Casillas | Las filas solo las tienen donde se puede hacer algo con las filas marcadas, y el menú de la fila (⋮) ofrece la misma acción |
| Menú de la fila | Etiquetas cortas, como **Editar** y **Eliminar**. Una lista con una columna **Activado** la tiene en primer lugar, y ofrece **Activar** o **Desactivar** en el menú de cada fila, según corresponda |

Las listas con una columna **Activado** son los proveedores de SSO, los directorios LDAP, los runners, las programaciones, los canales de notificación, los servidores syslog, los anuncios, las etiquetas y las versiones del aviso legal, y desde la 7.9.0 los repositorios, los registros, las credenciales, los almacenes de secretos, las bases de datos y los builders, y desde la 7.13.0 los colectores de trazas.

---

## Sistema

La propia instancia: su configuración, sus copias de seguridad y, desde la 7.14.0, su clave SSH, su asistente de chat y su servidor MCP.

| Página | Para qué sirve |
|---|---|
| **General** | Las variables de entorno del servidor, en pestañas, desde la 7.14.0 **Servidor**, **Base de datos**, **Carpetas**, **Retención**, **Copias de seguridad**, **Git**, **YTT** y **Registro**. Deja fuera las que cambia otra página (**Trabajos**, **Seguridad**, **MCP**, **Asistente de chat**, las [tareas del sistema](../jobs/system-tasks.html)) y las que solo define el entorno, como `OTEL_*`. Consulta [Variables de entorno](../customization/). |
| **Trabajos** | Desde la 7.14.0, cómo se ejecutan los trabajos y qué puede hacer un lanzamiento, en pestañas: **Lanzamiento**, **Salida**, **Límites**, **Subidas** y **AWX / Ascender**. Hasta la 7.13 estos ajustes estaban en **General**. Consulta [Funciones](../customization/features.html). |
| **Copias de seguridad** | Hacer, restaurar y eliminar copias de seguridad de la base de datos y las carpetas locales del Diseñador. Consulta [Copias de seguridad](../production/backups.html). |
| **SSH** | El par de claves con el que la aplicación se conecta a git, y los hosts conocidos. En **Conexiones** hasta la 7.13. Consulta [SSH](../repositories/authentication.html#ssh-with-the-generated-key). |
| **Seguridad** | Desde la 7.14.0, las reglas que protegen la instancia, en pestañas: **Inicio de sesión**, **Tokens**, **HTTPS**, **Cabeceras** y **Expresiones**. Hasta la 7.13 estos ajustes estaban en **General**. Consulta [Variables de seguridad](../customization/security.html). |
| **Asistente de chat** | El proveedor de IA del asistente de chat. En **Conexiones** hasta la 7.13. Consulta [Asistente de chat](../chat/). |
| **MCP** | El servidor MCP para agentes de IA. En **Conexiones** hasta la 7.13. Consulta [MCP](../mcp/). |

![Configuración > General](../assets/screenshots/settings.jpg)

### Copias de seguridad

La lista de copias de seguridad, nocturnas y manuales: **Crear copia de seguridad** hace una en ese momento, y el menú de una fila tiene **Abrir**, **Descargar**, **Restaurar** y **Eliminar**. Desde la 7.11.0 **Importar copia de seguridad** trae una copia descargada, de este host o de otro.

![Configuración > Copias de seguridad](../assets/screenshots/backups.jpg)

### Restaurar

**Restaurar** muestra lo que contiene la copia de seguridad y después la restaura; **Crear una nueva copia de seguridad antes de restaurar (recomendado)** está marcada por defecto.

![Restaurar una copia de seguridad](../assets/screenshots/restore.jpg)

---

## Apariencia

Cómo se ve la instancia para todos, y los mensajes que muestra.

| Página | Para qué sirve |
|---|---|
| **Valores predeterminados** | El tema, el idioma, la vista de formularios, la zona horaria, el formato de fecha y el ancho del menú de los usuarios que no han elegido ninguno. Consulta [Valores predeterminados](../appearance.html#defaults). |
| **Marca** | Desde la 7.12.0 una sola página con tres pestañas: el [nombre](../appearance.html#name) de la aplicación, el [logo](../appearance.html#logo) de la cabecera y el [icono](../appearance.html#icon) de la pestaña del navegador. |
| **Enlaces** | El enlace al Diseñador y, desde la 7.14.0, el de Observabilidad, y tus propios enlaces y menús en la cabecera. Consulta [Enlaces](../appearance.html#links). |
| **Etiquetas** | Etiquetas junto al logotipo, como PRODUCTION y EU. Consulta [Etiquetas](../appearance.html#labels). |
| **Anuncios** | Mensajes bajo la cabecera, cada uno desde su inicio hasta su fin. Consulta [Anuncios](../announcements.html). |

---

## Acceso

Quién puede iniciar sesión y qué puede hacer una vez dentro.

| Página | Para qué sirve |
|---|---|
| **Aviso legal** | Condiciones que cada usuario acepta una vez, y quién aceptó qué versión. Consulta [Aviso legal](../disclaimer.html). |
| **Usuarios** | Los usuarios locales, y los de LDAP y de inicio de sesión único. Consulta [Usuarios y grupos](../users-and-groups.html). |
| **Grupos** | Los grupos locales, y los de LDAP y de inicio de sesión único. Consulta [Usuarios y grupos](../users-and-groups/local-group.html). |
| **Roles** | Los roles: quién los tiene y qué permiten. Consulta [Roles](../repositories/roles.html). |
| **Delegaciones** | Quién aprueba por quién durante su ausencia, desde la 7.12.0. Consulta [Gestionar delegaciones](../profile/approvals/managing.html). |
| **LDAP** | Inicio de sesión con un directorio LDAP o Active Directory. Consulta [LDAP](../authentication/ldap.html). |
| **SSO** | Inicio de sesión único con proveedores de Entra ID u OpenID Connect. Consulta [Autenticación](../authentication/). |
| **Credenciales** | Las cuentas y los secretos que usan los formularios, los playbooks y las conexiones. En **Conexiones** hasta la 7.14. Consulta [Credenciales](../credentials.html). |

![Acceso > LDAP, el directorio principal](../assets/screenshots/ldap.jpg)

![Acceso > Credenciales, la pestaña Acceso de una credencial](../assets/screenshots/credentials.jpg)

---

## Conexiones

Los sistemas a los que accede AnsibleForms, y con qué inicia sesión en ellos.

| Página | Para qué sirve |
|---|---|
| **Repositorios** | Los repositorios git de los que vienen los formularios y los playbooks. Consulta [Repositorios git](../repositories/). |
| **Registros** | Los registros de contenedores a los que se envían los entornos de ejecución, desde la 7.9.0. Consulta [Registros](../registries.html). |
| **Almacenes de secretos** | HashiCorp Vault y CyberArk, de donde se pueden leer las credenciales. Consulta [Almacenes de secretos](../secret-stores/). |
| **Bases de datos** | Las bases de datos que consultan los formularios, cada una con su credencial. Consulta [Bases de datos](../databases.html). |
| **Runners** | Dónde se ejecutan los trabajos: runners de AnsibleForms para los playbooks, y AWX y similares para las plantillas. Consulta [runners](../runners.html). |
| **Builders** | Los builders que compilan las imágenes de los entornos de ejecución, desde la 7.9.0. Consulta [Builder de AnsibleForms](../rte/builder.html). La pestaña **Configuración** de cada builder define su **Máximo de compilaciones simultáneas**. |
| **Notificaciones** | Servidores SMTP, Slack, Microsoft Teams, Telegram y webhooks. Consulta [Canales de notificación](../notification-channels.html). |
| **Syslog** | Servidores syslog que reciben el registro del servidor, el registro de auditoría o ambos. Consulta [Syslog](../production/logs.html#syslog). |
| **Trazas** | Los colectores a los que se envía la traza de OpenTelemetry de cada job, desde la 7.13.0. Consulta [Trazas](../production/tracing.html). |

---

## Observabilidad

Cómo va la instancia y qué ha ocurrido en ella, en **Observabilidad** en la cabecera desde la 7.13.0. Las páginas de abajo son las de la 7.14.0; consulta [Las páginas de observabilidad](../observability/).

| Página | Qué muestra |
|---|---|
| [**Resumen**](../observability/summary.html) | Qué requiere atención, los trabajos de un período y el sistema de un vistazo |
| [**Trabajos**](../observability/jobs.html) | Los trabajos programados, en ejecución y en espera ahora, y los que terminaron en un período |
| [**Topología**](../observability/topology.html) | Los nodos controladores, los runners y los builders, y cómo está conectado cada uno |
| [**Estado**](../observability/status.html) | La salud de la instancia y de los sistemas de los que depende |
| [**Análisis**](../observability/insights.html) | **Ejecuciones de formularios**, **Cambios en hosts**, **Fallos en hosts** y **Aprobaciones**: el balance de los últimos días |
| [**Recursos**](../observability/resources.html) | **Cómputo**, **Memoria**, **Red** y **Almacenamiento**: lo que usa el servidor |
| [**Conexiones**](../observability/connections.html) | **Repositorios**, **Runners**, **Builders** y **Notificaciones**: si funcionan y dan abasto |
| [**Registro de auditoría**](../observability/audit-log.html) | Quién cambió qué, y si estaba permitido |
| [**Registro del servidor**](../production/logs.html) | El propio registro del servidor, para resolver problemas |

### Registro del servidor

Las líneas del log del período elegido junto al título, hoy al abrirse, con la más reciente primero y seguidas a medida que se escriben. Unas tarjetas y un gráfico cuentan los errores y las advertencias, y un clic en un día del gráfico muestra solo ese día. El cuadro de búsqueda encuentra un texto en las líneas, y **Exportar CSV** guarda las que encuentra. Consulta [La página del registro del servidor](../production/logs.html#the-server-log-page).

![Observabilidad > Registro del servidor](../assets/screenshots/logs.jpg)

---

## Documentación de la API

**Documentación de API** en el menú de ayuda (el signo de interrogación de la cabecera) enlaza a la interfaz Swagger de la API REST en `/api/v2/docs`. Consulta [API](../api/).

![Interfaz Swagger](../assets/screenshots/swagger.jpg)
