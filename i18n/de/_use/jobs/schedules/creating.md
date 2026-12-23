---
layout: default
title: "Ein Formular planen"
parent: "Zeitpläne"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Ein Formular planen
{: .no_toc }

Ein Formular später oder immer wieder ausführen, aus dem Formular selbst
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für alle, deren Rolle es erlaubt: die Aktionen neben **Senden** und was jede abfragt.

---

## Die Formularaktionen

Ein Formular kann mehr als sofort ausgeführt werden: Das Dropdown neben seiner Schaltfläche **Senden** enthält drei weitere Aktionen.

| Aktion | Was sie macht | Rollenoption |
|---|---|---|
| **Planen (wiederkehrend)** | Erstellt einen Zeitplan, der das Formular nach einem Cron-Ausdruck ausführt | `allowScheduledJobs` |
| **Später ausführen (einmalig)** | Erstellt einen Zeitplan, der das Formular einmal ausführt, zu einem Datum und einer Uhrzeit Ihrer Wahl | `allowPlannedJobs` |
| **Speichern** | Speichert die Feldwerte, um sie später wieder ins Formular zu laden | `allowStoredJobs` |

Eine Aktion, deren Rollenoption aus ist, wird nicht angezeigt. Das Formular wird vor jeder von ihnen validiert, wie bei **Senden**. Beide Planungsaktionen erstellen einen Eintrag unter **Jobs > Geplant**; **Speichern** erstellt einen Eintrag auf der Seite **Gespeicherte Jobs**. Die Seitenleiste der Seite [Jobs](../) öffnet sie unter **Zukunft**, als **Geplant** und **Gespeichert**. Die Rollenoptionen sind unter [Rollenoptionen](../../repositories/role-options.html) beschrieben.

{: .warning }
> Behandeln Sie `allowScheduledJobs` als Option auf Admin-Ebene. Ihre Zeitpläne gehören nicht dem Benutzer, der sie erstellt hat: Jeder Benutzer mit der Option sieht alle Zeitpläne und kann sie ändern. Ein solcher Zeitplan läuft außerdem mit Admin-Rechten, für jedes Formular, unabhängig vom eigenen Zugriff seines Erstellers. Gewähren Sie sie nur Rollen, denen Sie wie Admins vertrauen würden.

{: .note }
> **Später ausführen (einmalig)** braucht nur `allowPlannedJobs`. Es plant einen Lauf **als der Benutzer, der es wählt**, auch bei einem Admin: Der Server prüft, ob der Benutzer das Formular ausführen darf, und der Job läuft als er, in seinem Besitz, wenn seine Zeit gekommen ist (siehe [Geplante Läufe](planned-runs.html)).

---

## Ein Formular planen

Füllen Sie das Formular aus, öffnen Sie dann das Dropdown neben **Senden** und wählen Sie eine der Planungsaktionen.

- **Planen (wiederkehrend)** öffnet **Zeitplan erstellen**: Geben Sie einen **Namen** und einen **Cron-Ausdruck** ein (der Standard, `0 0 * * *`, läuft täglich um Mitternacht), und wählen Sie dann **Zeitplan erstellen**.
- **Später ausführen (einmalig)** öffnet **Später ausführen**: Geben Sie einen **Namen** ein und wählen Sie Datum und Uhrzeit unter **Ausführen um**, dann **Job planen**.

Der Name muss über alle Zeitpläne hinweg eindeutig sein. Der Zeitplan behält den Namen des Formulars und eine Kopie der Extravars, die das Formular in diesem Moment erzeugt hat, als YAML geschrieben; jeder Lauf verwendet diese Kopie, bearbeiten Sie sie also auf der Seite des Zeitplans, um zu ändern, was der Job erhält. Um ihn stattdessen mit einer rrule zu steuern oder ihm ein Ende zu geben, öffnen Sie seine Seite und ändern Sie seinen Tab **Zeitplan**.

![Zeitpläne](../../assets/screenshots/schedules.jpg)
