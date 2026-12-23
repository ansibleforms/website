---
layout: default
title: "Einen Job verfolgen"
parent: "Jobs"
nav_order: 3
translated_from: cdf23c719811e199019a670ce0458da3f18ab80a
---

# Einen Job verfolgen
{: .no_toc }

Live-Ausgabe, Extravars, Filter und Downloads
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Einen Job verfolgen

Ein Klick auf einen Job öffnet seine Seite: seine Nummer als Titel (**Job #73**), daneben seine Aktionen und darunter seine Ausgabe.

![Die Ausgabe eines Jobs](../assets/screenshots/job-output.jpg)

Ab 7.3.0 besteht die Seite aus Karten, und jede lässt sich unter ihrem Kopf einklappen:

| Karte | Was sie zeigt |
|---|---|
| **Zusammenfassung** | Das Formular, der Status und der Typ des Jobs als Kopf, darunter seine Fakten: was auf welchen Hosts lief, wer ihn gestartet hat und wann. Ein Job mit einer Genehmigung hat hier auch seine [Stufen und Stimmen](../profile/approvals/answering.html#who-voted) |
| **Workflow** | Bei einem Workflow-Job, auch einem Workflow-Job von AWX oder AAP, seinen Graph und seine Anzahl Knoten (siehe [Der Workflow-Graph](#the-workflow-graph)) |
| **Ausgabe** | Die Ausgabe des Jobs und ihre Werkzeugleiste |

Ein Job, der auf AWX, AAP, Ascender, Jenkins, Semaphore oder Rundeck lief, zeigt dort seine Nummer als Link zu seiner Seite in diesem Tool, geöffnet in einem neuen Tab. Der Link wird am Job gespeichert, sodass er auch funktioniert, wenn der Runner später umbenannt oder entfernt wird.

Die Seite aktualisiert sich live: Der Server sendet jedes Mal ein Ereignis, wenn ein Job gestartet wird, seinen Status ändert, Ausgabe schreibt oder gelöscht wird, und die Seite liest den Job erneut, sodass die Ausgabe wächst, während der Job sie schreibt. Die Jobliste aktualisiert sich auf dieselbe Weise.

Solange Sie am Ende der Ausgabe sind, folgt die Seite ihr nach unten, wenn neue Zeilen hinzukommen. Scrollen Sie nach oben, um eine frühere Zeile zu lesen, bleibt die Seite, wo Sie sind: **Zum Neuesten springen** erscheint dann über dem unteren Rand der Ausgabe und wird zu **Neue Zeilen**, sobald weitere hinzugekommen sind. Klicken Sie darauf oder scrollen Sie zurück ans Ende, um den neuen Zeilen wieder zu folgen. Die Ausgabe auf der Seite des Formulars nach **Senden** und das [Serverprotokoll](../production/logs.html) folgen ihren neuen Zeilen auf dieselbe Weise.

Die Werkzeugleiste der Ausgabe enthält:

| Schaltfläche | Was sie macht |
|---|---|
| **Extra-Variablen anzeigen** | Zeigt die Extravars, mit denen der Job lief, in einem Bereich über der Ausgabe, mit einem Umschalter **JSON** / **YAML** und **Kopieren** |
| **Artefakte anzeigen** | Zeigt die Artefakte des Jobs im selben Bereich (siehe unten) |
| **Parameter anzeigen** | Ersetzt bei einem Jenkins-Job **Extra-Variablen anzeigen**: die Werte, mit denen er lief, seine Build-Parameter |
| **Payload anzeigen** | Ersetzt bei einem Rundeck-Job **Extra-Variablen anzeigen**: die Payload, die ihm gesendet wurde |
| **Hosts und Tasks** | Zeigt die Hosts und Tasks eines Playbooks über seiner Ausgabe (siehe [Hosts und Tasks](#hosts-and-tasks)) |
| **Filter anwenden** | Blendet die Tasks aus, deren Name auf den Ausgabefilter passt; **Filter entfernen** zeigt sie wieder |
| **Ausgabe kopieren** | Kopiert die Ausgabe als reinen Text, mit oder ohne angewendeten Filter |
| **Ausgabe herunterladen** | Lädt die Ausgabe als `ansibleforms-job-<id>.txt` herunter |

**Artefakte anzeigen** wird für jeden Job angeboten, der kein Vorlagen-Job ist, etwa ein Playbook auf einem AnsibleForms-Runner oder ein Workflow (leer, wenn seine Playbooks keine Artefakte mit `set_stats` gesammelt haben), und für einen Vorlagen-Job, der auf AWX, AAP oder Ascender lief. Jobs von Semaphore, Rundeck und Jenkins haben keine Artefakte, daher wird es für sie nie angeboten.

Links in der Werkzeugleiste klappt die Schaltfläche **Alle einklappen** jeden Abschnitt der Ausgabe (jedes Play und jeden Task) ein und wird zu **Alle ausklappen**, das sie wieder aufklappt.

**Extra-Variablen anzeigen** setzt die Rollenoption `showExtravars` voraus und **Artefakte anzeigen** die Rollenoption `showArtifacts` (siehe [Rollenoptionen](../repositories/role-options.html)). Werte von Passwortfeldern und von Schlüsseln, die auf [`MASK_EXTRAVARS_REGEX`](../customization/security.html#env_MASK_EXTRAVARS_REGEX) passen, werden maskiert.

Der Filter wird über [`REGEX_FILTER_JOB_OUTPUT`](../customization/security.html#env_REGEX_FILTER_JOB_OUTPUT) gesetzt, standardmäßig `\[low\]`. Setzen Sie `[low]` in den Namen eines geschwätzigen Tasks, und **Filter anwenden** blendet diesen Task und seine Zeilen aus.

Die Seite eines Multistep-Jobs zeigt jeden Schritt unter dem Hauptjob, einen unter dem anderen, jeden unter einer Titelleiste wie **Schritt 1 · Prepare the server (Job-ID 98)** mit seinem Status. Klicken Sie auf einen Titel (oder drücken Sie darauf Enter oder Leertaste), um diese Ausgabe einzuklappen, und erneut, um sie aufzuklappen. AWX/AAP-Workflows zeigen auch den Status ihrer Knoten.

[Workflow](../workflows/running.html#the-job)-Jobs enthalten die Ausgabe jedes Knotens in ihrer eigenen, unter einem Banner `WORKFLOW NODE` pro Knoten; sie zeichnen ihren Graph live, und ein Klick auf einen Knoten öffnet seine Ausgabe.

---

## Einen Text in der Ausgabe finden

Ab 7.3.0 hat die Seite des Jobs in ihrer Titelzeile, links von den Aktionen des Jobs, ein Suchfeld, **In der Ausgabe suchen**. Jede Stelle, an der der Text in der Ausgabe vorkommt, wird hervorgehoben, unabhängig von Groß- und Kleinschreibung, und die Seite springt zur ersten. **Enter** geht zur nächsten, die stärker hervorgehoben wird, und die Werkzeugleiste zeigt, welche von wie vielen (**2 von 4**), oder **Nicht gefunden**. Die Suche klappt zuerst die Ausgabe und ihre Abschnitte auf, und während der Job läuft, werden auch die neuen Zeilen durchsucht, ohne dass die Seite springt.

---

## Durch eine lange Ausgabe navigieren

Ab 7.3.0 bietet eine lange Ausgabe, auf der Seite des Jobs und unter einem Formular nach **Senden**, folgende Wege hindurch:

| Element | Was es macht |
|---|---|
| Fixierte Köpfe | Der Kopf eines Abschnitts (ein Workflow-Knoten, das Playbook des Jobs, ein Schritt eines Multistep-Jobs) bleibt oben, während seine Zeilen vorbeiscrollen |
| **2 fehlgeschlagen** | Zählt die fehlgeschlagenen Tasks, ohne die Fehler, die Ansible ignorieren sollte; jeder Klick springt zum nächsten, aufgeklappt und hervorgehoben. Ohne fehlgeschlagene Tasks zählt **1 Fehler** stattdessen die Fehlerzeilen |
| Zeilennummern | Jede Zeilennummer verlinkt auf ihre Zeile, etwa `#L45` in der Adresse: Das Öffnen dieser Adresse scrollt zur Zeile und hebt sie hervor |
| Schaltflächen nach oben und unten | Erscheinen unten rechts, sobald die Seite gescrollt ist, um zum Anfang oder ans Ende zu gelangen |
| **Läuft** und **Abbrechen** | Während der Job läuft, bleibt eine Leiste mit seinem Status am unteren Fensterrand. **Abbrechen** dort stoppt den Job sofort, während **Job abbrechen** oben erst nachfragt |

---

## Task-Ergebnisse

Ab 7.3.0 öffnet die Ergebniszeile eines Hosts in der Ausgabe eines Playbooks dieses Ergebnis in einem Dialog **Ergebnis der Aufgabe**, wie in AWX. Die Zeile, der Ergebnisinhalt danach (`=> { ... }`) und der vor einem fehlgeschlagenen Ergebnis ausgegebene Fehler werden beim Darüberfahren als ein Block hervorgehoben, und ein Klick öffnet den Dialog. Das funktioniert auf der Seite des Jobs und unter einem Formular nach **Senden**, für die Jobs, die [Hosts und Tasks](#hosts-and-tasks) haben, da das Ergebnis aus denselben Ereignissen stammt. Der Dialog hat folgende Tabs:

| Tab | Was er zeigt |
|---|---|
| **Details** | Status, Host, Play, Aufgabe, Modul, Schleifenelement, Startzeit, Dauer, Rückgabecode und Meldung |
| **JSON** und **YAML** | Das gesamte Ergebnis des Moduls, farbig und mit nummerierten Zeilen |
| **Standardausgabe** und **Standardfehler** | `stdout` und `stderr` des Ergebnisses, sofern vorhanden |

Ab 7.5.0 wird das gesamte Ergebnis, und damit die Tabs **JSON**, **YAML** und die Ausgabe-Tabs, unabhängig von der Ausführlichkeit des Jobs gespeichert, wie in AWX; ein AnsibleForms-Runner älter als 7.5.0 speichert es nur im Verbose-Modus. Bei einer Task mit `no_log` zensiert Ansible das Ergebnis, die Argumente des Moduls (`invocation`) und die eigenen `_ansible*`-Schlüssel von Ansible werden weggelassen, Werte von Schlüsseln, die nach einem Secret aussehen, maskiert, und ein Ergebnis wird abgeschnitten, sobald es größer als 64 KB JSON ist.

---

## Der Workflow-Graph

Ab 7.3.0 verschiebt sich der Graph eines laufenden Workflows, um den laufenden Knoten im Blick zu behalten. Scrollen Sie den Graph weg, bleibt er, wo Sie ihn hingesetzt haben, mit einer Schaltfläche **Dem laufenden Knoten folgen**, um ihm wieder zu folgen. Das Darüberfahren über einen Knoten zeigt seine Karte mit dem vollständigen Namen und rückt den Knoten und seine Verbindungen in den Fokus, der Rest des Graphs wird abgeblendet. Der Graph lässt sich durch Ziehen verschieben und mit dem Mausrad oder seinen Schaltflächen **+** und **-** zoomen, hat die Schaltflächen **An Bildschirm anpassen** und **Vollbild**, und unter einem Formular nach **Senden** öffnet ein Klick auf einen Knoten seine Ausgabe wie auf der Seite des Jobs.

Ein Knoten, den ein [Neustart ab dem fehlgeschlagenen Knoten](../workflows/running.html#relaunch-from-the-failed-node) übernommen hat, ist ausgegraut, mit *aus dem vorherigen Lauf* als Status: Er hat in diesem Lauf keinen Job ausgeführt und daher keine Ausgabe zum Öffnen.

Ab 7.7.0 zeigt ein Ascender-Workflow-Job auch, was Ascender seinen Knoten hinzufügt ([#1082](https://github.com/ansibleforms/ansibleforms/issues/1082)):

| Ascender-Knoten | Im Graph | In der Ausgabe |
|---|---|---|
| Ein Knoten mit Wiederholungen | `↻ 1/3` nach seinem Status: die gemachten Wiederholungen, von denen, die er machen darf | Ein Block pro Versuch, jeder mit `Versuch 2 von 3` in seinem Kopf |
| Ein fehlgeschlagener Versuch mit noch ausstehender Wiederholung | **retrying**, nicht fehlgeschlagen, solange die Wiederholung aussteht | Der Block des fehlgeschlagenen Versuchs |
| Ein von einem Neustart übernommener Knoten | Ausgegraut, *aus dem vorherigen Lauf* | Ein Banner `carried over`, mit *aus dem vorherigen Lauf* in seinem Kopf |
| Ein als erfolgreich erzwungener Knoten | *erzwungener Erfolg*, und `Erzwungen: <reason>` auf seiner Karte beim Überfahren | |

---

## Hosts und Tasks

Seit 7.3.0 zeichnet ein Playbook-Job, der auf einem AnsibleForms-Runner ab 7.3.0 lief, neben seiner Textausgabe seine strukturierten Ereignisse auf: jedes Play, jeden Task und jedes Host-Ergebnis sowie das Recap. Ab 7.5.0 hat auch ein Job auf AWX, AAP oder Ascender sie. **Hosts und Tasks** in der Werkzeugleiste der Ausgabe zeigt sie in einem Bereich über der Ausgabe, auf der Seite des Jobs und unter einem Formular nach **Senden**. Es wird angeboten, sobald der Job Ereignisse hat, und der Bereich folgt dem Job, während er läuft:

| Ansicht | Was sie zeigt |
|---|---|
| **Task** | Die Hosts, jeder mit seinen Zählern (ok, changed, failed, unreachable, skipped, rescued, ignored), dann die Tasks nach Play, jeder mit seinen Ergebnissen und seiner Zeit oder *nicht ausgeführt*. Ein Klick auf einen Host zeigt nur seine Ergebnisse, ein Klick auf einen Task öffnet Ergebnis und Meldung jedes Hosts |
| **Zeitleiste** | Jeden Task als Balken, so lang wie sein langsamster Host gebraucht hat, mit seiner Zeit in Sekunden und der Gesamtzeit |

Die Textausgabe bleibt, wie sie ist. Auf einem AnsibleForms-Runner schreibt dessen eigenes Callback-Plugin `af_events` die Ereignisse, bei den anderen werden sie aus den eigenen Ereignissen des Jobs gelesen, sodass das Playbook keine Änderung braucht.
