---
layout: default
title: "Im Designer bearbeiten"
nav_order: 3
translated_from: 47a04052e34fec221e7af197577fd25a8121feb3
---

# Im Designer bearbeiten
{: .no_toc }

Einen Workflow zeichnen und ausprobieren, ohne etwas auszuführen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Der Bereich Workflows

**Designer > Workflows** listet die Workflow-Dateien in einem Datei-Explorer auf, mit den Tabs YAML, Visuell und Vorschau, die jeder Bereich des [Designers](../designer/) hat.

- **Neuer Workflow** in der Werkzeugleiste erstellt eine Workflow-Datei mit einem leeren Workflow als Ausgangspunkt.
- **YAML** zeigt die Datei so, wie sie geschrieben ist. Kommentare und die Reihenfolge der Schlüssel bleiben auch in den anderen Tabs erhalten.
- **Visuell** zeichnet jeden Workflow der Datei als Graph, mit Name und Beschreibung darunter. Eine Datei mit zwei Workflows zeigt beide untereinander, jeden mit **Workflow entfernen**.
- **Vorschau** ist ein Probelauf des Workflows: siehe [Ausprobieren](#trying-it-out).

Probleme werden über dem Graph aufgelistet, jedes mit einem Link, der das YAML in der betreffenden Zeile öffnet: ein Link zu einem Knoten, den es nicht gibt, eine Schleife, ein Playbook, Inventar, Anmeldedaten, ein Runner oder Repository, die der Designer nicht kennt.

---

## Der Graph

Der Graph liest sich von links nach rechts, von **START** bis zu den letzten Knoten. Jeder Knoten zeigt seinen Bezeichner und darunter, was er ausführt; die Verbindungen sind danach eingefärbt, was sie auslöst, wie die Legende im Graph sagt: bei Erfolg, bei Fehler, immer und ab 7.12.0 bei Bedingung. Beim Überfahren zeigt eine bedingte Verbindung ihre Bedingung.

- **Klicken Sie auf START**, um einen ersten Knoten hinzuzufügen: einen Knoten ohne Eltern, der läuft, sobald der Workflow startet.
- **Klicken Sie auf einen Knoten**, um ihn zu bearbeiten.
- **Klicken Sie auf eine Verbindung**, um zu ändern, was sie auslöst, bei einer bedingten auch die Bedingung, oder um sie zu entfernen.

---

## Einen Knoten hinzufügen

Ein neuer Knoten wird mit einem Wizard hinzugefügt. Klicken Sie für den ersten auf START, oder auf einen Knoten und in seinem Tab **Danach** auf eine Schaltfläche unter **Mit einem neuen Knoten verbinden:**: **Bei Erfolg**, **Bei Fehler**, **Immer** oder **Bei Bedingung**.

1. **Was er ausführt**: der Bezeichner des Knotens, **Führt aus** (welche Art von Knoten es ist und, bei einem Playbook-Knoten, wo er läuft) und was er ausführt: ein Playbook oder eine Vorlage oder einen Job, einen Workflow, eine Genehmigung oder ein Repository. Eine Genehmigung hat **Zeitlimit (Sekunden)**, **Erforderliche Genehmigungen** und **Bei Zeitablauf**; die anderen haben die Bedingung (**Läuft, wenn**) und **Werte aus** (siehe [Eigene Schlüssel von AnsibleForms](file.html#ansibleforms-own-keys) und [Wo ein Knoten läuft](#where-a-node-runs)).
2. **Wie er läuft**, bei einem Knoten, der ein Playbook, eine Vorlage oder einen Job ausführt: die Ausführungseinstellungen (siehe [die Workflow-Datei](file.html#run-settings)). Das sind bei einem Playbook-Knoten das **Repository**, aus dem sein Playbook läuft (bei mehreren Playbook-Repositories; **Repository dieses Workflows (name)** ist das, in dem die Workflow-Datei liegt), das Inventar, die Anmeldedaten, das Limit, die Tags, die Ausführlichkeit, Check- und Diff-Modus.
3. **Wohin er führt**: der Knoten, nach dem er läuft, bei welchem Ergebnis, mit der Bedingung einer Verbindung **Bei Bedingung**, und **Alle Eltern müssen zusammenlaufen**.

**Erstellen** fügt den Knoten in das YAML ein.

---

## Wo ein Knoten läuft

**Führt aus** sagt in einer einzigen Liste, was ein Knoten ausführt und wo: **Playbook auf einem AnsibleForms-Runner**, **Vorlage auf AWX**, **Vorlage auf Semaphore**, **Job auf Rundeck**, **Job auf Jenkins**, dann **Workflow**, **Genehmigung** und **Repository-Pull**.

| Führt aus | Das Feld darunter | Runner |
|---|---|---|
| **Playbook auf einem AnsibleForms-Runner** | **Playbook**: ein Playbook des Designers | **Der Standard-Runner** oder ein AnsibleForms-Runner nach Namen |
| **Vorlage auf AWX** (AAP und Ascender eingeschlossen) | **Vorlage**: der Name der Vorlage, eingetippt | die AWX-Runner, jeder mit seiner Variante |
| **Vorlage auf Semaphore** | **Vorlage**: der Name der Vorlage, eingetippt | die Semaphore-Runner |
| **Job auf Rundeck** | **Job**: der Name des Jobs, eingetippt | die Rundeck-Runner |
| **Job auf Jenkins** | **Job**: der Name des Jobs, eingetippt | die Jenkins-Runner |

- **Playbook auf einem AnsibleForms-Runner** wird immer angeboten, die anderen nur, wenn die Instanz einen [Runner](../runners.html) dieses Typs hat.
- **Runner** listet nur die Runner dieses Typs auf, der Standard-Runner ist markiert und vorausgewählt (oder der erste nach Namen).
- Wenn Sie einen anderen Ort wählen, wird geleert, was der Knoten ausführt, sodass es neu gewählt wird.
- Ein Knoten, dessen Runner der Designer nicht kennt, zeigt **Vorlage oder Job auf** diesem Runner.

Die Workflow-Datei ändert sich nicht: Ein solcher Knoten ist ein `job_template`-Knoten mit einem `runner:` (siehe [Eigene Schlüssel von AnsibleForms](file.html#ansibleforms-own-keys)).

---

## Einen Knoten bearbeiten

Ein Klick auf einen Knoten öffnet seinen Dialog, in vier Tabs, drei bei einem Knoten, der weder Playbook noch Vorlage noch Job ausführt:

| Tab | Was er enthält |
|---|---|
| **Was er ausführt** | Der Bezeichner, **Führt aus**, was er ausführt, der Runner eines Playbooks, einer Vorlage oder eines Jobs, **Läuft, wenn** und **Werte aus**; bei einer Genehmigung ihr Zeitlimit und ihre erforderlichen Genehmigungen |
| **Wie er läuft** | Die Ausführungseinstellungen, mit dem **Repository** eines Playbook-Knotens; Anmeldedaten werden aus einer Liste gewählt und dabei direkt hinzugefügt |
| **Läuft nach** | Die Verbindungen in den Knoten hinein, und **Alle Eltern müssen zusammenlaufen** |
| **Danach** | Die Verbindungen aus ihm heraus, mit **Mit einem vorhandenen Knoten verbinden:** und **Mit einem neuen Knoten verbinden:** |

**In YAML zeigen** öffnet das YAML am Knoten, und **Knoten entfernen** entfernt ihn mit seinen Verbindungen. Jede Änderung wird sofort ins YAML geschrieben; **Speichern** speichert die Datei.

---

## Ausprobieren

Der Tab **Vorschau** spielt den Workflow durch, ohne etwas zu starten, nach den Regeln von AWX. Jeder Knoten beginnt als Erfolg. Klicken Sie auf einen Knoten, damit er fehlschlägt, und erneut, damit er gelingt; der Graph zeigt dann, welche Knoten laufen würden, welche nicht laufen würden und ob der Workflow fehlschlagen würde. Eine bedingte Verbindung beginnt als nicht zutreffend; klicken Sie darauf, um sie auf **trifft zu** und zurück zu schalten. **Zurücksetzen** lässt alle Knoten wieder gelingen.
