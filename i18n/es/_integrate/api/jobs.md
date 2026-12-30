---
layout: default
title: "Trabajos"
parent: "API REST"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# Trabajos
{: .no_toc }

Lanza un formulario, sigue el trabajo, abórtalo, relánzalo o apruébalo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Un trabajo es una ejecución de un formulario. Lánzalo con el nombre y los valores del formulario, y después síguelo por su ID.

---

## Lanzar un formulario

Envía el nombre del formulario y sus valores a `POST /api/v2/job`:

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

La petición admite estas propiedades:

| Propiedad | Significado |
|---|---|
| `formName` | El nombre del formulario que se lanza. Obligatoria. |
| `extravars` | Las variables extra del trabajo. También se acepta `payload` como otro nombre para ella. |
| `rawFormData` | Los valores de los campos del formulario, tal como los tiene el navegador. La [validación del lanzamiento](../launch-validation/) los comprueba y construye a partir de ellos las extravars. |
| `credentials` | Credenciales que se pasan al trabajo, por nombre. |
| `storedJobId` | Desde la 7.7.0, el ID del [trabajo almacenado](../jobs/stored-jobs.html) del que vienen los valores, lo que cuenta como un uso de él. Los propios valores siguen yendo en la petición. |
| `files` | Las subidas de los campos de archivo del formulario (consulta [Subida de archivos](../launch-validation/file-uploads.html)). |

La respuesta contiene el ID del nuevo trabajo:

```json
{ "id": 42 }
```

Para ejecutar el trabajo en modo detallado, añade `"__verbose__": true` a las extravars. Necesita la opción de rol `allowVerboseMode`, o el lanzamiento responde `403`.

