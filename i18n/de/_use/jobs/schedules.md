---
layout: default
title: "Zeitpläne"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Zeitpläne
{: .no_toc }

Ein Formular später, nach einem Cron oder einer rrule ausführen, und alle Zeitpläne verwalten
{: .fs-6 .fw-300 }

---

Für alle, die ein Formular laufen lassen wollen, ohne dabei zu sein: was ein Zeitplan ist und wer einen anlegen darf.

---

## Was ein Zeitplan ist

Ein Zeitplan führt ein Formular von selbst aus, mit den Werten, mit denen er angelegt wurde: einmal zu einer festgelegten Zeit oder immer wieder. Jeder Lauf ist ein gewöhnlicher [Job](./) mit eigenem Status und eigener Ausgabe.

Sie legen einen aus einem Formular an, mit dem Pfeil neben **Senden**, oder unter **Jobs > Geplant**. Was Sie dürfen, hängt von Ihren [Rollenoptionen](../repositories/role-options.html) ab:

| Rollenoption | Was sie erlaubt |
|---|---|
| `allowPlannedJobs` | **Später ausführen**: einen Lauf eines Formulars für sich selbst planen, einmal |
| `allowScheduledJobs` | Jeden Zeitplan anlegen, sehen und ändern, einmalig und wiederkehrend: eine Option auf Admin-Ebene (siehe [die Warnung](schedules/creating.html#the-form-actions)) |

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Ein Formular planen](schedules/creating.html) | Ein Formular später oder immer wieder ausführen, aus dem Formular selbst |
| [Die Seite der Zeitpläne](schedules/list.html) | Alle Zeitpläne in einer Liste und die Seite jedes einzelnen |
| [Zeiten und Ende](schedules/timing.html) | Nach einem Cron-Ausdruck, einer Wiederholungsregel oder einmal, und wann er aufhört |
| [Wie ein Zeitplan läuft](schedules/running.html) | Die Warteschlange, der Benutzer, als der ein Lauf läuft, und der Job, den er erzeugt |
| [Geplante Läufe](schedules/planned-runs.html) | Was Später ausführen macht: ein Lauf eines Formulars, als der Benutzer, der ihn geplant hat |
| [In Git und der API](schedules/as-code.html) | In einem Git-Repository aufbewahrte Zeitpläne und ihre Felder in der API |
