---
layout: default
title: "Cuándo se elimina"
parent: "Trabajos almacenados"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Cuándo se elimina
{: .no_toc }

En una fecha, tras unos días sin uso, o nunca
{: .fs-6 .fw-300 }

---

Para los usuarios que guardan trabajos, y para el admin que fija un límite para todos ellos.

Cada trabajo almacenado indica cuándo se elimina: nunca, en una fecha o cuando lleva unos días sin usarse.

| Opción | Qué hace |
|---|---|
| **Nunca** | Lo conserva hasta que alguien lo elimine. No se ofrece mientras `STORED_JOB_UNUSED_DAYS` está definido |
| **En una fecha** | Lo elimina en esa fecha |
| **Si no se usa en N días** | Lo elimina cuando no se ha lanzado ningún trabajo desde él durante esos días |

Un administrador puede definir [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (**Configuración > Sistema > General**, pestaña **Retención**). Entonces elimina todo trabajo almacenado sin usar durante esos días, los días propios de un trabajo almacenado solo pueden ser menos, el diálogo de Almacén empieza con ellos, y uno que se elimina en una fecha también se elimina si pasa ese tiempo sin usarse. Los días cuentan desde el último uso o, para un trabajo almacenado que nunca se ha usado, desde que se guardó. Su valor por defecto, 0, nunca elimina uno por no usarse.

La [tarea del sistema](../system-tasks.html) **Purgar trabajos guardados sin uso** los elimina, cada día a las 04:00 por defecto (en `LOG_TZ`), en cuanto llega lo primero de su fecha o de sus días.
