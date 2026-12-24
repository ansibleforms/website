---
layout: default
title: "Tools"
parent: "MCP-Server"
nav_order: 2
translated_from: 59b89ee86e8600d66e8b6d9433741ed9199b3848
---

# Tools
{: .no_toc }

Die Tools, mit denen ein Agent Formulare ausfüllt, genehmigt und erneut startet
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Der MCP-Server bietet bis zu 15 Tools an. Sechs werden jedem Benutzer angeboten; die anderen folgen den Rollenoptionen des Benutzers, sodass einem Benutzer ohne eine Option deren Tools gar nicht erst angeboten werden:

| Tool | Was es tut | Angeboten mit |
|---|---|---|
| `list_forms` | Die Formulare, die der Benutzer verwenden darf: Name, Beschreibung, Kategorien und `enableForChat` (ob der Chat-Assistent es anbietet). | immer |
| `get_form` | Die vollständige Definition eines Formulars. Jedes Feld trägt zusätzlich `dynamic` (aus einem Ausdruck oder einer Abfrage ausgewertet) und `dependsOn` (die Felder, die es liest). | immer |
| `resolve_field` | Wertet das Formular für die bisher ausgefüllten Werte aus. Siehe unten. | immer |
| `launch_job` | Startet das Formular mit den angegebenen Werten, genau wie eine Übermittlung im Browser. Gibt die Job-ID zurück. | immer |
| `relaunch_job` | Startet einen Job erneut, mit einigen geänderten Feldern. Siehe unten. | immer |
| `get_job` | Status und Ausgabe eines Jobs (`tail` begrenzt die Ausgabe auf die letzten Zeilen). | immer |
| `plan_job` | Führt das Formular einmal später aus, als der Benutzer: was **Später ausführen (einmalig)** im Formular tut. | `allowPlannedJobs` |
| `create_schedule` | Legt einen Zeitplan an, wiederkehrend (`cron` oder `rrule`) oder einmalig (`one_time_run`), wie unter **Jobs > Geplant**. | `allowScheduledJobs` |
| `list_schedules` | Die Zeitpläne, die der Benutzer sehen darf: alle mit `allowScheduledJobs`, sonst die Läufe, die er geplant hat. | `allowPlannedJobs` oder `allowScheduledJobs` |
| `get_schedule` | Ein Zeitplan, mit seinen Extra-Variablen (geheim aussehende maskiert) und der Ausgabe seines letzten Laufs. | `allowPlannedJobs` oder `allowScheduledJobs` |
| `delete_schedule` | Bricht einen geplanten Lauf ab oder löscht einen Zeitplan, den der Benutzer sehen darf. | `allowPlannedJobs` oder `allowScheduledJobs` |
| `list_stored_jobs` | Die [gespeicherten Jobs](../jobs/stored-jobs.html), die der Benutzer sehen darf, geteilte eingeschlossen, ohne ihre Werte. | `allowStoredJobs` |
| `get_stored_job` | Ein gespeicherter Job mit seinen Werten, über `id` oder über `form` und `name` unter den eigenen des Benutzers. Die Passwortfelder des Formulars werden weggelassen, und Werte, die nach einem Secret aussehen, werden maskiert. | `allowStoredJobs` |
| `store_job` | Speichert Werte eines Formulars unter einem Namen, wie **Speichern** im Formular. | `allowStoredJobs` |
| `delete_stored_job` | Löscht einen der eigenen gespeicherten Jobs des Benutzers; mit `showSettings` den eines beliebigen Benutzers. | `allowStoredJobs` |

