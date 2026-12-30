---
layout: default
title: "Job-Aktionen"
parent: "Jobs"
nav_order: 4
translated_from: 9acb0180b32f743a682431307259023dc8686b28
---

# Job-Aktionen
{: .no_toc }

Einen Job starten, abbrechen, neu starten, genehmigen oder ablehnen und löschen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Einen Job starten

Jeder Job beginnt mit einem Formular. Öffnen Sie es auf der Seite **Formulare**, füllen Sie die Felder aus und klicken Sie auf **Senden** (Schritt für Schritt unter [Ein Formular starten](../launching-a-form.html)):

1. Das Formular wird im Browser validiert, und die Feldwerte werden an den Server gesendet.
2. Der Server erstellt den Job und gibt seine Nummer zurück; die [`onSubmit`](../forms/job-status-action.html)-Aktionen des Formulars laufen.
3. Die Ausgabe des Jobs erscheint unter dem Formular und wird alle zwei Sekunden aktualisiert, bis der Job endet.

Der Job erscheint auch auf der Seite **Jobs**, wo Sie ihn später verfolgen können.

### Wer ein Formular starten kann

Ein Formular wird für Benutzer aufgelistet und kann von ihnen gestartet werden, die eine der [Rollen](../repositories/roles.html) in seiner Liste `roles` haben. Die Rolle `default`, die jeder Benutzer hat, macht ein Formular für alle verfügbar, die sich anmelden können.

### Vor dem Senden

Die Leiste über den Feldern bietet einige Werkzeuge, jedes nur sichtbar, wenn Ihre Rolle es erlaubt:

