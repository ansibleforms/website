---
layout: default
title: "Formuliertypen"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# Formuliertypen
{: .no_toc }

Wat een formulier start, en de eigenschappen van elk type
{: .fs-6 .fw-300 }

---

Voor formulierauteurs: het `type` van een formulier zegt wat het start en naar welke [runner](runners.html) de job gaat. De [gemeenschappelijke eigenschappen](forms/common.html) gelden voor elk type.

---

## In deze sectie

Elk onderwerp heeft een eigen pagina:

| Pagina | Wat er aan bod komt |
|---|---|
| [Ansible-formulieren](forms/ansible.html) | Eigenschappen specifiek voor `type: ansible` |
| [AWX-formulieren](forms/awx.html) | Eigenschappen specifiek voor `type: awx` |
| [Semaphore-formulieren](forms/semaphore.html) | Eigenschappen specifiek voor `type: semaphore`, dat een sjabloon van Semaphore uitvoert |
| [Rundeck-formulieren](forms/rundeck.html) | Eigenschappen specifiek voor `type: rundeck`, dat een job van Rundeck uitvoert |
| [Jenkins-formulieren](forms/jenkins.html) | Eigenschappen specifiek voor `type: jenkins`, dat een job van Jenkins bouwt |
| [Workflowformulieren](forms/workflow.html) | Eigenschappen specifiek voor `type: workflow`, dat een [workflow](workflows/) uitvoert |
| [Multistep-formulieren](forms/multistep.html) | Eigenschappen specifiek voor `type: multistep`, verouderd ten gunste van `workflow` |

Op welke runner een job draait, staat beschreven onder [Waar een formulier draait](forms/#where-a-form-runs).
