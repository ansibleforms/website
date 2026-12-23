---
layout: default
title: "Cómo se ejecuta una programación"
parent: "Programaciones"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Cómo se ejecuta una programación
{: .no_toc }

La cola, el usuario con el que se ejecuta y el trabajo que crea
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores y autores de playbooks: qué ocurre cuando llega la hora de una programación.

---

## Cuando llega su hora
{: #how-a-schedule-runs }

Cuando le toca a una programación, se pone en cola, y el servidor inicia las programaciones en cola de una en una, revisando la cola cada 10 segundos.

- Las programaciones **recurrentes** se saltan una ejecución mientras la anterior sigue en cola o se está lanzando. No se espera al propio trabajo: un trabajo que tarda más que el tiempo entre dos ejecuciones se solapa con el siguiente.
- Las programaciones **de una sola vez** se ejecutan en el minuto siguiente a su momento, y después se eliminan (o se conservan, desactivadas, cuando **Eliminar tras ejecutarse** está desactivado), también cuando se inician con **Ejecutar ahora**.
- **Estado** es `success` cuando el trabajo se inició y `failed` cuando no se pudo. Un `success` solo indica que el trabajo se lanzó: abre el trabajo para ver cómo terminó.

Una programación creada con `allowScheduledJobs` se ejecuta como el usuario integrado `Schedule Service` (tipo `schedule`) con el rol `admin`. Puede ejecutar cualquier formulario, sea cual sea el acceso de la persona que creó la programación, y `ansibleforms_user` en sus extravars describe a ese usuario. Una [ejecución planificada](planned-runs.html) se ejecuta en cambio como el usuario que la planificó.

El trabajo recibe además un objeto `schedule`, para que un playbook sepa que lo inició una programación:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Su `one_time_run` es el momento de la ejecución de una programación de una sola vez, `null` en una recurrente. Lleva también los demás ajustes de la programación, como `enabled` y `repository`, y `run_at`: el mismo momento con su nombre anterior a 7.8.0 (obsoleto, se elimina en 8).

---

## Cuando el formulario cambia

Una programación se refiere a su formulario por el nombre y lo ejecuta tal como esté definido en el momento de cada ejecución.

- **Se edita el formulario**: la siguiente ejecución usa la nueva definición (playbook, plantilla, inventario) con las extravars guardadas en la programación. El formulario no se renderiza, así que no se recalcula ningún campo; edita las variables extra de la programación para que coincidan.
- **Se renombra o se elimina el formulario**: la ejecución falla, **Estado** pasa a `failed` y **Último lanzamiento**, al pasar el ratón, muestra `Failed to launch: No such form '<name>'`. Edita la programación y elige el formulario correcto, o elimínala.

---

## Trabajos programados en el historial de trabajos

Cada ejecución de una programación crea un trabajo normal, listado en la página [Trabajos](../) con `Schedule Service` como usuario o, si es una ejecución planificada, con el usuario que la planificó. Un trabajo de `Schedule Service` no pertenece a la persona que creó la programación, así que solo lo ven los admins y los usuarios con `showAllJobLogs`; el trabajo de una ejecución planificada lo ve también su usuario. La pestaña **Ejecuciones** de la programación lista los trabajos que inició, y su **Job iniciado** enlaza con el último.
