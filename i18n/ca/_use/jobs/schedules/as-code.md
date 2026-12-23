---
layout: default
title: "A git i a l'API"
parent: "Programacions"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# A git i a l'API
{: .no_toc }

Programacions guardades en un repositori git, i els seus camps a l'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors i scripts: programacions des de fora de l'aplicació.

---

## Programacions en un repositori git

Des de la 7.8.0, les programacions també es poden guardar en un repositori git, com a entrades d'una llista `controller_schedules:` als seus fitxers YAML. Com a màxim un repositori té l'ús **Programacions**: les seves entrades es llegeixen a **Tasques > Programats** a cada pull, temporitzades per un `cron`, una `rrule` o un `one_time_run`, i una programació creada o canviada a l'aplicació s'escriu de nou al seu fitxer, a l'espera del push del repositori. El final d'una programació així només la desactiva, i suprimir-la a l'aplicació també en treu l'entrada del fitxer. Vegeu [Repositoris Git](../../repositories/).

---

## A l'API

A partir de la 7.8.0, una programació de l'API té tres camps de temporització, dels quals exactament un té valor: `cron`, `rrule` o `one_time_run`.

| Camp | Conté |
|---|---|
| `cron` | Una expressió cron |
| `rrule` | Una regla de recurrència, en una sola línia |
| `one_time_run` | El moment de la seva única execució, una hora ISO 8601 amb el seu desplaçament o `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | El seu final: `never`, `date` o `count`, la seva data, el seu nombre d'execucions, i `disable` o `remove` |
| `remove_after_run` | Una programació d'una sola vegada: `false` la conserva, desactivada, després de la seva execució |

{: .warning }
> El parell que acceptava l'API abans de la 7.8.0, `one_time_run: true` amb `run_at`, és obsolet des de la 7.8.0 i s'elimina a la 8. Encara es llegeix com a `one_time_run` en aquell moment, amb un avís al registre del servidor; `one_time_run: false` amb un cron es llegeix com a aquest cron.
