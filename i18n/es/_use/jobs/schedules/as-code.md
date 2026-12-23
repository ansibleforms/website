---
layout: default
title: "En git y la API"
parent: "Programaciones"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# En git y la API
{: .no_toc }

Las programaciones guardadas en un repositorio git, y sus campos en la API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores y scripts: las programaciones desde fuera de la aplicación.

---

## Programaciones en un repositorio git

Desde la 7.8.0, las programaciones también se pueden guardar en un repositorio git, como entradas de una lista `controller_schedules:` en sus archivos YAML. Un repositorio como máximo tiene el uso **Programaciones**: sus entradas se leen en **Trabajos > Programados** en cada pull, con el horario de un `cron`, una `rrule` o un `one_time_run`, y una programación creada o cambiada en la aplicación se escribe de vuelta en su archivo, a la espera del push del repositorio. Su fin solo desactiva una programación así, y eliminarla en la aplicación quita también su entrada del archivo. Consulta [Repositorios git](../../repositories/).

---

## En la API

Desde la 7.8.0 una programación de la API tiene tres campos de temporización, con exactamente uno de ellos definido: `cron`, `rrule` o `one_time_run`.

| Campo | Contiene |
|---|---|
| `cron` | Una expresión cron |
| `rrule` | Una regla de recurrencia, en una línea |
| `one_time_run` | El momento de su única ejecución, una hora ISO 8601 con su desfase o `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Su fin: `never`, `date` o `count`, su fecha, su número de ejecuciones, y `disable` o `remove` |
| `remove_after_run` | Una programación de una sola vez: `false` la conserva, desactivada, tras su ejecución |

{: .warning }
> El par que la API aceptaba antes de 7.8.0, `one_time_run: true` con `run_at`, está obsoleto desde la 7.8.0 y se elimina en 8. Se sigue leyendo como `one_time_run` en ese momento, con un aviso en el registro del servidor; `one_time_run: false` con un cron se lee como ese cron.
