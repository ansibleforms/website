---
layout: default
title: "Acciones de trabajo"
parent: "Trabajos"
nav_order: 4
translated_from: 9acb0180b32f743a682431307259023dc8686b28
---

# Acciones de trabajo
{: .no_toc }

Lanza, aborta, relanza, aprueba o rechaza, y elimina un trabajo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Lanzar un trabajo

Todo trabajo empieza en un formulario. Ábrelo desde la página **Formularios**, rellena los campos y pulsa **Enviar** (paso a paso en [Lanzar un formulario](../launching-a-form.html)):

1. El formulario se valida en el navegador, y los valores de los campos se envían al servidor.
2. El servidor crea el trabajo y devuelve su número; se ejecutan las acciones [`onSubmit`](../forms/job-status-action.html) del formulario.
3. La salida del trabajo aparece bajo el formulario y se actualiza cada dos segundos hasta que el trabajo termina.

El trabajo aparece también en la página **Trabajos**, donde puedes seguirlo más tarde.

### Quién puede lanzar un formulario

Un formulario se lista, y se puede lanzar, para los usuarios que tienen uno de los [roles](../repositories/roles.html) de su lista `roles`. El rol `default`, que tienen todos los usuarios, pone un formulario a disposición de todo el que pueda iniciar sesión.

### Antes de enviar

La barra que hay sobre los campos ofrece algunas herramientas, cada una visible solo cuando tu rol lo permite:

