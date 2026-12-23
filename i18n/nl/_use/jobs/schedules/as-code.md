---
layout: default
title: "In git en de API"
parent: "Planningen"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# In git en de API
{: .no_toc }

Planningen die in een git-repository worden bewaard, en hun velden in de API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders en scripts: planningen van buiten de app.

---

## Planningen in een git-repository

Sinds 7.8.0 kunnen planningen ook in een git-repository worden bewaard, als items van een lijst `controller_schedules:` in haar YAML-bestanden. Hooguit één repository heeft het gebruik **Planners**: haar items worden bij elke pull ingelezen in **Jobs > Gepland**, met een `cron`, een `rrule` of een `one_time_run` als timing, en een planning die in de app wordt gemaakt of gewijzigd, wordt teruggeschreven naar haar bestand, in afwachting van de push van de repository. Het einde van zo'n planning schakelt haar altijd alleen uit, en als je haar in de app verwijdert, verdwijnt haar item ook uit het bestand. Zie [Git-repositories](../../repositories/).

---

## In de API

Vanaf 7.8.0 heeft een planning in de API drie timingvelden, waarvan er precies één is ingevuld: `cron`, `rrule` of `one_time_run`.

| Veld | Bevat |
|---|---|
| `cron` | Een cron-expressie |
| `rrule` | Een herhalingsregel, op één regel |
| `one_time_run` | Het moment van haar enige run, een ISO 8601-tijd met de offset of `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Haar einde: `never`, `date` of `count`, de datum, het aantal runs, en `disable` of `remove` |
| `remove_after_run` | Een eenmalige planning: `false` bewaart haar, uitgezet, na haar run |

{: .warning }
> Het paar dat de API vóór 7.8.0 aannam, `one_time_run: true` met `run_at`, is verouderd sinds 7.8.0 en verdwijnt in 8. Het wordt nog steeds gelezen als `one_time_run` op dat moment, met een waarschuwing in het serverlog; `one_time_run: false` met een cron wordt gelezen als die cron.
