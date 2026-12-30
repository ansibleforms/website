---
layout: default
title: "Ajustes de un runner"
parent: "Conectar un runner"
nav_order: 3
translated_from: 637e32d020f4fb10bb86eb864a669066e31d2ddb
---

# Los ajustes de un runner
{: .no_toc }

Sus pestañas, los ajustes de un runner AnsibleForms, y Probar conexión
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pestañas

La página de un runner muestra sus campos en pestañas, más lo que se ejecuta en él:

| Pestaña | Qué contiene |
|---|---|
| Detalles | El nombre, la descripción, el **Tipo** y la **Versión**, y luego los interruptores **Predeterminado** y **Activado**. Para un runner de AnsibleForms, también su **Modo**, el `RTE_MODE` con el que se ejecuta (consulta [Modos](../rte/modes.html)), y en un modo de socket su **Conexión** |
| Configuración | Solo para un runner de AnsibleForms: su **Imagen predeterminada**, su **Imagen** y sus ajustes (consulta [La pestaña Configuración](#the-settings-tab)) |
| Credenciales | La **Credencial** con la que inicia sesión, una credencial de Conexiones > Credenciales del tipo del runner, que contiene su token o su login y la dirección de su servidor. La de un runner AnsibleForms contiene su `RTE_TOKEN`, y su dirección salvo que sea saliente. **Proyecto** para Semaphore, Rundeck y Jenkins |
| Formularios | Los formularios que se ejecutan en él, y cómo: **Lo nombra** o **Como runner por defecto**. Una fila abre el formulario |
| Trabajos | Los últimos 100 trabajos que se ejecutaron en él, con su estado, inicio, final y duración. Una fila abre el trabajo |

Cada pestaña tiene su propia dirección, como `/settings/runners/<id>/rte` para Configuración, así que un enlace o un marcador la abre. Un runner sin esa pestaña se abre en Detalles.

**Nombre** es el nombre con el que el runner inicia sesión, su `RTE_NAME`. Tras cambiarlo aquí, pon `RTE_NAME` al nuevo nombre donde se ejecuta el runner y reinícialo, o un runner con `CONTROLLER_URL` pedirá unirse como uno nuevo con el nombre anterior. Cambia también el `runner:` de los formularios que lo nombran. Desde la 7.14.0 los trabajos que ejecutó siguen al nuevo nombre; hasta la 7.13 conservan el antiguo.

**Tipo** y **Modo** son de solo lectura: un runner conserva su tipo, y su modo es aquel con el que se unió. **Versión** es la versión de un runner de AnsibleForms, un guion hasta que se conecta; para otro producto, la versión que leyó su última prueba de conexión.

**Conexión** es una insignia, **Conectado** o **No conectado**. Al pasar el ratón, **Conectado** muestra el nodo del controlador que tiene su socket, la versión del runner y cuántos de sus trabajos se están ejecutando. **No conectado** significa que ningún nodo del controlador tiene un socket con él: comprueba que el runner se está ejecutando, su dirección o `CONTROLLER_URL`, y su token.

Los dos interruptores de la pestaña Detalles son campos como los demás, que escribe **Guardar**. **Predeterminado** convierte el runner en el predeterminado de su tipo; se desactiva haciendo predeterminado a otro runner. **Activado** activa o desactiva el runner: desactivado, no le llega ningún trabajo, tampoco como predeterminado de su tipo (consulta [Predeterminado y Activado](list.html#default-and-enabled)).

Un runner que pidió unirse se abre con un recuadro amarillo, **Este runner ha pedido unirse**, con su huella y lo que dijo de sí mismo, y **Aprobar** y **Rechazar** (consulta [Aprobar un runner](list.html#approving-a-runner)). Un runner de la [semilla de configuración](../seed/) lo indica en la parte superior de su página, y es de solo lectura. Sin el rol **admin**, la página de cualquier runner es de solo lectura.

---

## La pestaña Configuración

La pestaña Configuración gestiona un runner de AnsibleForms desde el controlador, sin editar su entorno allí donde se ejecuta.

**Configuración.** Un runner en modo saliente o entrante tiene cuatro ajustes, todos vacíos por defecto:

| Ajuste | Equivale a | Qué hace |
|---|---|---|
| Máximo de trabajos simultáneos | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | Cuántos playbooks ejecuta a la vez, `10` por defecto y `10000` como máximo; `0` no pone límite |
| Caché de archivos | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | Cuánto de los archivos de los trabajos que le envió el controlador conserva, en MB, `1024` por defecto y `1048576` como máximo; `0` no conserva ninguno |
| Tiempo de espera al parar | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | Cuánto espera un [runner de Node](../rte/run.html) que se detiene a sus playbooks en ejecución, `25` segundos por defecto y `86400` como máximo. El runner de AnsibleForms no lo usa: los contenedores de sus trabajos siguen mientras se reinicia |
| Archivos de trabajo | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transferencia**: el controlador envía los archivos de un trabajo con el trabajo. **Local**: se ejecuta desde sus propias carpetas montadas |

**Qué valor prevalece.** Un valor en la página prevalece sobre la misma variable definida en el runner. Un campo vacío usa la variable propia del runner, o si no el valor predeterminado. Bajo cada campo la página indica cuál: **Sustituye a RTE_MAX_JOBS definida en el runner (3)**, o **Vacío: el runner usa su propia RTE_MAX_JOBS, 3**; el marcador de posición muestra el valor que representa un campo vacío.

**Cómo llegan al runner.** Los ajustes se guardan con el runner en la base de datos del controlador. El controlador los envía por el socket del runner cuando se conecta y cada vez que se guardan, y el runner los aplica al momento: una caché más pequeña se recorta, un nuevo límite cuenta a partir del siguiente trabajo. El runner los guarda solo en memoria y no escribe ningún archivo: tras un reinicio los vuelve a recibir al conectarse, antes de su primer trabajo.

Un runner de Node en modo base de datos (obsoleto) no tiene socket: lee estos ajustes de sus propias variables, y la pestaña lo indica.

**Imagen predeterminada.** Desde la 7.9.0 un [runner](../rte/runner/) conectado, que ejecuta cada trabajo en un contenedor propio, tiene una **Imagen predeterminada** en esta pestaña: la imagen en la que se ejecutan sus trabajos cuando su formulario no nombra ninguna. Ofrece `rte-full`, `rte-core` y los entornos de ejecución del diseñador con una compilación correcta. Con **Su propia imagen (RTE_IMAGE)**, los trabajos se ejecutan en el `RTE_IMAGE` del runner. Un formulario nombra la suya con `executionEnvironment` (consulta [Su entorno de ejecución](../forms/ansible.html#its-execution-environment)). Un runner de Node ejecuta cada trabajo en su propia imagen, así que su pestaña no tiene ese campo.

**Imagen.** La imagen elegida al añadir el runner en la interfaz, para arrancar con ella su contenedor, con un botón para copiarla. Es una nota: lo que ejecuta el runner se cambia allí donde se ejecuta.

---

## Probar conexión

Los botones de arriba a la derecha actúan sobre el runner tal como está guardado. Junto a **Guardar** están **Probar conexión** y **Eliminar**, y en la pestaña Credenciales **Añadir credencial**, que crea una credencial del tipo del runner y la selecciona. Un token o una contraseña no se vuelven a mostrar una vez guardados: cámbialos en la credencial.

**Probar conexión** comprueba que el runner responde y acepta su token o su login, y lo indica en un mensaje: **La conexión con el runner es correcta**, o por qué ha fallado. Para un runner de AnsibleForms el mensaje añade su versión y el nodo del controlador que tiene su socket, y para un runner de Node su versión de ansible-core. No ejecuta ningún trabajo. Para un runner de AnsibleForms comprueba también el contrato que habla el runner (consulta [El contrato](../rte/images.html#the-contract)):

| Modo | Qué lee la prueba | Cuándo falla |
|---|---|---|
| Saliente o Entrante | Quién tiene su socket, según lo registra cada nodo del controlador, y lo que dijo el runner al conectarse. No llama a nada | Ningún nodo del controlador tiene un socket con él: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, o para uno entrante, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. O el runner habla un contrato distinto de 3 |
| Base de datos (obsoleto) | El `/rte/v1/health` del runner, llamado con su token | El runner no responde en su dirección, rechaza el token, o habla un contrato distinto de 2 |

Desde la 7.14.0 la prueba también falla para un runner que está conectado pero no puede usar su motor (Docker, Podman o Kubernetes), por ejemplo con un `ENGINE_SOCKET_GID` equivocado, y da el motivo: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. La página **Estado** dice entonces **cannot run jobs** para él. El propio runner debe ser de la 7.14.0 o posterior: uno más antiguo no lo dice, y su prueba sale bien.

La insignia **Conexión** de la pestaña Detalles muestra el estado del socket sin necesidad de una prueba: un runner que no puede usar su motor aparece allí como **Conectado**.
