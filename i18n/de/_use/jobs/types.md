---
layout: default
title: "Job-Typen"
parent: "Jobs"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Job-Typen
{: .no_toc }

Die Arten von Jobs und was jede ausführt
{: .fs-6 .fw-300 }

---

Der Job-Typ folgt dem `type` des Formulars, das den Job gestartet hat. Die Liste zeigt ihn wie unten, die Seite des Jobs als Plakette wie **Playbook** oder **AWX**:

| Angezeigter Typ | Was läuft |
|---|---|
| `playbook` | Ein Ansible-Playbook, ausgeführt auf einem AnsibleForms-Runner; vor 7.10.0 als `ansible` angezeigt, wie die REST-API es noch nennt |
| `awx` | Ein Job-Template oder Workflow-Template auf AWX |
| `aap` | Ein Job-Template oder Workflow-Template auf AAP |
| `ascender` | Ein Job-Template oder Workflow-Template auf Ascender |
| `semaphore` | Eine Vorlage auf Semaphore UI |
| `rundeck` | Ein Job auf Rundeck |
| `jenkins` | Ein Job auf Jenkins |
| `workflow` | Ein [Workflow](../workflows/), dessen Playbook-Knoten als eigene Jobs darunter laufen |
| `multistep` | Veraltet, verwenden Sie `workflow`: eine Folge von Schritten, jeder als eigener Job unter dem Hauptjob aufgezeichnet |
| `build` | Der Build einer [Ausführungsumgebung](../rte/designer.html), aus dem Designer gestartet und nicht aus einem Formular |

Ein Vorlagen-Job wird als `awx`-Job gespeichert (auch in der REST-API) und mit der Art des Runners angezeigt, auf dem er lief, egal wie das Formular ihn nannte: Ein Formular vom Typ `awx`, das auf einem AAP-Runner läuft, zeigt `aap`.

Siehe [Ansible-Formulare](../forms/ansible.html), [AWX-Formulare](../forms/awx.html), [Workflow-Formulare](../forms/workflow.html) und [Multistep-Formulare](../forms/multistep.html) für die Seite der Formulare.
