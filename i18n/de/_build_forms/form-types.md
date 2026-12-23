---
layout: default
title: "Formulartypen"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Formulartypen
{: .no_toc }

Was ein Formular startet, und die Eigenschaften jedes Typs
{: .fs-6 .fw-300 }

---

Für Formularautoren: Der `type` eines Formulars sagt, was es startet und an welchen [Runner](runners.html) der Job geht. Die [gemeinsamen Eigenschaften](forms/common.html) gelten für jeden Typ.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Ansible-Formulare](forms/ansible.html) | Eigenschaften speziell für `type: ansible` |
| [AWX-Formulare](forms/awx.html) | Eigenschaften speziell für `type: awx` |
| [Semaphore-Formulare](forms/semaphore.html) | Eigenschaften speziell für `type: semaphore`, das eine Semaphore-Vorlage ausführt |
| [Rundeck-Formulare](forms/rundeck.html) | Eigenschaften speziell für `type: rundeck`, das einen Rundeck-Job ausführt |
| [Jenkins-Formulare](forms/jenkins.html) | Eigenschaften speziell für `type: jenkins`, das einen Jenkins-Job baut |
| [Workflow-Formulare](forms/workflow.html) | Eigenschaften speziell für `type: workflow`, das einen [Workflow](workflows/) ausführt |
| [Multistep-Formulare](forms/multistep.html) | Eigenschaften speziell für `type: multistep`, veraltet zugunsten von `workflow` |

Auf welchem Runner ein Job läuft, ist unter [Wo ein Formular läuft](forms/#where-a-form-runs) beschrieben.
