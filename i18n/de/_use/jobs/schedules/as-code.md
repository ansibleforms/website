---
layout: default
title: "In Git und der API"
parent: "Zeitpläne"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# In Git und der API
{: .no_toc }

In einem Git-Repository aufbewahrte Zeitpläne und ihre Felder in der API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren und Skripte: Zeitpläne von außerhalb der App.

---

## Zeitpläne in einem git-Repository

Seit 7.8.0 können Zeitpläne auch in einem Git-Repository aufbewahrt werden, als Einträge einer Liste `controller_schedules:` in seinen YAML-Dateien. Höchstens ein Repository hat die Verwendung **Zeitpläne**: Seine Einträge werden bei jedem Pull in **Jobs > Geplant** eingelesen, gesteuert durch einen `cron`, eine `rrule` oder einen `one_time_run`, und ein in der App erstellter oder geänderter Zeitplan wird in seine Datei zurückgeschrieben und wartet auf den Push des Repositorys. Sein Ende schaltet einen solchen Zeitplan immer nur aus, und wird er in der App gelöscht, verschwindet sein Eintrag auch aus der Datei. Siehe [Git-Repositories](../../repositories/).

---

## In der API

Ab 7.8.0 hat ein Zeitplan der API drei Felder für die Zeitsteuerung, von denen genau eines gesetzt ist: `cron`, `rrule` oder `one_time_run`.

| Feld | Enthält |
|---|---|
| `cron` | Einen Cron-Ausdruck |
| `rrule` | Eine Wiederholungsregel, in einer Zeile |
| `one_time_run` | Den Zeitpunkt seines einzigen Laufs, eine ISO-8601-Zeit mit Offset oder `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Sein Ende: `never`, `date` oder `count`, sein Datum, seine Anzahl an Läufen, und `disable` oder `remove` |
| `remove_after_run` | Ein einmaliger Zeitplan: `false` behält ihn nach seinem Lauf, ausgeschaltet |

{: .warning }
> Das Paar, das die API vor 7.8.0 nahm, `one_time_run: true` mit `run_at`, ist seit 7.8.0 veraltet und wird in 8 entfernt. Es wird weiterhin als `one_time_run` zu diesem Zeitpunkt gelesen, mit einer Warnung im Serverprotokoll; `one_time_run: false` mit einem Cron wird als dieser Cron gelesen.