`launch_job`, `relaunch_job` und `plan_job` nehmen `verbose: true`, um den Job im ausführlichen Modus laufen zu lassen, was die Rollenoption `allowVerboseMode` braucht. Mit [`MCP_READ_ONLY`](setup.html#limiting-what-agents-can-do) werden die Tools, die starten, planen oder ändern (`launch_job`, `relaunch_job`, `plan_job`, `create_schedule`, `delete_schedule`, `store_job` und `delete_stored_job`), nicht angeboten.

Ab 7.13.0 nehmen sie auch `check: true`, um den Job im [Check-Modus](../jobs/actions.html#check-mode) laufen zu lassen, einem Probelauf, was die Rollenoption `allowCheckMode` braucht. Es gehört nicht zum `payloadHash`. `relaunch_job` auf einen Job, der im Check-Modus lief, ist ohne Nachfrage ein Probelauf, und `get_job` antwortet mit `check_mode`.

Es gibt kein Tool, um beliebige Ausdrücke, Abfragen, Playbooks oder Extravars auszuführen. Ausdrücke und Abfragen laufen immer nur so, wie das Formular sie definiert.

Der [Chat-Assistent](../chat) verwendet diese Tools ebenfalls, mit einer Schaltfläche **Starten** anstelle von `launch_job`.

---

## Ein Formular ausfüllen

Rufen Sie `resolve_field` mit dem Formularnamen und den bisherigen Werten auf, und erneut nach jeder Antwort. Es arbeitet sich in Abhängigkeitsreihenfolge durch die Felder und meldet für jedes:

- `status`: `resolved`, `waiting` (mit `waitingFor`), `hidden` oder `error` (das Feld fällt auf seinen Standard zurück);
- `value`, `default` und, für Auswahlfelder, `options` (höchstens `maxOptions`, Standard 200);
- `needsInput`: ein Pflichtfeld ohne Wert oder eine Auswahl, die noch auf `__auto__` steht;
- `validationErrors`: die Regeln, die der Wert verletzt, als `[{type, description}]`, mit der Meldung des Browsers.

Für das ganze Formular listen `missing` und `invalid` auf, was noch zu beheben ist; `launch_job` lehnt es ab, bis `complete` true ist.

Die Validierung ist der eigene Code des Browsers, geteilt mit der [Start-Validierung](../launch-validation). Versteckte Felder werden nicht validiert, und ein leeres optionales Feld ist gültig.

### Wizard-Formulare

Ab 7.4.0 lässt sich auch ein [Wizard-Formular](../forms/wizard.html) ausfüllen und starten, Schritt für Schritt, wie der Browser es durchläuft:

- `get_form` listet seine `steps` der Reihe nach auf, jeden mit seinem `name`, ob er `optional` ist, seinem `when` und seinen Feldern.
- `values` enthält die Werte pro Schritt: `{ "<step>": { "<field>": "value" } }`. Felder und Fehler kommen als `<step>.<field>` benannt zurück.
- `skipped` lässt optionale Schritte aus: `{ "<step>": true }`. Ein nicht übersprungener Schritt muss vollständig sein.

`resolve_field`, `launch_job`, `plan_job` und `store_job` nehmen beide an; `relaunch_job` nimmt die zu ändernden `values` an, pro Schritt.

---

## Zeitpläne und geplante Läufe

`plan_job` nimmt dieselben `form`, `values` und `expectedPayloadHash` wie `launch_job`, mit einem `name` für den Lauf und `run_at`, einer ISO-8601-Zeit mit ihrem Offset oder `Z` (`2026-10-15T22:00:00+02:00`); eine Zeit ohne Zone wird abgelehnt. Die Werte werden jetzt aufgelöst und validiert und beim Auslösen des Laufs erneut geprüft, wie bei einem [geplanten Lauf](../jobs/schedules/planned-runs.html) im Browser. Die Antwort gibt die Laufzeit in UTC und nach der Uhr der App an.

`create_schedule` nimmt ein `form`, einen `name`, genau eine Zeitsteuerung und die `extraVars`, die der Job bekommt. Die Zeitsteuerung ist `cron` (fünf Felder, etwa `0 22 * * 1-5`), `rrule` (eine [Wiederholungsregel](../jobs/schedules/timing.html#recurrence-rules) in einer Zeile) oder `one_time_run` (der Zeitpunkt seines einzigen Laufs, eine ISO-8601-Zeit mit Offset oder `Z`); `run_at`, sein Name vor 7.8.0, ist veraltet und wird in 8 entfernt. Ab 7.8.0 nimmt es auch das [Ende](../jobs/schedules/timing.html#the-end-of-a-schedule) des Zeitplans: `ends` (`never`, `date` oder `count`), `end_at`, `end_count` und `end_action` (`disable` oder `remove`), oder `remove_after_run` für einen einmaligen Zeitplan. Ein solcher Zeitplan läuft als `Schedule Service`, ohne die Validierung des Formulars; um ein Formular einmal als der Benutzer auszuführen, verwenden Sie `plan_job`. Zeitplannamen sind eindeutig.

---

## Gespeicherte Jobs

Ein gespeicherter Job sind die unter einem Namen gespeicherten Werte eines Formulars; die Tools arbeiten auf denselben gespeicherten Jobs wie der Browser.

`list_stored_jobs` listet die eigenen gespeicherten Jobs des Benutzers und ab 7.5.0 die mit ihm geteilten auf, oder die aller für einen Benutzer mit `showSettings`, mit ihrem Namen, ihrer Beschreibung, ihrem Formular, ihrer Erstellung und ihrem Ablauf, und ab 7.7.0 mit ihrer letzten Verwendung (`lastUsedAt`) und ihren Tagen ohne Nutzung bis zur Entfernung. Einer, der als `usable` markiert ist (ein eigener des Benutzers oder ein geteilter, zu einem Formular, das er starten darf), lässt sich als `storedJob` (`{ "id": 7 }` oder `{ "name": "..." }` unter den eigenen des Benutzers für dieses Formular) an `resolve_field`, `launch_job` oder `plan_job` übergeben: Seine Werte sind der Ausgangspunkt, und `values` werden darübergelegt. Passwortfelder werden nicht gespeichert, geben Sie sie daher in `values` an. `launch_job` und `plan_job` aus einem gespeicherten Job brauchen den `expectedPayloadHash`, den `resolve_field` dafür zurückgegeben hat, und `resolve_field` lehnt `storedJob` zusammen mit `subform` ab.

`store_job` nimmt das `form`, einen `name`, der unter den gespeicherten Jobs des Benutzers für dieses Formular eindeutig ist, die `values` und optional eine `description`, ein `expires_at` (ISO 8601 mit seinem Offset oder `Z`) und ab 7.7.0 `unused_days` (höchstens `STORED_JOB_UNUSED_DAYS`, wenn es gesetzt ist). Seine Antwort sagt, welche Passwortfelder weggelassen wurden. Ein `launch_job` oder `plan_job` mit einem gespeicherten Job zählt als [Verwendung](../jobs/stored-jobs/runs.html) davon.

---

## Werte übergeben

Übergeben Sie `field`, um nur dieses Feld und das, wovon es abhängt, aufzulösen. Für eine Listenzeile oder einen Wizard-Schritt übergeben Sie `subform` (und optional `parent`, die Werte des übergeordneten Formulars).

Senden Sie Werte so, wie der Browser sie hält. Ein Auswahlfeld akzeptiert auch einen Teildatensatz oder seinen `valueColumn`-Wert (`"vol1"`), und ein Array, wenn es `multiple` ist. Berechnete Felder ignorieren gesendete Werte, sofern sie nicht `editable` sind.

---

## Genau die Payload genehmigen

Wenn das Formular vollständig ist, gibt `resolve_field` auch zurück, was `launch_job` übermitteln wird:

- `modeledExtravars`: die Extravars, nachdem `model`, `valueColumn` und `output` angewendet wurden, mit maskierten Passwortfeldern;
- `credentials`: die AnsibleForms-Anmeldedaten, die der Job verwenden wird (Namen, keine Secrets);
- `payloadHash`: ein SHA-256-Hash aus dem Formularnamen, den echten Extravars und den Anmeldedaten.

Zeigen Sie `modeledExtravars` dem Bediener und übergeben Sie den `payloadHash`, den er genehmigt hat, an `launch_job` als `expectedPayloadHash`. Der Start löst das Formular erneut auf und wird abgelehnt, wenn die Payload abweicht, zum Beispiel weil eine Abfrage jetzt anders antwortet. `ansibleforms_user`, `__jobid__` und `__verbose__` werden beim Start hinzugefügt und gehören nicht zum Hash.

`launch_job` prüft nur die Payload. Eine Bearbeitung des Formulars, die die Payload gleich lässt, lehnt den Start nicht ab. Jede Antwort von `resolve_field` trägt außerdem einen `formFingerprint`, einen SHA-256-Hash der Formulardefinition: um einen Start nach jeder Bearbeitung des Formulars abzulehnen, vergleichen Sie ihn selbst, bevor Sie `launch_job` aufrufen, wie es die Schaltfläche **Starten** des Chat-Assistenten tut.

---

## Erneut starten mit Änderungen

`relaunch_job` nimmt eine Job-`id` und `values`: nur die zu ändernden Felder, als Rohwerte. `values` wird über die Werte gelegt, mit denen der Job ursprünglich gestartet wurde, und das Ergebnis wird genau wie bei `launch_job` aufgelöst und validiert, Listenzeilen eingeschlossen, und dann als neuer Job von Ihnen gestartet (`ansibleforms_user` sind Sie, nicht der ursprüngliche Absender). Datei-Uploads aus dem ursprünglichen Job werden wiederverwendet.

Ohne `values` ist es ein erneuter Start **so, wie der Job lief**: Seine gespeicherten Extravars werden auf dem Server wieder abgespielt, Passwörter eingeschlossen (die Vorschau maskiert sie). Steht das Formular jedoch unter der Start-Validierung `enforce`, durchläuft der erneute Start dieselbe Prüfung wie ein erneuter Start mit Änderungen.

**Passwörter werden nie mit den Feldwerten gespeichert**, daher wird ein erneuter Start, der die Prüfung durchläuft, abgelehnt, wenn das Formular ein Passwortfeld zeigt, auf oberster Ebene oder in einer Listenzeile (`unsupported`, mit den `passwordFields`). Ein Passwortfeld, das durch seine Abhängigkeiten verborgen ist, blockiert den erneuten Start nicht. Siehe [Start-Validierung](../launch-validation).

Rufen Sie es zuerst mit `preview: true` auf: Es gibt `modeledExtravars` (Passwörter maskiert), `credentials` und einen `payloadHash` zurück, ohne zu starten. Bestätigen Sie sie mit dem Benutzer und rufen Sie es dann erneut mit `expectedPayloadHash` auf. Es gelten dieselben Berechtigungen wie für einen erneuten Start im Browser: Das Formular muss den erneuten Start erlauben, und Ihre Rollen brauchen die Option `allowJobRelaunch`. Ein Job ohne gespeicherte Formulardaten (gestartet, bevor es den erneuten Start gab, oder von einem Zeitplan) lässt sich nicht mit Änderungen erneut starten, ebenso wenig ein Wizard-Job, der seine Schritte nicht gespeichert hat (gestartet vor Version 7).

Die REST-API bietet dasselbe über `POST /api/v2/job/{id}/relaunch` mit dem Body `{ "values": { ... } }`; ohne Body spielt sie den Job so ab, wie er lief.

---

## Fehler

Ein abgelehnter Aufruf ist ein Tool-Fehler, dessen strukturierter Inhalt einen `code` und die Details trägt:

| Code | Wann |
|---|---|
| `form_incomplete` | `launch_job`, `plan_job` oder `relaunch_job` bei einem Formular, das nicht vollständig ist, mit `missing`, `invalid`, `waiting`, `validationErrors` und `rowErrors` |
| `payload_mismatch` | die Payload weicht von `expectedPayloadHash` ab, mit beiden Hashes |
| `access_denied` | die Rollen des Benutzers gewähren das Formular, den Job, den Zeitplan oder den gespeicherten Job nicht, oder den ausführlichen Modus oder den Check-Modus, oder der Server ist schreibgeschützt |
| `no_check_mode` | `check: true` bei einem Formular, dessen Produkt oder Vorlage keinen Check-Modus hat |
| `not_found` | kein solches Formular oder Unterformular, kein solcher Job, Zeitplan oder gespeicherter Job, oder einer, den der Benutzer nicht sehen darf |
| `conflict` | der Name eines Zeitplans oder eines gespeicherten Jobs ist bereits vergeben |
| `unsupported` | ein Unterformular für sich allein, ein Dateifeld oder ein `relaunch_job`, das ein angezeigtes Passwortfeld bräuchte oder die Schritte eines Wizard-Jobs, der sie nicht gespeichert hat |
| `no_form_data` | `relaunch_job` mit Änderungen für einen Job, der keine Formularwerte gespeichert hat, etwa einen von einem Zeitplan gestarteten; starten Sie ihn stattdessen ohne Änderungen erneut |
| `invalid_request` | eine Anfrage, die der Server als fehlerhaft ablehnt |
| `internal_error` | alles andere |
