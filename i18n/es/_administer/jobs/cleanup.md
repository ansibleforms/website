---
layout: default
title: "Limpieza"
parent: "Mantenimiento"
nav_order: 2
translated_from: fe829832120835fcc845a0225bf68610920d2180
---

# Limpieza
{: .no_toc }

Trabajos cortados por un reinicio, y cuánto tiempo se conservan los trabajos terminados
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Trabajos abandonados

Un trabajo en ejecución lo sigue el proceso de AnsibleForms que lo inició. Cuando ese seguimiento se detiene, el trabajo se marca como `abandoned`:

* **Al arrancar**, los trabajos que este proceso seguía antes de reiniciarse, y los trabajos de antes de la 7 que ningún proceso sigue, se marcan como abandonados si siguen en `running` o abortándose; el registro muestra `Abandoned <n> jobs`. También se marca un trabajo de workflow que espera en una de sus aprobaciones. Un trabajo que se ejecuta en un runner de AnsibleForms no se toca: continúa sin el proceso que lo inició.
* **Cada minuto**, la [tarea del sistema](system-tasks.html) **Liberar nodos detenidos** marca como abandonados los trabajos seguidos por otro proceso de AnsibleForms, o por un runner en modo base de datos, que dejó de responder durante 2 minutos; el registro muestra `Abandoned <n> jobs followed by a node that stopped answering`. Un runner en un modo socket tiene [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES) (60 de forma predeterminada) para volver, y un trabajo sin el que vuelve se abandona al instante. Un playbook que guardó [puntos de control](pausing.html#resuming-after-a-runner-restart) se pausa en su lugar.
* **Cada hora**, la tarea del sistema **Terminar trabajos abandonados** marca como abandonados los trabajos que empezaron hace más de un día, siguen en `running` y no escribieron salida durante un día. Un trabajo que se ejecuta en un runner de AnsibleForms tampoco se toca aquí: ese runner resuelve sus propios trabajos cuando se reinicia.

Desde la 7.3.0, un trabajo de plantilla en AWX, AAP o Ascender que un reinicio o un nodo detenido dejó abandonado se recupera, si empezó en las últimas 24 horas: un proceso de AnsibleForms se hace cargo de él, vuelve a seguirlo en el runner, y el trabajo termina con lo que realmente ocurrió allí. Los trabajos de los demás runners, los playbooks, los workflows y los trabajos de varios pasos siguen abandonados.

Desde la 7.14.0 un trabajo abandonado envía la [notificación](../notifications/jobs.html#when-it-is-sent) del formulario para `abandoned` o `any`, una vez, 10 minutos o más después de abandonarse y solo si lo sigue estando. Los trabajos abandonados antes de la actualización a la 7.14.0, los que llevan 30 días sin actividad y los trabajos abandonados de una copia de seguridad restaurada no envían ninguna.

Un playbook abandonado puede haberse ejecutado en parte. Revisa los hosts gestionados antes de relanzarlo; consulta [Un trabajo muestra el estado abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned).

---

## Retención de trabajos

Los trabajos terminados se conservan tantos días como el administrador defina en [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS). La tarea nocturna del sistema **Eliminar trabajos antiguos** (a las 2:30) elimina los trabajos terminados, con su salida y sus pasos, que acabaron hace más de ese número de días. Solo elimina trabajos con estado `success`, `failed`, `warning`, `aborted`, `rejected` o `abandoned`, así que los trabajos en ejecución y los que esperan aprobación se conservan por antiguos que sean. El valor por defecto es `90` desde la 7.6.0 (`0` antes), y `0` conserva todos los trabajos.

Desde la 7.14.0 también se conserva el último trabajo de compilación correcta de cada [entorno de ejecución](../rte/designer.html), por antiguo que sea: contiene la imagen en la que se ejecutan los trabajos del entorno. Se rechaza eliminar ese trabajo a mano mientras exista el entorno: compílalo de nuevo primero. Sus compilaciones anteriores y las fallidas se eliminan como cualquier otro trabajo. Hasta la 7.13 los formularios de un entorno fallaban cuando ese trabajo ya no estaba; compila ese entorno una vez más.

Estas horas son las predeterminadas: desde la 7.8.0 un administrador las cambia en la página de la tarea, en **Trabajos > Sistema**, y ve allí cada una de sus ejecuciones (consulta [Tareas del sistema](system-tasks.html)). Desde la 7.9.0 **Eliminar trabajos antiguos** también se puede desactivar allí.