| Botón | Qué hace | Opción de rol |
|---|---|---|
| **Historial** | Muestra cuánto suele tardar el formulario, con qué frecuencia termina con éxito y sus últimas ejecuciones, desde la 7.14.0 (consulta [Historial del formulario](#form-history)) | ninguna |
| **Variables extra** | Muestra de antemano las extravars que recibirá el trabajo, a medida que rellenas los campos | `showExtravars` |
| **verbose** | Ejecuta el trabajo en modo detallado | `allowVerboseMode` |
| **check mode** | Ejecuta el trabajo como una simulación, desde 7.13.0 (consulta [Modo check](#check-mode)) | `allowCheckMode` |
| **Cargar desde almacén** | Rellena los campos a partir de un [trabajo almacenado](stored-jobs.html) | `allowStoredJobs` |
| **Recargar** | Vuelve a cargar el formulario, con sus valores por defecto | ninguna |

### Historial del formulario

Desde la 7.14.0 el botón **Historial**, junto a **Favorito**, abre una tarjeta que dice cómo han ido las ejecuciones del formulario:

* **Suele tardar**: la duración mediana de sus últimas 50 ejecuciones con éxito, que se muestra desde la primera. El tiempo que una ejecución estuvo en pausa o esperando una aprobación no cuenta, y un workflow con aprobaciones propias queda fuera.
* **Tasa de éxito**: cuántas de sus ejecuciones terminaron con éxito, en los días que se conservan los trabajos ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Últimas ejecuciones**: las últimas cinco que puedes ver, cada una lleva a su trabajo, y **Ver todas las ejecuciones en Trabajos** para las demás. Un rol sin `showJobs` no las ve.

Los dos datos cuentan las ejecuciones de todos, sin nombrar a nadie, y dejan fuera las del [modo check](#check-mode).

### Modo check

Desde 7.13.0, el interruptor **check mode**, a la derecha de **verbose**, ejecuta el formulario como una simulación: no se cambia nada, y la salida muestra el diff de lo que cambiaría.

* **Dónde se aplica**: a **Enviar**, **Ejecutar más tarde (una sola vez)** y **Programación (recurrente)**, donde cada ejecución de la programación es entonces una simulación. Cada paso de un multistep y cada nodo de un workflow también lo son, pero un nodo de proyecto sigue actualizando su repositorio.
* **Dónde no**: el interruptor está desactivado, con el motivo en su tooltip, para Rundeck y Jenkins, las plantillas de workflow de AWX, las plantillas de AWX sin **Prompt on launch** para el tipo de job y las plantillas de Semaphore que no son de Ansible. Una simulación pedida ahí de todos modos se rechaza o falla; nunca se convierte en una ejecución real.
* **Cuando decide el formulario**: un formulario con `check: true` o un campo `__check__` no muestra el interruptor.
* **Cómo reconocerla**: la página del trabajo muestra una insignia **Modo check**, y la lista de trabajos añade `(check)` al tipo de trabajo.

### Opciones al lanzar

Un formulario puede dejar que sus usuarios elijan algunas opciones de Ansible al lanzarlo, declarando un campo con un nombre reservado. El valor del campo sustituye entonces el ajuste propio del formulario:

| Nombre del campo | Sustituye | Tipo de campo habitual |
|---|---|---|
| `__check__` | El modo check, una ejecución de prueba que no cambia nada | `checkbox` |
| `__diff__` | El modo diff, que muestra lo que cambiaría | `checkbox` |
| `__limit__` | Los hosts en los que se ejecuta el playbook | `text` o `enum` |
| `__tags__` | Los tags que se ejecutan | `text` o `enum` |
| `__inventory__` | El inventario | `enum` |
| `__playbook__`, `__template__` | El playbook, o la plantilla de AWX / AAP | `enum` |

Por ejemplo, un formulario que ofrece una ejecución de prueba y un límite de hosts:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

El servidor solo acepta estos nombres de un formulario que los declara como campos, así que un lanzamiento desde la API no puede añadirlos por su cuenta. Las propiedades que sustituyen se describen en [Formularios de Ansible](../forms/ansible.html) y [Formularios de AWX](../forms/awx.html). Desde 7.13.0, `__check__: true` es la excepción: en un formulario sin ese campo, pide el [modo check](#check-mode).

### Qué puede detener un lanzamiento

Un lanzamiento no siempre se convierte enseguida en un trabajo en ejecución:

* **Campos no válidos** : el formulario no se envía, y cada campo que no supera su validación indica por qué. Con [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid), **Enviar** está desactivado hasta que son válidos (desde 7.13.0).
* **Validación del lanzamiento** : con la [validación del lanzamiento](../launch-validation/) en `enforce`, el servidor vuelve a comprobar los valores y rechaza un lanzamiento que incumple las reglas del formulario.
* **Aprobación** : un formulario con un [punto de aprobación](../forms/approval.html) crea el trabajo, que entonces espera en el estado `approve`; consulta [Aprobar o rechazar un trabajo](#approve-or-reject-a-job).

Cuando el trabajo termina, las [notificaciones](../notifications/jobs.html) del formulario envían sus correos y mensajes de canal, y se ejecutan sus acciones según el estado del trabajo.

### Otras formas de iniciar un trabajo

Un formulario también puede iniciar un trabajo sin que una persona pulse **Enviar**:

| Iniciado por | Cómo | Página |
|---|---|---|
| Ejecución posterior o programación cron | **Ejecutar más tarde (una sola vez)** o **Programación (recurrente)** junto a **Enviar** | [Programaciones](schedules.html) |
| Un script o un pipeline | `POST /api/v2/job` con un token de API | [Trabajos en la API REST](../api/jobs.html) |
| Un agente de IA | La herramienta `launch_job` del servidor MCP | [Herramientas MCP](../mcp/tools.html) |
| Una conversación | El asistente de chat rellena el formulario y lo lanza | [Asistente de chat](../chat/) |
| Un trabajo anterior | **Relanzar**, más abajo | [Relanzar un trabajo](#relaunch-a-job) |

---

## Abortar un trabajo

**Abortar** en el menú de la fila (⋮) de la lista, o **Abortar trabajo** en la página del trabajo, detiene un trabajo con estado `running` o `paused` y, desde la 7.14.0, un workflow que espera en uno de sus nodos de aprobación. Tras confirmar, AnsibleForms marca el trabajo para abortarlo:

* **Un playbook**: el [runner de AnsibleForms](../rte/runner/) detiene el contenedor del trabajo, el runner de Node el proceso del playbook con sus forks, y el trabajo termina como `aborted` (`Playbook was aborted by the operator`). Un trabajo que aún espera un runner se aborta antes de empezar.
* **Un trabajo de plantilla** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms pide al runner que cancele o detenga el trabajo, y el trabajo termina como `aborted`. Cuando el runner se niega, la salida muestra `Abort request denied`, seguido de `reverting abort request`, y el trabajo sigue ejecutándose. Un build de Jenkins que aún está en la cola se saca de ella.
* **`workflow`**: se abortan los trabajos de los nodos en ejecución y no se inicia nada más (consulta [Ejecutar un workflow](../workflows/running.html#abort)).
* **`multistep`**: el paso en ejecución también se aborta, los pasos que aún no han empezado se omiten (`skipping: [Abort is requested]`), y el trabajo principal termina como `aborted`.

Puedes abortar tus propios trabajos; un administrador, o desde la 7.3.0 un usuario cuyo rol activa `manageAllJobs`, puede abortar cualquier trabajo. `showAllJobLogs` permite a un usuario ver los trabajos de otros usuarios, no abortarlos.

Un formulario con `abortable: false` impide que se aborten sus trabajos. Desde la 7.14.0 eso vale en todas partes y para todos salvo un admin: nadie más tiene un botón **Abortar**, y la API lo rechaza con `403`, también para un rol con `manageAllJobs`. Hasta la 7.13 solo ocultaba el botón en la página del propio formulario. Decide el formulario tal como está ahora, también para un trabajo en ejecución, y los trabajos de un formulario que se eliminó o se renombró se abortan como de costumbre. El [límite de tiempo de un trabajo en pausa](pausing.html#the-pause-time-limit) se sigue aplicando.

---

## Relanzar un trabajo

**Relanzar** en el menú de la fila (⋮) de la lista, o **Relanzar trabajo** en la página del trabajo, inicia un nuevo trabajo a partir de uno terminado. Se ofrece en cualquier trabajo que no esté en `running`, en `paused` ni esperando aprobación, a los usuarios cuyo rol activa la opción de rol `allowJobRelaunch`. En la página del trabajo, **Relanzar trabajo** es un botón simple, o un botón dividido con un desplegable, como el **Enviar** del formulario, cuando el trabajo ofrece una segunda opción: [en sus hosts fallidos](#relaunch-on-the-failed-hosts) o [desde su nodo fallido](#relaunch-from-the-failed-node). Su parte principal es siempre el relanzamiento completo, y el menú de la fila de la lista solo ofrece el relanzamiento completo.

El diálogo ofrece:

* **Relanzar**: vuelve a ejecutar el trabajo con los valores con los que se ejecutó, como un trabajo nuevo a tu nombre.
* **Modo detallado**: relanza en modo detallado; se muestra con la opción de rol `allowVerboseMode`.
* **Editar valores antes de relanzar**, y luego **Editar y relanzar**: abre el formulario rellenado con los valores del trabajo, para que puedas cambiarlos antes de enviarlo.

Desde 7.13.0, un trabajo que se ejecutó en [modo check](#check-mode) también se relanza como una simulación, y **Editar y relanzar** abre el formulario con **check mode** marcado: desmárcalo ahí para ejecutar el formulario de verdad.

La compilación de un entorno de ejecución solo se relanza desde la página de su trabajo, y requiere en su lugar la opción de rol `allowRteBuild`.

Un relanzamiento también requiere que el formulario lo permita (`allowRelaunch`, true por defecto) y que el trabajo sea **tuyo**, salvo que seas administrador o, desde la 7.3.0, tengas `manageAllJobs`; `showAllJobLogs`, que hasta la 7.2 relanzaba cualquier trabajo, ya no lo hace. Desde la 7.12.0, el botón está en gris cuando el formulario no lo permite, o ya no existe o no está disponible para ti, y lo indica al pasar el ratón. Cómo se comprueba un relanzamiento frente a las reglas del formulario, y por qué un formulario con un campo de contraseña puede rechazarlo, se describe en [Relanzar](../launch-validation/relaunching.html).

### Relanzar en los hosts fallidos

Desde la 7.7.0 un trabajo que falló en algunos de sus hosts puede volver a ejecutarse solo en esos hosts, sin tocar los demás.

El desplegable de **Relanzar trabajo** ofrece entonces **En todos los hosts**, el relanzamiento completo, y **En los hosts fallidos (N)**, con N los hosts en los que falló una tarea o que no se pudieron alcanzar. Se ofrece en un trabajo terminado de estos tipos:

| Trabajo | De dónde salen sus hosts fallidos | La nueva ejecución |
|---|---|---|
| Un playbook en un runner de AnsibleForms | El resumen de sus [eventos](following.html#recorded-events), si no el `PLAY RECAP` de su salida | Un trabajo nuevo, limitado a esos hosts |
| Una plantilla de trabajo en AWX, AAP o Ascender | Los resúmenes de hosts del trabajo en ese runner | El propio relanzamiento en hosts fallidos del producto, en el runner donde se ejecutó |

Un trabajo que se ejecutó en un solo host, o que falló en todos sus hosts, conserva el botón simple: volver a ejecutar sus hosts fallidos sería el relanzamiento completo. Un fallo que `ignore_errors` dejó pasar, o que un `rescue` gestionó, no cuenta. Los trabajos de Jenkins, Semaphore y Rundeck, los trabajos de workflow y multistep, y los trabajos de nodo de un workflow no se vuelven a ejecutar en sus hosts fallidos.

La nueva ejecución es un trabajo nuevo con los mismos valores que el trabajo del que viene:

* **Hosts**: solo los hosts fallidos, dentro del propio límite del trabajo; un relanzamiento de un relanzamiento se queda en los hosts del anterior.
* **Comprobaciones**: la misma aprobación, validación de lanzamiento y permisos que el relanzamiento completo.
* **Diálogo**: lista los hosts antes de que confirmes, sin **Editar valores antes de relanzar**.
* **Página del trabajo**: **relanzamiento de** enlaza con el trabajo, **reejecutado desde** dice **Hosts fallidos**, y **hosts reejecutados** los cuenta; pasa el ratón por encima para leer sus nombres.
* **Salida**: empieza con una línea como `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

Un host fallido cuyo nombre Ansible leería como un patrón, con un `*`, un `~` o un `[` por ejemplo, queda fuera de la nueva ejecución, y la salida lo dice en una línea `[WARNING]`. En un runner de AnsibleForms los hosts llegan a `ansible-playbook` como un archivo de límite, un host por línea, así que un nombre de host con una coma o dos puntos sigue siendo un solo host.

### Relanzar desde el nodo fallido

Desde la 7.7.0 un trabajo de workflow fallido puede volver a ejecutarse desde el nodo que falló, conservando lo que hicieron los nodos anteriores.

El desplegable de **Relanzar trabajo** ofrece entonces **Desde el primer nodo**, el relanzamiento completo, y **Desde el nodo fallido**. Qué trabajos de workflow lo ofrecen:

| Trabajo de workflow | Desde el nodo fallido |
|---|---|
| Un [workflow](../workflows/) de AnsibleForms | Los nodos que terminaron bien se conservan, y la ejecución empieza en el nodo o nodos fallidos |
| Un trabajo de workflow de Ascender | El propio relanzamiento de los nodos fallidos de Ascender, en el runner donde se ejecutó el trabajo |
| Un trabajo de workflow de AWX o AAP | No se ofrece: solo el relanzamiento completo |
| Un trabajo [de varios pasos](../forms/multistep.html) (obsoleto) | No se ofrece: solo el relanzamiento completo |

El trabajo nuevo pasa por la misma aprobación, validación de lanzamiento y permisos que el relanzamiento completo, y su página muestra el trabajo del que es un **relanzamiento de**, **Nodo fallido** como **reejecutado desde**, y sus **nodos pendientes**. Cuándo lo ofrece un workflow de AnsibleForms, y qué se conserva, se describe en [Ejecutar un workflow](../workflows/running.html#relaunch-from-the-failed-node).

### Relanzar con datos rellenados

**Editar y relanzar** abre el formulario con el parámetro de URL `prefillJobId`, que también puedes usar en un enlace propio:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

El formulario carga los valores de los campos guardados con el trabajo `61` y muestra `Formulario rellenado con los datos del trabajo anterior #61`. Al enviarlo se inicia un trabajo nuevo, comprobado como cualquier otro lanzamiento. El rellenado sigue las mismas reglas que un relanzamiento:

* **Los campos de contraseña nunca se guardan**, así que nunca se rellenan: vuelve a introducirlos. Las constantes tampoco se guardan.
* Se requiere la opción de rol `allowJobRelaunch`, y el trabajo debe ser tuyo (o debes ser administrador o tener `manageAllJobs`).
* Un formulario con `allowRelaunch: false` no se puede relanzar ni rellenar:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

Un trabajo de antes de que se guardaran los valores de los campos no se puede rellenar, y el formulario muestra un error en su lugar:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Aprobar o rechazar un trabajo

Un trabajo con un [punto de aprobación](../forms/approval.html) se detiene en el estado `approve` y espera. Desde la 7.3.0, solo lo tienen en su lista quien lo lanzó, sus aprobadores y los usuarios que pueden ver todos los trabajos.

**Revisar aprobación** la responde: haz clic en la fila del trabajo, usa el menú de su fila o el botón de la página del trabajo. Se ofrece a los admins y a los aprobadores del trabajo: los roles que nombra la aprobación y, desde la 7.12.0, sus grupos, sus usuarios y sus [delegados](../profile/approvals/delegating.html). El diálogo muestra el mensaje de la aprobación con los valores del trabajo rellenados, el formulario, el id del trabajo, quién lo lanzó y cuándo, y, cuando corresponde, las aprobaciones hasta el momento y cuándo caduca.

* **Aprobar**: el trabajo continúa y su estado vuelve a `running`, salvo que aún necesite otros aprobadores o tenga una etapa siguiente.
* **Rechazar**: el trabajo termina como `rejected`, y su salida registra `rejected by <username>`. En un [workflow](../workflows/running.html#approvals) solo falla el nodo de aprobación, y el workflow sigue.

Desde la 7.12.0 puedes añadir un comentario, y responder desde Slack o desde un mensaje en Teams, Telegram o tu correo: consulta [Responder a una aprobación](../profile/approvals/answering.html), que también dice quién no puede aprobar su propio trabajo.

Un trabajo que espera aprobación no se puede relanzar ni eliminar desde la página Trabajos; apruébalo o recházalo primero.

---

## Eliminar un trabajo

**Eliminar** en el menú de la fila (⋮) de la lista, o **Eliminar trabajo** en la página del trabajo, elimina un trabajo con su salida tras confirmar. Eliminar un trabajo de varios pasos elimina también sus pasos. Para eliminar varios trabajos a la vez, márcalos en la primera columna de la lista y haz clic en **Eliminar (n)** encima de ella. Puedes eliminar tus propios trabajos. Los administradores y, desde la 7.3.0, los usuarios con la opción de rol `manageAllJobs` pueden eliminar cualquier trabajo; `showAllJobLogs` ya no puede. Un rol que define `allowJobDeletion: false` no elimina ningún trabajo, ni siquiera los suyos, para que el historial de trabajos quede completo. En la página del trabajo el botón se oculta mientras el trabajo se ejecuta o se está abortando (salvo para los administradores y `manageAllJobs`) y mientras espera aprobación; en la lista, la entrada del menú y la casilla aparecen en gris para un trabajo que no puedes eliminar.
