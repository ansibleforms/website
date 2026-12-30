---
layout: default
title: "Speichern und laden"
parent: "Gespeicherte Jobs"
nav_order: 1
translated_from: d36d758e375f574b555b98f93461278715017aad
---

# Speichern und laden
{: .no_toc }

Die Werte eines Formulars speichern und es wieder damit ausfüllen
{: .fs-6 .fw-300 }

---

Für alle, deren Rolle `allowStoredJobs` hat: die Werte eines Formulars speichern und laden.

Gespeicherte Jobs bewahren die Werte eines Formulars auf, damit Sie sie wieder laden können, statt jedes Mal dieselben Felder auszufüllen.

Zum Speichern füllen Sie das Formular aus, öffnen das Dropdown neben **Senden** und wählen **Speichern**. Geben Sie in dem Bereich, der sich öffnet, betitelt **Speichern** mit dem Namen des Formulars, einen **Namen** und eine optionale **Beschreibung** ein, legen Sie unter **Entfernt** fest, wann er entfernt wird (siehe [Wann er entfernt wird](removal.html)), und klicken Sie auf **Speichern**. Passwort- und Konstantenfelder werden nie gespeichert. Der Dialog eines Unterformulars, etwa bei der Zeile einer Liste, hat sein eigenes **Aus Speicher laden** und **Im Speicher sichern** und bewahrt unfertige Werte auf, ohne sie zu validieren.

Zum Laden wählen Sie oben im Formular **Aus Speicher laden**. Der Bereich listet Ihre gespeicherten Jobs für dieses Formular auf, mit ihrem Erstellungs- und Ablaufdatum; wählen Sie einen aus, um das Formular mit seinen Werten zu füllen. Es läuft nichts, bis Sie absenden.

Ab 7.5.0 lässt sich ein gespeicherter Job teilen. Er bleibt Ihrer: Die anderen können ihn laden, und nur Sie oder ein Benutzer mit `showSettings` können ihn ändern oder löschen. Beide Seiten brauchen eine Rollenoption:

| Rollenoption | Was sie erlaubt |
|---|---|
| `allowStoredJobsShare` | **Mit anderen Benutzern teilen** einschalten, beim Speichern oder auf der Seite des gespeicherten Jobs |
| `allowStoredJobsViewAll` | Die geteilten Jobs anderer Benutzer unter **Aus Speicher laden** sehen, jeden mit dem Namen seines Besitzers |

Standardmäßig haben sie nur Admins. Die anderen sehen einen gespeicherten Job nur bei einem Formular, das sie öffnen dürfen, und ohne seine Passwortwerte, und ein Formular mit `allowStoredJobSharing: false` schaltet das Teilen für seine gespeicherten Jobs aus.

Ab 7.14.0 behält ein gespeicherter Job in keiner Tiefe ein Passwort: Auch die in den Zeilen einer Liste, in einem YAML-Unterformular oder im Dialog eines Unterformulars eingegebenen, die bis 7.13 gespeichert wurden, werden weggelassen. Ältere gespeicherte Jobs werden beim ersten Start nach der Aktualisierung bereinigt. Einer, dessen Formular nicht geladen werden kann, wird ohne Werte angezeigt, im Protokoll genannt und jeden Tag sowie bei jedem Start erneut versucht. Vorher erstellte [Backups](../../production/backups.html), auch das vor der Aktualisierung erstellte, enthalten weiterhin die alten Werte.

Gespeicherte Jobs liegen in der AnsibleForms-Datenbank (Tabelle `stored_jobs`), mit dem Formularnamen, Ihrem Benutzer als `<type>/<username>` (zum Beispiel `local/admin`) und den Werten als JSON. Ein Name muss pro Benutzer und Formular eindeutig sein; das Speichern eines zweiten mit demselben Namen schlägt mit „Ein gespeichertes Formular mit diesem Namen existiert bereits.“ fehl.