| Schaltfläche | Was sie macht | Rollenoption |
|---|---|---|
| **Verlauf** | Zeigt, wie lange das Formular meist dauert, wie oft es gelingt und seine letzten Ausführungen, ab 7.14.0 (siehe [Verlauf des Formulars](#form-history)) | keine |
| **Extra-Variablen** | Zeigt eine Vorschau der Extravars, die der Job erhalten wird, während Sie die Felder ausfüllen | `showExtravars` |
| **verbose** | Führt den Job im Verbose-Modus aus | `allowVerboseMode` |
| **check mode** | Führt den Job als Probelauf aus, ab 7.13.0 (siehe [Check-Modus](#check-mode)) | `allowCheckMode` |
| **Aus Speicher laden** | Füllt die Felder aus einem [gespeicherten Job](stored-jobs.html) | `allowStoredJobs` |
| **Neu laden** | Lädt das Formular erneut, mit seinen Standardwerten | keine |

### Verlauf des Formulars

Ab 7.14.0 öffnet die Schaltfläche **Verlauf** neben **Favorit** eine Karte, die zeigt, wie die Ausführungen des Formulars verlaufen sind:

* **Dauert meist**: der Median der Dauer seiner letzten 50 erfolgreichen Ausführungen, ab der ersten angezeigt. Die Zeit, in der eine Ausführung pausiert war oder auf eine Genehmigung wartete, zählt nicht, und ein Workflow mit eigenen Genehmigungen wird ausgelassen.
* **Erfolgsquote**: wie viele seiner Ausführungen erfolgreich waren, über die Tage, die Jobs aufbewahrt werden ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Letzte Ausführungen**: die letzten fünf, die Sie sehen dürfen, jede führt zu ihrem Job, und **Alle Ausführungen in Jobs anzeigen** für die übrigen. Eine Rolle ohne `showJobs` sieht sie nicht.

Die beiden Werte zählen die Ausführungen aller Benutzer, ohne jemanden zu nennen, und lassen die Ausführungen im [Check-Modus](#check-mode) aus.

### Check-Modus

Ab 7.13.0 führt der Schalter **check mode** rechts neben **verbose** das Formular als Probelauf aus: Es wird nichts geändert, und die Ausgabe zeigt den Diff dessen, was sich ändern würde.

* **Wo er gilt**: für **Senden**, **Später ausführen (einmalig)** und **Planen (wiederkehrend)**, wo dann jeder Lauf des Zeitplans ein Probelauf ist. Auch jeder Schritt eines Multisteps und jeder Knoten eines Workflows ist ein Probelauf, ein Projektknoten aktualisiert sein Repository aber trotzdem.
* **Wo nicht**: Der Schalter ist deaktiviert, mit dem Grund als Tooltip, bei Rundeck und Jenkins, bei Workflow-Vorlagen von AWX, bei AWX-Vorlagen ohne **Prompt on launch** für den Jobtyp und bei Semaphore-Vorlagen, die nicht von Ansible sind. Ein dort trotzdem angeforderter Probelauf wird abgelehnt oder schlägt fehl; er wird nie zu einem echten Lauf.
* **Wenn das Formular entscheidet**: Ein Formular mit `check: true` oder einem Feld `__check__` zeigt den Schalter nicht.
* **Woran man ihn erkennt**: Die Seite des Jobs zeigt ein Abzeichen **Check-Modus**, und die Jobliste ergänzt den Job-Typ um `(Check)`.

### Auswahl beim Start

Ein Formular kann seine Benutzer beim Start einige Ansible-Optionen wählen lassen, indem es ein Feld mit einem reservierten Namen deklariert. Der Wert des Felds überschreibt dann die eigene Einstellung des Formulars:

| Feldname | Überschreibt | Typischer Feldtyp |
|---|---|---|
| `__check__` | Check-Modus, ein Probelauf, der nichts ändert | `checkbox` |
| `__diff__` | Diff-Modus, der zeigt, was sich ändern würde | `checkbox` |
| `__limit__` | Die Hosts, auf denen das Playbook läuft | `text` oder `enum` |
| `__tags__` | Die auszuführenden Tags | `text` oder `enum` |
| `__inventory__` | Das Inventar | `enum` |
| `__playbook__`, `__template__` | Das Playbook oder die AWX-/AAP-Vorlage | `enum` |

Zum Beispiel ein Formular, das einen Probelauf und eine Host-Begrenzung anbietet:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

Der Server akzeptiert diese Namen nur von einem Formular, das sie als Felder deklariert, sodass ein Start über die API sie nicht eigenmächtig hinzufügen kann. Die Eigenschaften, die sie überschreiben, sind bei [Ansible-Formulare](../forms/ansible.html) und [AWX-Formulare](../forms/awx.html) beschrieben. Ab 7.13.0 ist `__check__: true` die Ausnahme: Bei einem Formular ohne dieses Feld fordert es den [Check-Modus](#check-mode) an.

### Was einen Start aufhalten kann

Ein Start wird nicht immer sofort zu einem laufenden Job:

* **Ungültige Felder** : Das Formular wird nicht abgesendet, und jedes Feld, das seine Validierung nicht besteht, zeigt den Grund. Mit [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid) ist **Senden** deaktiviert, bis sie gültig sind (ab 7.13.0).
* **Start-Validierung** : Mit der [Start-Validierung](../launch-validation/) auf `enforce` prüft der Server die Werte erneut und lehnt einen Start ab, der die Regeln des Formulars verletzt.
* **Genehmigung** : Ein Formular mit einem [Genehmigungspunkt](../forms/approval.html) erstellt den Job, der dann im Status `approve` wartet; siehe [Einen Job genehmigen oder ablehnen](#approve-or-reject-a-job).

Wenn der Job endet, senden die [Benachrichtigungen](../notifications/jobs.html) des Formulars ihre Mails und Kanalnachrichten, und seine Aktionen bei Jobstatus laufen.

### Andere Wege, einen Job zu starten

Ein Formular kann einen Job auch starten, ohne dass eine Person auf **Senden** klickt:

| Gestartet von | Wie | Seite |
|---|---|---|
| Später ausführen oder ein Cron-Zeitplan | **Später ausführen (einmalig)** oder **Planen (wiederkehrend)** neben **Senden** | [Zeitpläne](schedules.html) |
| Ein Skript oder eine Pipeline | `POST /api/v2/job` mit einem API-Token | [Jobs über die REST-API](../api/jobs.html) |
| Ein KI-Agent | Das Tool `launch_job` des MCP-Servers | [MCP-Tools](../mcp/tools.html) |
| Eine Unterhaltung | Der Chat-Assistent füllt das Formular aus und startet es | [Chat-Assistent](../chat/) |
| Ein früherer Job | **Neu starten**, siehe unten | [Einen Job neu starten](#relaunch-a-job) |

---

## Einen Job abbrechen

**Abbrechen** im Zeilenmenü (⋮) der Liste oder **Job abbrechen** auf der Seite des Jobs stoppt einen Job mit Status `running` oder `paused` und ab 7.14.0 einen Workflow, der an einem seiner Genehmigungsknoten wartet. Nach Ihrer Bestätigung markiert AnsibleForms den Job zum Abbruch:

* **Ein Playbook**: Der [AnsibleForms-Runner](../rte/runner/) stoppt den Container des Jobs, der Node-Runner den Prozess des Playbooks mit seinen Forks, und der Job endet `aborted` (`Playbook was aborted by the operator`). Ein Job, der noch auf einen Runner wartet, wird abgebrochen, bevor er startet.
* **Ein Vorlagen-Job** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms bittet den Runner, den Job abzubrechen oder zu stoppen, und der Job endet als `aborted`. Lehnt der Runner ab, zeigt die Ausgabe `Abort request denied`, gefolgt von `reverting abort request`, und der Job läuft weiter. Ein Jenkins-Build, der noch in der Warteschlange steht, wird daraus entfernt.
* **`workflow`**: Die laufenden Knoten-Jobs werden abgebrochen, und es startet nichts mehr (siehe [Einen Workflow ausführen](../workflows/running.html#abort)).
* **`multistep`**: Der gerade laufende Schritt wird ebenfalls abgebrochen, die noch nicht gestarteten Schritte werden übersprungen (`skipping: [Abort is requested]`), und der Hauptjob endet als `aborted`.

Sie können Ihre eigenen Jobs abbrechen; ein Admin oder ab 7.3.0 ein Benutzer, dessen Rolle `manageAllJobs` setzt, kann jeden Job abbrechen. `showAllJobLogs` lässt einen Benutzer die Jobs anderer Benutzer sehen, aber nicht abbrechen.

Ein Formular mit `abortable: false` verhindert, dass seine Jobs abgebrochen werden. Ab 7.14.0 gilt das überall und für alle außer Admins: Niemand sonst hat eine Schaltfläche **Abbrechen**, und die API verweigert es mit `403`, auch einer Rolle mit `manageAllJobs`. Bis 7.13 blendete es nur die Schaltfläche auf der eigenen Seite des Formulars aus. Es entscheidet das Formular, wie es jetzt ist, auch für einen laufenden Job, und die Jobs eines entfernten oder umbenannten Formulars werden wie üblich abgebrochen. Das [Zeitlimit eines pausierten Jobs](pausing.html#the-pause-time-limit) gilt weiterhin.

---

## Einen Job neu starten

**Neu starten** im Zeilenmenü (⋮) der Liste oder **Job neu starten** auf der Seite des Jobs startet einen neuen Job aus einem beendeten. Es wird bei jedem Job angeboten, der nicht `running` oder `paused` ist und nicht auf eine Genehmigung wartet, für Benutzer, deren Rolle die Rollenoption `allowJobRelaunch` setzt. Auf der Seite des Jobs ist **Job neu starten** eine einfache Schaltfläche, oder eine geteilte Schaltfläche mit Pfeil wie **Senden** des Formulars, wenn der Job eine zweite Wahl bietet: [auf seinen fehlgeschlagenen Hosts](#relaunch-on-the-failed-hosts) oder [ab seinem fehlgeschlagenen Knoten](#relaunch-from-the-failed-node). Ihr Hauptteil ist immer der vollständige Neustart, und das Zeilenmenü der Liste bietet nur den vollständigen Neustart.

Der Dialog bietet:

* **Neu starten**: Führt den Job erneut mit den Werten aus, mit denen er lief, als neuen Job unter Ihrem Namen.
* **Verbose-Modus**: Startet im Verbose-Modus neu; sichtbar mit der Rollenoption `allowVerboseMode`.
* **Werte vor dem Neustart bearbeiten**, dann **Bearbeiten und neu starten**: Öffnet das Formular mit den Werten des Jobs vorausgefüllt, sodass Sie sie vor dem Absenden ändern können.

Ab 7.13.0 wird ein Job, der im [Check-Modus](#check-mode) lief, auch als Probelauf neu gestartet, und **Bearbeiten und neu starten** öffnet das Formular mit eingeschaltetem **check mode**: Schalten Sie ihn dort aus, um das Formular wirklich auszuführen.

Der Build einer Ausführungsumgebung lässt sich nur von der Seite seines Jobs neu starten und braucht stattdessen die Rollenoption `allowRteBuild`.

Ein Neustart setzt außerdem voraus, dass das Formular ihn erlaubt (`allowRelaunch`, standardmäßig true) und dass der Job **Ihr eigener** ist, es sei denn, Sie sind Admin oder haben ab 7.3.0 `manageAllJobs`; `showAllJobLogs`, womit sich bis 7.2 jeder Job neu starten ließ, reicht dafür nicht mehr. Ab 7.12.0 ist die Schaltfläche ausgegraut, wenn das Formular es nicht erlaubt, nicht mehr existiert oder für Sie nicht verfügbar ist, und sagt das beim Darüberfahren. Wie ein Neustart gegen die Regeln des Formulars geprüft wird und warum ein Formular mit einem Passwortfeld ihn ablehnen kann, ist unter [Neustarten](../launch-validation/relaunching.html) beschrieben.

### Auf den fehlgeschlagenen Hosts neu starten

Ab 7.7.0 kann ein Job, der auf einigen seiner Hosts fehlschlug, nur auf diesen Hosts erneut laufen, ohne die anderen anzurühren.

Der Pfeil von **Job neu starten** bietet dann **Auf allen Hosts**, den vollständigen Neustart, und **Auf fehlgeschlagenen Hosts (N)**, mit N den Hosts, bei denen ein Task fehlschlug oder die nicht erreichbar waren. Es wird bei einem beendeten Job dieser Arten angeboten:

| Job | Seine fehlgeschlagenen Hosts stammen aus | Der Neustart |
|---|---|---|
| Ein Playbook auf einem AnsibleForms-Runner | Dem Recap seiner [Ereignisse](following.html#recorded-events), sonst dem `PLAY RECAP` seiner Ausgabe | Ein neuer Job, auf diese Hosts begrenzt |
| Eine Job-Vorlage auf AWX, AAP oder Ascender | Den Host-Zusammenfassungen des Jobs auf diesem Runner | Der eigene Neustart des Produkts auf fehlgeschlagenen Hosts, auf dem Runner, auf dem der Job lief |

Ein Job, der auf einem Host lief oder auf jedem Host fehlschlug, behält die einfache Schaltfläche: Ein Neustart seiner fehlgeschlagenen Hosts wäre der vollständige Neustart. Ein Fehler, den `ignore_errors` durchgehen ließ oder den ein `rescue` behandelte, zählt nicht. Jenkins-, Semaphore- und Rundeck-Jobs, Workflow- und Multistep-Jobs sowie die Knoten-Jobs eines Workflows werden nicht auf ihren fehlgeschlagenen Hosts neu gestartet.

Der Neustart ist ein neuer Job mit denselben Werten wie der Job, aus dem er stammt:

* **Hosts**: nur die fehlgeschlagenen Hosts, innerhalb des eigenen Limits des Jobs; ein Neustart eines Neustarts bleibt innerhalb der Hosts des vorigen.
* **Prüfungen**: dieselbe Genehmigung, Start-Validierung und dieselben Berechtigungen wie der vollständige Neustart.
* **Dialog**: Er listet die Hosts vor Ihrer Bestätigung auf, ohne **Werte vor dem Neustart bearbeiten**.
* **Jobseite**: **Neustart von** verlinkt auf den Job, **erneut ab** zeigt **Fehlgeschlagene Hosts**, und **erneut ausgeführte Hosts** zählt sie; fahren Sie darüber, um ihre Namen zu lesen.
* **Ausgabe**: Sie beginnt mit einer Zeile wie `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

Ein fehlgeschlagener Host, dessen Namen Ansible als Muster lesen würde, etwa mit einem `*`, einem `~` oder einem `[`, wird beim Neustart ausgelassen, und die Ausgabe sagt es in einer `[WARNING]`-Zeile. Auf einem AnsibleForms-Runner erreichen die Hosts `ansible-playbook` als Limit-Datei, ein Host pro Zeile, sodass ein Hostname mit einem Komma oder einem Doppelpunkt ein einziger Host bleibt.

### Ab dem fehlgeschlagenen Knoten neu starten

Ab 7.7.0 kann ein fehlgeschlagener Workflow-Job ab dem Knoten, der fehlschlug, erneut laufen und behält, was die Knoten davor taten.

Der Pfeil von **Job neu starten** bietet dann **Ab dem ersten Knoten**, den vollständigen Neustart, und **Ab dem fehlgeschlagenen Knoten**. Welche Workflow-Jobs es anbieten:

| Workflow-Job | Ab dem fehlgeschlagenen Knoten |
|---|---|
| Ein AnsibleForms-[Workflow](../workflows/) | Die erfolgreichen Knoten werden übernommen, und der Lauf beginnt beim fehlgeschlagenen Knoten (oder den fehlgeschlagenen Knoten) |
| Ein Ascender-Workflow-Job | Der eigene Neustart der fehlgeschlagenen Knoten von Ascender, auf dem Runner, auf dem der Job lief |
| Ein AWX- oder AAP-Workflow-Job | Nicht angeboten: nur der vollständige Neustart |
| Ein [Multistep](../forms/multistep.html)-Job (veraltet) | Nicht angeboten: nur der vollständige Neustart |

Der neue Job durchläuft dieselbe Genehmigung, Start-Validierung und dieselben Berechtigungen wie der vollständige Neustart, und seine Seite zeigt bei **Neustart von** den Job, von dem er stammt, **Fehlgeschlagener Knoten** bei **erneut ab** und seine **ausstehenden Knoten**. Wann ein AnsibleForms-Workflow es anbietet und was übernommen wird, ist unter [Einen Workflow ausführen](../workflows/running.html#relaunch-from-the-failed-node) beschrieben.

### Mit vorausgefüllten Daten neu starten

**Bearbeiten und neu starten** öffnet das Formular mit dem URL-Parameter `prefillJobId`, den Sie auch in einem eigenen Link verwenden können:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

Das Formular lädt die mit Job `61` gespeicherten Feldwerte und zeigt `Formular mit den Daten des vorherigen Jobs #61 vorausgefüllt`. Das Absenden startet einen neuen Job, der wie jeder andere Start geprüft wird. Das Vorausfüllen folgt denselben Regeln wie ein Neustart:

* **Passwortfelder werden nie gespeichert**, also auch nie vorausgefüllt: Geben Sie sie erneut ein. Konstanten werden ebenfalls nicht gespeichert.
* Die Rollenoption `allowJobRelaunch` ist erforderlich, und der Job muss Ihr eigener sein (oder Sie sind Admin oder haben `manageAllJobs`).
* Ein Formular mit `allowRelaunch: false` kann weder neu gestartet noch vorausgefüllt werden:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

Ein Job aus der Zeit, bevor die Feldwerte gespeichert wurden, kann nicht vorausgefüllt werden, und das Formular zeigt stattdessen einen Fehler:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Einen Job genehmigen oder ablehnen

Ein Job mit einem [Genehmigungspunkt](../forms/approval.html) hält im Status `approve` an und wartet. Ab 7.3.0 haben ihn nur der Benutzer, der ihn gestartet hat, seine Genehmiger und die Benutzer, die jeden Job sehen dürfen, in ihrer Liste.

**Genehmigung prüfen** beantwortet sie: Klicken Sie auf die Zeile des Jobs, verwenden Sie ihr Zeilenmenü oder die Schaltfläche auf der Seite des Jobs. Angeboten wird es Admins und den Genehmigern des Jobs: den Rollen, die die Genehmigung nennt, und ab 7.12.0 ihren Gruppen, ihren Benutzern und deren [Vertretern](../profile/approvals/delegating.html). Der Dialog zeigt die Nachricht der Genehmigung mit den eingesetzten Werten des Jobs, das Formular, die Job-ID, wer ihn wann gestartet hat, und gegebenenfalls die bisherigen Genehmigungen und wann sie abläuft.

* **Genehmigen**: Der Job läuft weiter, und sein Status kehrt zu `running` zurück, sofern er nicht noch weitere Genehmiger braucht oder eine nächste Stufe hat.
* **Ablehnen**: Der Job endet als `rejected`, und seine Ausgabe vermerkt `rejected by <username>`. In einem [Workflow](../workflows/running.html#approvals) schlägt nur der Genehmigungsknoten fehl, und der Workflow läuft weiter.

Ab 7.12.0 können Sie einen Kommentar hinzufügen und aus Slack oder aus einer Nachricht in Teams, Telegram oder Ihrer Mail antworten: siehe [Eine Genehmigung beantworten](../profile/approvals/answering.html), wo auch steht, wer seinen eigenen Job nicht genehmigen darf.

Ein Job, der auf eine Genehmigung wartet, kann auf der Jobs-Seite weder neu gestartet noch gelöscht werden; genehmigen oder lehnen Sie ihn zuerst ab.

---

## Einen Job löschen

**Löschen** im Zeilenmenü (⋮) der Liste oder **Job löschen** auf der Seite des Jobs löscht einen Job mit seiner Ausgabe nach Ihrer Bestätigung. Das Löschen eines Multistep-Jobs löscht auch seine Schritte. Um mehrere Jobs auf einmal zu löschen, markieren Sie sie in der ersten Spalte der Liste und klicken Sie darüber auf **Löschen (n)**. Sie können Ihre eigenen Jobs löschen. Admins und ab 7.3.0 Benutzer mit der Rollenoption `manageAllJobs` können jeden Job löschen; `showAllJobLogs` kann das nicht mehr. Eine Rolle, die `allowJobDeletion: false` setzt, löscht gar keinen Job, nicht einmal die eigenen, sodass der Jobverlauf vollständig bleibt. Auf der Seite des Jobs ist die Schaltfläche ausgeblendet, solange der Job läuft oder abgebrochen wird (außer für Admins und `manageAllJobs`) und solange er auf eine Genehmigung wartet; in der Liste sind Menüeintrag und Kontrollkästchen für einen Job, den Sie nicht löschen können, ausgegraut.
