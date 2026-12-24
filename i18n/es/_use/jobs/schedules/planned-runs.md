---
layout: default
title: "Ejecuciones planificadas"
parent: "Programaciones"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Ejecuciones planificadas
{: .no_toc }

Qué hace Ejecutar más tarde: una ejecución de un formulario, como el usuario que la planificó
{: .fs-6 .fw-300 }

---

Para administradores: las ejecuciones que los usuarios planifican para sí mismos, y cómo se comprueban.

**Ejecutar más tarde (una sola vez)** crea una ejecución planificada: una programación única ligada al usuario que la eligió. Desde la 7.2.0 esto vale para todos los usuarios, incluido un admin o uno con `allowScheduledJobs`.

- **Al planificarla**, el servidor comprueba que el usuario puede ejecutar el formulario (sus `roles`), y el modo detallado necesita `allowVerboseMode`. Una ejecución planificada es siempre de una sola vez; una expresión cron o una rrule se rechaza. Desde 7.13.0, el [modo check](../actions.html#check-mode) necesita `allowCheckMode`.
- **Con la validación del lanzamiento en `enforce`**, los valores de los campos se comprueban al planificarla, así que una ejecución que se rechazaría se rechaza mientras el usuario aún está mirando.
- **Al ejecutarse**, el trabajo se ejecuta como ese usuario, a su nombre, pasando por las mismas comprobaciones que un lanzamiento desde el navegador: los roles del formulario tal como estén entonces, las extravars reservadas eliminadas, y la validación del lanzamiento. `ansibleforms_user` lo describe.

Quien la planifica sin `allowScheduledJobs` no ve **Trabajos > Programados**; el trabajo aparece en su propio historial de trabajos. Una ejecución planificada siempre se elimina tras su ejecución.
