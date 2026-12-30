---
layout: default
title: "Estados de los trabajos"
parent: "Trabajos"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Estados de los trabajos
{: .no_toc }

Todos los estados que puede tener un trabajo, y qué puedes hacer con un trabajo en cada uno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Los estados
{: #job-statuses }

AnsibleForms asigna los siguientes estados a un trabajo. La lista muestra cada estado como una etiqueta de color:

| Estado | Significado | Qué puedes hacer |
|---|---|---|
| `running` | El trabajo se está ejecutando, o un trabajo aprobado o en pausa se ha reanudado | Seguir su salida, abortarlo, pausar un playbook o un workflow |
| `approve` | El trabajo espera en un [punto de aprobación](../forms/approval.html) antes de ejecutarse, antes de un paso de un trabajo de varios pasos, o en un nodo de aprobación de un workflow | Apruébalo o recházalo, si eres uno de sus aprobadores; desde la 7.14.0 aborta un workflow en un nodo de aprobación, si puedes abortar el trabajo |
| `paused` | El trabajo espera entre dos pasos: alguien lo [pausó](pausing.html), o su runner se reinició bajo un playbook | Reanudarlo, abortarlo. Si sigue en pausa más de [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (24 horas por defecto), se aborta |
| `success` | El playbook, la plantilla o todos los pasos terminaron sin errores | Ver la salida, relanzar, eliminar |
| `failed` | El trabajo terminó con un error, o falló el propio lanzamiento | Ver la salida para saber por qué, relanzar, eliminar |
| `warning` | El playbook terminó pero [requiere atención](#a-job-that-needs-attention): alguien tiene que darle seguimiento. O un trabajo de varios pasos terminó, pero falló un paso que tiene `continue` activado | Leer el motivo en la página del trabajo, darle seguimiento, relanzar, eliminar |
| `aborted` | El trabajo se abortó desde AnsibleForms, estuvo en pausa demasiado tiempo, o se canceló en el runner en el que se ejecutaba, como AWX | Ver la salida, relanzar, eliminar |
| `rejected` | Un aprobador rechazó el trabajo, o desde la 7.12.0 su aprobación agotó su tiempo; lo que esperaba la aprobación nunca se ejecutó | Ver la salida, relanzar, eliminar |
| `abandoned` | AnsibleForms dejó de seguir el trabajo (consulta [Trabajos abandonados](cleanup.html#abandoned-jobs)) | Revisar los hosts gestionados, relanzar, eliminar |

`running` es azul, `success` es verde y se lee **Correcto**, y `failed` es rojo. `approve` se lee **Esperando aprobación**, y `paused` **En pausa**; los dos son naranjas, para que un trabajo que espera a una persona se distinga de los detenidos; `warning` se lee **Requiere atención**, y tanto él como `aborted` y `rejected` son ámbar. `abandoned` es gris: nadie lo detuvo, lo que lo ejecutaba ya no está.

---

## Un trabajo que requiere atención

Desde la 7.8.0, un playbook que terminó según lo previsto, pero deja trabajo para un operador (una aprobación en otro lugar, un paso manual, una aplicación parcial), puede terminar su trabajo como **Requiere atención** (`warning`) con un mensaje, en lugar de un `failed` que parece una automatización rota o un `success` que oculta lo que queda pendiente. El playbook lo indica de una de dos formas:

* un **archivo de estado** junto al playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (o `.yaml`), en un runner de AnsibleForms, que lo lee en cuanto termina el playbook y luego lo elimina
* **`set_stats`** con la clave `af_job_status`, en un runner de AnsibleForms y en AWX, AAP o Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms pasa el id del trabajo en las extravars (`__ansibleforms__.job.id`), para que el playbook pueda construir la ruta del archivo. El archivo gana cuando un playbook hace ambas cosas.

* Solo un playbook que **terminó correctamente** puede terminar como Requiere atención: un trabajo fallido sigue `failed` y uno abortado `aborted`, diga lo que diga el archivo
* Un archivo que no es válido (sin mensaje, otro estado, YAML roto) se ignora: el trabajo sigue siendo correcto, y su salida dice por qué en una línea `[WARNING]`
* El mensaje se muestra en la página del trabajo en un recuadro ámbar, con el detalle plegado debajo como YAML, como tooltip del estado en la lista, y en la última línea de salida del trabajo. **Requiere atención** bajo **Pasado** en el menú de trabajos lista estos trabajos
* Las [notificaciones](../notifications/jobs.html) con `onStatus: [warning]` se envían para ellos; el correo y los canales llevan el mensaje, un webhook como [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* En un trabajo de varios pasos, un paso que requiere atención se da por superado y se ejecuta el siguiente paso; el trabajo de varios pasos entonces también requiere atención. En un [workflow](../workflows/), el trabajo cuenta como correcto para el siguiente nodo

Los trabajos de Semaphore, Rundeck y Jenkins no pueden terminar como Requiere atención.