Desde 7.13.0, `"__check__": true` en las extravars ejecuta el trabajo en [modo check](../jobs/actions.html#check-mode), una simulación, y el trabajo contiene entonces `check_mode: 1`. Necesita la opción de rol `allowCheckMode`, o el lanzamiento responde `403`. Un formulario de Rundeck o Jenkins responde `400`, y con una plantilla de AWX o Semaphore sin modo check el trabajo falla en lugar de ejecutarse de verdad. En un formulario con un campo `__check__`, decide ese campo.

`GET /api/v2/job/check-mode?form=<name>` dice de antemano si un formulario tiene modo check: `{ "available": true }`, o el motivo por el que no, como `{ "available": false, "reason": "runner", "name": "Jenkins" }`.

Desde la 7.14.0 `GET /api/v2/job/form-history?form=<name>` dice cómo han ido las ejecuciones de un formulario: `{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }`. `usual` es la duración habitual en segundos, o `null` mientras ninguna ejecución la indique. `runs` y `succeeded` cuentan los últimos `days` días, o todas las ejecuciones cuando `days` es `0`. `last` contiene las últimas cinco ejecuciones que puedes ver.

---

## Subir un archivo

Un formulario con un campo de archivo necesita que el archivo se suba primero. Envíalo como la parte multipart `file` a `POST /api/v2/job/upload`:

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

La respuesta describe la subida guardada:

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Pásala sin cambios en los `files` del lanzamiento, con el nombre del campo de archivo: `"files": { "firmware": { ... } }`. El servidor la comprueba con su propio disco (consulta [Subida de archivos](../launch-validation/file-uploads.html)).

---

## Seguir el trabajo

Lee el trabajo por su ID:

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

El trabajo contiene su `status`, sus `extravars` (también como `payload`, el mismo objeto), sus `subjobs` y su `output`. La salida es HTML con los colores de la página del trabajo; añade `?text=true` para texto plano, que va mejor para un script o un log:

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

Desde la 7.10.0 `?output=false` omite la salida, para un script que solo espera el estado.

Su `status` es `running` mientras se ejecuta, `approve` mientras espera una aprobación, y `paused` mientras está [en pausa](#pause-and-resume).

Un trabajo termina con uno de estos:

| Estado | Significado |
|---|---|
| `success` | El trabajo terminó sin errores |
| `failed` | El trabajo falló |
| `warning` | El playbook terminó pero [requiere atención](../jobs/statuses.html#a-job-that-needs-attention) (desde la 7.8.0, con el motivo en `status_message`), o un trabajo de varios pasos terminó, pero por el camino falló un paso que tiene `continue` |
| `aborted` | El trabajo se abortó |
| `rejected` | La aprobación se denegó, así que lo que la esperaba no se ejecutó |
| `abandoned` | El proceso que seguía el trabajo se detuvo (un reinicio, un contenedor sustituido) y el trabajo se dio por perdido |

Un trabajo que se ejecutaba en un runner cuando se abandonó todavía puede terminar con su resultado real, si ese runner lo acaba al final.

Desde la 7.10.0 el trabajo también incluye su pausa, que lee la página del trabajo:

| Campo | Significado |
|---|---|
| `pause_requested` | `1` mientras se pide una pausa que aún no se ha alcanzado, si no `0` |
| `paused_by` | El usuario que pidió la pausa, hasta que el trabajo se reanuda |
| `paused_at` | Cuándo alcanzó el trabajo su pausa, `null` una vez reanudado |
| `paused_seconds` | Los segundos de sus pausas anteriores, que su duración no cuenta |
| `ran_before_pause` | Los segundos que se ejecutó hasta su pausa, `null` mientras `paused_at` lo es |
| `resume_refused` | Solo en un trabajo `paused`: por qué no puede continuar (solo queda abortarlo), o `null` si puede |

Un registro de la lista de trabajos incluye también `paused_at`, `paused_seconds` y `ran_before_pause`.

---

## Buscar trabajos

`GET /api/v2/job` lista primero los trabajos más recientes, como `{ "count": ..., "records": [ ... ] }`. Estos parámetros de consulta la acotan:

| Parámetro | Significado |
|---|---|
| `records` | Cuántos trabajos, `1000` por defecto y `5000` como máximo. Hasta la 7.13 `JOBS_LIST_SIZE` definía el valor predeterminado, y uno más alto el máximo. |
| `user`, `user_type` | Solo los trabajos de este usuario. `user_type` es `local` si se omite (`ldap`, `azuread`, `oidc` para los demás). |
| `runner` | Solo los trabajos que se ejecutaron en este runner |
| `stored_job` | Solo los trabajos lanzados desde el trabajo almacenado con este ID (desde la 7.7.0) |
| `schedule` | Solo los trabajos que inició la programación con este ID (desde la 7.8.0) |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Un usuario ve sus propios trabajos y los trabajos que esperan una aprobación que puede dar. Un administrador, o un rol con la opción `showAllJobLogs` o `manageAllJobs`, ve todos los trabajos. Un registro contiene el resumen del trabajo (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...); lee el propio trabajo para obtener sus extravars y su salida.

Desde la 7.14.0 `GET /api/v2/job/list` lee todos los trabajos conservados, una página cada vez, como hace la página Trabajos: `limit` (20 por defecto, 500 como máximo) y `offset` eligen la página, `status` deja un solo estado, y `sort` y `dir` la ordenan. Su respuesta tiene el `total`, los `records` de la página y los `steps` de sus trabajos de varios pasos. `GET /api/v2/job/counts` cuenta los trabajos de cada estado.

`GET /api/v2/job/approvals` responde con un número: cuántos trabajos esperan una aprobación que el usuario puede dar y sobre la que aún no ha votado. Desde la 7.12.0 `GET /api/v2/job/paused` también responde con un número: cuántos trabajos en pausa ve el usuario en **Trabajos > En pausa**.

---

## Más sobre un trabajo

Estos endpoints leen más datos de un trabajo:

| Llamada | Qué devuelve |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Los valores de los campos con los que se lanzó el trabajo, tal como los tenía el formulario. Se aplican los mismos permisos que en un relanzamiento: tu propio trabajo (o cualquier trabajo para un administrador o un rol con `manageAllJobs`), un formulario que permita relanzar, y la opción de rol `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Los eventos estructurados de un trabajo de playbook (desde la 7.3.0, para un playbook en un runner de AnsibleForms de la 7.3.0 o posterior): cada play, tarea, resultado de host y el resumen final, con su `order`, `type`, `play`, `task`, `host`, `duration` y `time` |
| `GET /api/v2/job/{id}/events/{order}` | Uno de esos eventos con todo su `result`, tal como lo muestra el diálogo **Resultado de la tarea**; `400` si `order` no es un número entero, `404` si el trabajo no tiene ese evento |
| `GET /api/v2/job/{id}/node/{nodeId}` | Un nodo de un trabajo de workflow: `{ "node", "job", "extravars", "artifacts" }`, donde `job` es el ID del propio trabajo del nodo, o `null` si el nodo no se ejecutó. |
| `GET /api/v2/job/{id}/votes` | Desde la 7.12.0, los votos de las aprobaciones del trabajo, del más antiguo al más reciente: `user`, `user_type`, `vote` (`approve` o `reject`), `comment`, `created_at`, el `title` de la aprobación y `round` (un id que comparten los votos de una misma aprobación). Un voto de un [delegado](../profile/approvals/delegating.html) tiene además `on_behalf_of`, el usuario por el que cuenta, y `on_behalf_via`, el grupo o el rol por el que llegó |
| `GET /api/v2/job/{id}/relaunch-options` | Desde la 7.7.0, lo que puede ser un relanzamiento además del completo: `{ "failedHosts", "fromFailedNode" }` (ver abajo); `403` para un usuario que no puede relanzar el trabajo |

---

## Otras acciones

Estos endpoints actúan sobre un trabajo existente:

| Llamada | Acción |
|---|---|
| `POST /api/v2/job/{id}/abort` | Abortar un trabajo en ejecución o en pausa, o un trabajo de workflow que espera en un nodo de aprobación. Desde la 7.14.0, un trabajo de un formulario con `abortable: false` responde `403`, salvo que seas admin |
| `POST /api/v2/job/{id}/pause` | Pausar un trabajo de playbook o de workflow en ejecución tras su paso actual (consulta [Pausar y reanudar](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Reanudar un trabajo en pausa, o retirar una pausa que aún no se ha alcanzado |
| `POST /api/v2/job/{id}/relaunch` | Relanzar un trabajo, tal como se ejecutó o con cambios (consulta [Relanzar](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Aprobar un trabajo que espera aprobación (consulta [Aprobar y rechazar](#approve-and-reject)); tu propio trabajo responde `403`, salvo que su aprobación tenga `allowSelf: true` o seas administrador |
| `POST /api/v2/job/{id}/reject` | Rechazar un trabajo que espera aprobación |
| `GET /api/v2/job/{id}/download` | Descargar la salida del trabajo |
| `DELETE /api/v2/job/{id}` | Eliminar un trabajo |

Abortar, aprobar, rechazar y eliminar responden con un mensaje, y un relanzamiento también con el ID del nuevo trabajo:

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Añade `?verbose=true` a un relanzamiento para ejecutar el nuevo trabajo en modo detallado, con la opción de rol `allowVerboseMode`. Un trabajo que está en un estado que no admite la acción, por ejemplo abortar un trabajo que ya ha terminado, responde `409`. El relanzamiento de un trabajo que se ejecutó en modo check es una simulación sin pedirlo.

### Aprobar y rechazar

Desde la 7.12.0 las dos llamadas aceptan un cuerpo opcional, con un comentario y, para un [delegado](../profile/approvals/delegating.html) de varios usuarios, por quién es el voto:

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

Puede que una aprobación no baste. Mientras el trabajo siga esperando, la respuesta contiene `"waiting": true`:

| La aprobación | La respuesta contiene además |
|---|---|
| Necesita más aprobadores | `approvals`, cuántos han aprobado, y `required`, cuántos deben hacerlo |
| Tiene una etapa siguiente | `stage`, el número de la etapa que empieza, y `stages`, cuántas hay |

Un segundo voto sobre la misma aprobación responde `409`, y un usuario que no es aprobador de la etapa actual recibe `403`.

### Relanzar parte de un trabajo

Desde la 7.7.0 el cuerpo de un relanzamiento puede pedir solo una parte del trabajo, con uno de dos indicadores, nunca ambos:

| Cuerpo | El trabajo nuevo |
|---|---|
| `{ "failedHostsOnly": true }` | Se ejecuta solo en los hosts en los que falló el trabajo, como hace **En los hosts fallidos** (ver [Relanzar en los hosts fallidos](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Relanza un trabajo de workflow fallido desde su nodo fallido (ver [Relanzar desde el nodo fallido](../workflows/running.html#relaunch-from-the-failed-node)) |

Cualquiera de los dos va con o sin `values`. Una nueva ejecución en los hosts fallidos también responde con los hosts:

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Un trabajo sin hosts fallidos que volver a ejecutar, o uno que no se puede relanzar desde su nodo fallido, responde `400` con el motivo. Los dos indicadores juntos también responden `400`.

Para saber de antemano qué indicador acepta un trabajo, `GET /api/v2/job/{id}/relaunch-options` responde tal como lo lee la página del trabajo:

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` es `null` cuando el trabajo no ofrece una nueva ejecución en sus hosts fallidos, también cuando falló en todos los hosts, y `fromFailedNode` es `true` para un trabajo de workflow fallido que puede volver a ejecutarse desde su nodo fallido. `GET /api/v2/job/{id}` incluye la misma respuesta como `relaunchOptions` para un trabajo terminado, `null` para un usuario que no puede relanzarlo.

### Pausar y reanudar

Desde la 7.10.0 dos llamadas sin cuerpo detienen un trabajo entre dos pasos y lo dejan continuar (consulta [Pausar trabajos](../jobs/pausing.html)):

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Una pausa responde en cuanto se pide: el trabajo termina su tarea (un playbook) o sus nodos en ejecución (un workflow), y después su `status` es `paused`. Una reanudación enviada antes retira la pausa, y su respuesta lo indica con `withdrawn`:

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Ambas son para el propietario del trabajo, un admin, o un rol con `manageAllJobs`, no `showAllJobLogs` solo. El `abortable: false` de un formulario solo rechaza que se aborten sus trabajos, no su pausa ni su reanudación.

Se rechazan con estas respuestas:

| Respuesta | Cuándo |
|---|---|
| `403` | El trabajo es de otro usuario, y no eres admin ni tienes `manageAllJobs` |
| `404` | Ningún trabajo tiene este ID |
| `409` en una pausa | El trabajo no puede pausarse, no está en ejecución, o ya se pidió una pausa o un aborto |
| `409` en una reanudación | El trabajo no está en pausa, o no puede continuar: el mensaje dice por qué, y solo queda abortarlo |

Solo un playbook en un runner de AnsibleForms y un trabajo de workflow propio pueden pausarse. Un trabajo de AWX, AAP, Ascender, Semaphore, Rundeck o Jenkins, un trabajo de varios pasos y un workflow anidado en otro responden `409`: abórtalos en su lugar.
