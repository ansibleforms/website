---
layout: default
title: "Wie ein Zeitplan läuft"
parent: "Zeitpläne"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Wie ein Zeitplan läuft
{: .no_toc }

Die Warteschlange, der Benutzer, als der ein Lauf läuft, und der Job, den er erzeugt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren und Playbook-Autoren: was geschieht, wenn ein Zeitplan fällig ist.

---

## Wenn er fällig ist
{: #how-a-schedule-runs }

Wenn ein Zeitplan fällig ist, wird er in die Warteschlange gestellt, und der Server startet Zeitpläne aus der Warteschlange einzeln nacheinander und prüft die Warteschlange alle 10 Sekunden.

- **Wiederkehrende** Zeitpläne überspringen einen Lauf, solange der vorherige noch in der Warteschlange steht oder gestartet wird. Auf den Job selbst wird nicht gewartet: Ein Job, der länger dauert als die Zeit zwischen zwei Läufen, überschneidet sich mit dem nächsten.
- **Einmalige** Zeitpläne laufen innerhalb einer Minute nach ihrem Zeitpunkt und werden dann gelöscht (oder ausgeschaltet behalten, wenn **Nach dem Lauf entfernen** aus ist), auch wenn sie mit **Jetzt ausführen** gestartet wurden.
- **Status** ist `success`, wenn der Job gestartet wurde, und `failed`, wenn er nicht gestartet werden konnte. Ein `success` sagt nur, dass der Job gestartet wurde: Öffnen Sie den Job, um zu sehen, wie er endete.

Ein mit `allowScheduledJobs` erstellter Zeitplan läuft als integrierter Benutzer `Schedule Service` (Typ `schedule`) mit der Rolle `admin`. Er kann jedes Formular ausführen, unabhängig vom Zugriff der Person, die den Zeitplan erstellt hat, und `ansibleforms_user` in seinen Extravars beschreibt diesen Benutzer. Ein [geplanter Lauf](planned-runs.html) läuft stattdessen als der Benutzer, der ihn geplant hat.

Der Job erhält außerdem ein Objekt `schedule`, sodass ein Playbook weiß, dass ein Zeitplan es gestartet hat:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Sein `one_time_run` ist der Zeitpunkt des Laufs eines einmaligen Zeitplans, `null` bei einem wiederkehrenden. Es enthält auch die übrigen Einstellungen des Zeitplans, etwa `enabled` und `repository`, und `run_at`: denselben Zeitpunkt unter seinem Namen von vor 7.8.0 (veraltet, wird in 8 entfernt).

---

## Wenn sich das Formular ändert

Ein Zeitplan verweist über den Namen auf sein Formular und führt es so aus, wie es zum Zeitpunkt jedes Laufs definiert ist.

- **Das Formular wird bearbeitet**: Der nächste Lauf verwendet die neue Definition (Playbook, Vorlage, Inventar) mit den im Zeitplan gespeicherten Extravars. Das Formular wird nicht gerendert, sodass kein Feld neu berechnet wird; passen Sie die Extra-Variablen des Zeitplans entsprechend an.
- **Das Formular wird umbenannt oder entfernt**: Der Lauf schlägt fehl, **Status** wird `failed`, und **Letzter Start** zeigt beim Darüberfahren `Failed to launch: No such form '<name>'`. Bearbeiten Sie den Zeitplan und wählen Sie das richtige Formular, oder löschen Sie ihn.

---

## Geplante Jobs im Jobverlauf

Jeder Lauf eines Zeitplans erstellt einen gewöhnlichen Job, der auf der Seite [Jobs](../) mit `Schedule Service` als Benutzer aufgeführt wird, oder, bei einem geplanten Lauf, mit dem Benutzer, der ihn geplant hat. Ein Job von `Schedule Service` gehört nicht der Person, die den Zeitplan erstellt hat, daher ist er nur für Admins und für Benutzer mit `showAllJobLogs` sichtbar; der Job eines geplanten Laufs ist auch für seinen Benutzer sichtbar. Der Tab **Läufe** des Zeitplans listet die Jobs auf, die er gestartet hat, und sein **Gestarteter Job** verlinkt auf den letzten.
