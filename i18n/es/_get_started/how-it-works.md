---
layout: default
title: "Cómo funciona"
nav_order: 2
translated_from: a6e5f98f580df3cff4f16e468d38a62cdee2af6a
---

# Cómo funciona
{: .no_toc }

Las partes de una instalación, qué ocurre en un lanzamiento y dónde se guardan los datos
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Arquitectura

El controlador es un servidor Node.js que sirve la aplicación web y una API REST, respaldado por una base de datos MySQL. Lee los formularios de archivos YAML y no ejecuta nada por sí mismo: entrega cada trabajo a un [runner](runners.html). Un playbook va a un [runner de AnsibleForms](rte/runner/), que ejecuta `ansible-playbook` en un contenedor propio para cada trabajo, a partir de la imagen de un [entorno de ejecución](runtime-environments.html), y una plantilla o un job va a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">Arquitectura de AnsibleForms</title>
<desc id="afd-desc">El navegador y un cliente MCP opcional se comunican con el controlador. El controlador guarda sus datos en MySQL y en la carpeta persistente, y se conecta a fuentes de datos, almacenes de secretos, repositorios git, proveedores de inicio de sesión, canales de notificación, servidores syslog, colectores de trazas y un proveedor de modelos opcional. Entrega cada trabajo a un runner: un playbook a uno de uno o varios runners de AnsibleForms, cada uno a través de un WebSocket, que ejecutan ansible-playbook en un contenedor por trabajo y devuelven la salida, el contenedor a partir de la imagen de un entorno de ejecución, y una plantilla o un job a AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins. Un builder de AnsibleForms opcional, que recibe sus compilaciones del controlador, construye las imágenes de los entornos de ejecución.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Navegador</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">formularios, trabajos, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">Cliente MCP</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">opcional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controlador</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Aplicación web y API REST</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Formularios, expresiones</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, programaciones</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">Servidor MCP (opcional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Fuentes de datos</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">bases de datos, APIs, archivos</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Almacenes de secretos</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Repositorios git</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">formularios, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Proveedores de login</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notificaciones</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">correo, Slack, Teams, etc.</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, colectores OTel</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">log, auditoría, trazas</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Proveedor de modelos</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">opcional, asistente de chat</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Carpeta persistente</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">formularios, playbooks, roles</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">trabajos, ajustes, auditoría</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">Runner AnsibleForms</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">uno o varios</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Contenedor</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">de una imagen EE</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">un contenedor por trabajo</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">trabajos, salida</text>
<text class="afd-s" x="448" y="364">playbooks por un WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">Builder AnsibleForms</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">opcional, imágenes EE</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

Cada componente del diagrama tiene su propio papel:

| Componente | Papel |
|---|---|
| **Navegador** | La aplicación web Vue: los formularios, el [Diseñador](gui/designer-and-git.html), el historial de trabajos y la configuración |
| **Controlador** | Evalúa los formularios, registra los trabajos, ejecuta los workflows y las programaciones, entrega cada trabajo a su runner y lo sigue, y sirve la [API REST](api/) |
| **Runners** | Dónde se ejecutan los trabajos, añadidos en **Conexiones > Runners**: un formulario nombra uno con `runner: <name>`, o usa el runner predeterminado de su tipo (consulta [runners](runners.html)) |
| **Runner AnsibleForms** | Uno o varios [runners de AnsibleForms](rte/runner/): cada uno ejecuta los [formularios de Ansible](forms/ansible.html) en un contenedor por trabajo, a partir de la imagen de un [entorno de ejecución](runtime-environments.html) con sus librerías de python y sus colecciones, y envía la salida y el estado final al controlador a través de un WebSocket, sin credenciales de base de datos (consulta [Cómo se ejecuta un trabajo](run/)) |
| **Builder de AnsibleForms** | Opcional: uno o varios [builders](rte/builder.html), cada uno construye los [entornos de ejecución](runtime-environments.html) definidos en el Diseñador y sube sus imágenes a un [registro](registries.html), del que las descargan los runners |
| **AWX** | Opcional, un runner: un [formulario de AWX](forms/awx.html) lanza en él una plantilla de job o de workflow, y el controlador sigue su salida |
| **AAP** | Opcional, un runner: lo mismo que AWX, para Red Hat Ansible Automation Platform |
| **Ascender** | Opcional, un runner: lo mismo que AWX, para Ascender |
| **Semaphore** | Opcional, un runner: un [formulario de Semaphore](forms/semaphore.html) lanza en él una plantilla, y el controlador sigue su salida |
| **Rundeck** | Opcional, un runner: un [formulario de Rundeck](forms/rundeck.html) lanza en él un job, y el controlador sigue su salida |
| **Jenkins** | Opcional, un runner: un [formulario de Jenkins](forms/jenkins.html) ejecuta el build de un job en él, y el controlador sigue su salida |
| **MySQL / MariaDB** | Contiene los trabajos y su salida, el registro de auditoría, y los usuarios, las credenciales y los ajustes con los que funciona el controlador; solo el controlador lee y escribe en ella |
| **Carpeta persistente** | Contiene los archivos que no contiene ningún repositorio, como los formularios, los playbooks y los roles, junto con los clones de los repositorios, los logs y las copias de seguridad |
| **Fuentes de datos** | Rellenan los campos: [consultas a bases de datos](formfields/enum.html), [APIs REST](expressions/rest-apis.html), archivos y [otras funciones](expressions/remote.html) |
| **Almacenes de secretos** | Proporcionan el usuario y la contraseña de una credencial en el momento de usarla, consulta [Almacenes de secretos](secret-stores/) |
| **Repositorios git** | Guardan los formularios, los playbooks y los workflows, y desde la 7.8.0 también los usuarios, las credenciales, los runners y los ajustes, como archivos YAML bajo control de versiones (consulta [Configuración en git](repositories/config-as-code.html)) |
| **Proveedores de inicio de sesión** | Inician la sesión de los usuarios: [LDAP, Entra ID y OIDC](authentication/), además de los usuarios locales |
| **Canales de notificación** | Llevan las [notificaciones](notifications/jobs.html) y las solicitudes de aprobación: [correo, Slack, Microsoft Teams, Telegram o un webhook](notification-channels.html) |
| **Servidores syslog** | Reciben el log y el registro de auditoría a medida que se escriben, consulta [Syslog](production/logs.html#syslog) |
| **Colectores de trazas** | Opcionales, desde la 7.13.0: reciben una traza de OpenTelemetry de cada trabajo, consulta [Trazas](production/tracing.html) |
| **Cliente MCP, chat** | Opcionales, ambos desactivados por defecto: el [servidor MCP](mcp/) y el [asistente de chat](chat/), que necesita un proveedor de modelos |

Por defecto, un contenedor ejecuta el controlador, con la aplicación web y el trabajo en segundo plano, junto a un runner de AnsibleForms. Para varios nodos de la aplicación detrás de un balanceador de carga y un worker que ejecuta el trabajo en segundo plano, consulta [Escalado](production/scaling.html), y para más runners, [Varios runners](rte/several.html).

### Construido con

Cada parte se basa en estos componentes:

| Parte | Tecnología |
|---|---|
| **Controlador** | Node.js y Express |
| **Base de datos** | MySQL o MariaDB |
| **Interfaz web** | Vue 3, con Bootstrap 5 y Font Awesome |
| **Runner AnsibleForms** | Go, que ejecuta cada trabajo con Docker, Podman o Kubernetes |
| **Builder de AnsibleForms** | Go, que construye las imágenes con BuildKit |

---

## Qué ocurre al lanzar un formulario

Un lanzamiento pasa por los mismos pasos tanto si viene del navegador como de la [API REST](api/jobs.html):

1. **Carga** : el controlador lee los formularios de sus archivos, envía solo los que permiten los [roles](repositories/roles.html) del usuario, y evalúa las expresiones del servidor
2. **Envío** : el navegador convierte los valores de los campos en extravars y las envía con `POST /api/v2/job`
3. **Comprobación** : el controlador vuelve a cargar el formulario para los roles del usuario y, con la [validación del lanzamiento](launch-validation/) activada, comprueba los valores
4. **Registro** : el trabajo se guarda con el estado `running`, y lo que AnsibleForms le dice al playbook sobre el trabajo (su id, el formulario, el usuario, la versión) se añade a las extravars como `__ansibleforms__`
5. **Aprobación** : un formulario con un punto de [`approval`](forms/approval.html) espera hasta que un aprobador acepta el trabajo
6. **Credenciales** : para un playbook, el controlador (nunca el runner) lee las credenciales del formulario de la base de datos o de un [almacén de secretos](secret-stores/)
7. **Ejecución** : el trabajo va a su runner, el que el formulario nombra con `runner:` o el predeterminado de su tipo. Para un playbook, el controlador envía el trabajo a su runner de AnsibleForms por el WebSocket del runner, con sus credenciales selladas para él, y el runner ejecuta `ansible-playbook` en un contenedor nuevo (consulta [Cómo se ejecuta un trabajo](run/)), y AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins ejecuta una plantilla o un job. Un [workflow](workflows/) ejecuta sus nodos, cada uno como un trabajo propio en su propio runner
8. **Seguimiento** : el controlador guarda la salida en la base de datos a medida que llega, enviada por el runner a través de su socket en el caso de un playbook, o leída de los demás runners. Desde la 7.12.0, con [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) activado (está desactivado por defecto), AWX, AAP y Ascender envían cada cambio por su websocket en lugar de que se les consulte periódicamente. La página del formulario vuelve a leer el trabajo cada dos segundos, y la página Trabajos lo sigue en directo a medida que el controlador anuncia cada cambio
9. **Fin** : el trabajo recibe su estado final, y sus [`notifications`](notifications/jobs.html) se envían por correo y a sus [canales de notificación](notification-channels.html) cuando el formulario las pide

---

## Dónde se guardan las cosas

Algunas cosas se guardan solo en archivos y otras solo en la base de datos MySQL. Los usuarios, las conexiones, las programaciones y la mayoría de los ajustes están en la base de datos, y también se pueden guardar en git:

| Qué | En archivos | En la base de datos MySQL |
|---|---|---|
| Formularios, playbooks, workflows, inventarios, archivos de variables, roles, categorías y constantes | Siempre: en un [repositorio git](repositories/), o en la carpeta persistente | No |
| [Entornos de ejecución](rte/designer.html) definidos en el Diseñador | Siempre: en un repositorio git | No |
| Usuarios, grupos, credenciales, almacenes de secretos, bases de datos, runners, programaciones, canales de notificación, inicios de sesión y apariencia | Cuando un repositorio git se [usa para ellos](repositories/config-as-code.html), desde la 7.8.0 | Siempre: la copia con la que funciona el controlador |
| Los ajustes de **General**, **Trabajos**, **Seguridad** y **MCP**, la clave SSH y los hosts conocidos | Siempre: en `.env` y en la carpeta SSH del servidor, y en un repositorio git que se use para ellos | Solo la **URL raíz pública** |
| Trabajos, salida, aprobaciones, trabajos almacenados, tokens de API y el registro de auditoría | No | Siempre |

### En git
{: .no_toc }

Un repositorio guarda cada tipo de objeto en archivos YAML, leídos y escritos en ambos sentidos: un pull trae los cambios de los archivos a la base de datos, y un guardado en la aplicación los escribe de vuelta en el archivo, donde esperan hasta que **Push** los envía a git. El archivo decide entonces qué es el objeto, y la base de datos contiene la copia que se ejecuta, con lo que nunca va a git. Una programación, por ejemplo, tiene su formulario y sus horarios en el archivo, y su última ejecución y su estado solo en la base de datos. Sin un repositorio que se use para ellos, estos objetos están solo en la base de datos.

Git nunca contiene un secreto: un archivo nombra una variable, como `${LDAP_BIND_PASSWORD}`, y el propio servidor guarda su valor, cifrado en la base de datos (consulta [Secretos desde el entorno](secrets-from-the-environment.html)). La [semilla de configuración](seed/) es la otra forma de declarar estos objetos en un archivo, que se aplica en cada arranque.

### En la base de datos
{: .no_toc }

Es la base de datos MySQL `AnsibleForms`, creada en el primer arranque salvo que `ALLOW_SCHEMA_CREATION` sea `0`. La última columna dice qué puede contener también un repositorio git:

| Qué | Contenido | También en git |
|---|---|---|
| **Trabajos** | Cada [trabajo](jobs/), con su estado, sus extravars y su salida | No |
| **Aprobaciones** | Quién [aprobó o rechazó](forms/approval.html) un trabajo, y las [delegaciones](profile/approvals/delegating.html) | Sí, las delegaciones |
| **Trabajos almacenados** | Los valores de formulario que los usuarios [guardaron](jobs/stored-jobs.html) para volver a cargarlos | No |
| **Programaciones** | Las [programaciones](jobs/schedules.html), con su última ejecución y su estado | Sí, sin la última ejecución ni el estado |
| **Usuarios y grupos** | Los [usuarios y grupos](users-and-groups.html) locales, con el hash de sus contraseñas, y los usuarios LDAP y SSO tal como se vieron por última vez | Sí, sin sus contraseñas; de un usuario LDAP o SSO, solo la descripción y el bloqueo del inicio de sesión |
| **Credenciales** | Las [credenciales](credentials.html), con sus secretos cifrados con [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Sí, sin sus secretos |
| **Conexiones** | Los runners, almacenes de secretos, bases de datos, registros, repositorios, canales de notificación, servidores syslog y colectores de trazas | Sí, sin sus secretos |
| **Inicios de sesión** | Los ajustes de [LDAP y SSO](authentication/) | Sí, sin sus secretos |
| **Apariencia** | Los ajustes de [apariencia](appearance.html), las etiquetas y los anuncios | Sí |
| **Aviso legal** | Las versiones del [aviso legal](disclaimer.html), y quién las aceptó | Sí, las versiones |
| **Tokens de API** | Qué [tokens de API](profile/api-token.html) crearon los usuarios, no los propios tokens, y las sesiones terminadas antes de tiempo | No |
| **Registro de auditoría** | Quién cambió qué, y cuándo (consulta [Registro de auditoría](observability/audit-log.html)) | No |

### En la carpeta persistente
{: .no_toc }

Contiene lo que no contiene ningún repositorio, y lo que el servidor escribe para sí mismo. Es `/app/dist/persistent` en la imagen y `server/persistent` desde el código fuente; cada ruta tiene su propia [variable](customization/paths.html):

| Ruta predeterminada | Variable | Contenido |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | Los roles que no contiene ningún repositorio (consulta [Roles](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | Las categorías que no contiene ningún repositorio (consulta [Categorías](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | Las constantes que no contiene ningún repositorio (consulta [Constantes](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | Los archivos de formularios, `.yaml` o `.yml`, en subcarpetas si quieres |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | Los archivos de variables que cargan los formularios |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | Los archivos de [workflow](workflows/) |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | Los inventarios |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | Los playbooks de los formularios `ansible`, y su directorio de trabajo |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | Los clones de los repositorios git, con los archivos que contienen |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | Los formularios guardados en el Diseñador que aún no se han enviado a su repositorio |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | Las copias que hace el Diseñador antes de guardar |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | Las copias de seguridad de la base de datos |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | Los archivos subidos mediante campos `file` |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | Un log y un log de errores al día, `ansibleforms.<date>.log` y `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | El certificado y la clave, cuando `HTTPS` es `1` |
| `.env` | | Las variables de entorno guardadas desde las páginas de configuración (salvo que `ALLOW_ENV_EDIT` sea `0`) |

La clave SSH generada está en [`HOME_PATH`](customization/paths.html#env_HOME_PATH), fuera de la carpeta persistente por defecto. Para hacer copia de todo esto, consulta [Copias de seguridad](production/backups.html).
