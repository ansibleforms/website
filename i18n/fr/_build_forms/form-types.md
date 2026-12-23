---
layout: default
title: "Types de formulaire"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Types de formulaire
{: .no_toc }

Ce que lance un formulaire, et les propriétés de chaque type
{: .fs-6 .fw-300 }

---

Pour les auteurs de formulaires : le `type` d'un formulaire dit ce qu'il lance et vers quel [runner](runners.html) part le job. Les [propriétés communes](forms/common.html) s'appliquent à tous les types.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Formulaires Ansible](forms/ansible.html) | Les propriétés propres à `type: ansible` |
| [Formulaires AWX](forms/awx.html) | Les propriétés propres à `type: awx` |
| [Formulaires Semaphore](forms/semaphore.html) | Les propriétés propres à `type: semaphore`, qui exécute un template Semaphore |
| [Formulaires Rundeck](forms/rundeck.html) | Les propriétés propres à `type: rundeck`, qui exécute un job Rundeck |
| [Formulaires Jenkins](forms/jenkins.html) | Les propriétés propres à `type: jenkins`, qui lance le build d'un job Jenkins |
| [Formulaires workflow](forms/workflow.html) | Les propriétés propres à `type: workflow`, qui exécute un [workflow](workflows/) |
| [Formulaires multistep](forms/multistep.html) | Les propriétés propres à `type: multistep`, obsolète au profit de `workflow` |

Le runner sur lequel s'exécute un job est décrit dans [Où un formulaire s'exécute](forms/#where-a-form-runs).
