---
layout: default
title: "Typy zadań"
parent: "Zadania"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Typy zadań
{: .no_toc }

Rodzaje zadań i co każdy z nich uruchamia
{: .fs-6 .fw-300 }

---

Typ zadania wynika z `type` formularza, który je uruchomił. Lista pokazuje go jak poniżej, a strona zadania jako plakietkę, na przykład **Playbook** lub **AWX**:

| Wyświetlany typ | Co działa |
|---|---|
| `playbook` | Playbook Ansible uruchomiony na runnerze AnsibleForms; przed wersją 7.10.0 pokazywany jako `ansible`, jak nadal nazywa go API REST |
| `awx` | Szablon zadania lub szablon workflow na AWX |
| `aap` | Szablon zadania lub szablon workflow na AAP |
| `ascender` | Szablon zadania lub szablon workflow na Ascender |
| `semaphore` | Szablon na Semaphore UI |
| `rundeck` | Job na Rundeck |
| `jenkins` | Job na Jenkins |
| `workflow` | [Workflow](../workflows/), którego węzły playbooków działają pod nim jako osobne zadania |
| `multistep` | Przestarzały, używaj `workflow`: sekwencja kroków, z których każdy jest rejestrowany jako osobne zadanie pod zadaniem głównym |
| `build` | Budowanie [środowiska wykonawczego](../rte/designer.html), uruchomione z projektanta, a nie z formularza |

Zadanie szablonu jest zapisywane jako zadanie `awx` (także w REST API) i wyświetlane z rodzajem runnera, na którym działało, niezależnie od tego, jak nazwał je formularz: formularz typu `awx`, który działa na runnerze AAP, pokazuje `aap`.

Stronę formularzy opisują [Formularze Ansible](../forms/ansible.html), [Formularze AWX](../forms/awx.html), [Formularze workflow](../forms/workflow.html) i [Formularze wieloetapowe](../forms/multistep.html).
