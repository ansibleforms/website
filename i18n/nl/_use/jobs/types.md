---
layout: default
title: "Jobtypen"
parent: "Jobs"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Jobtypen
{: .no_toc }

De soorten jobs, en wat elke soort uitvoert
{: .fs-6 .fw-300 }

---

Het jobtype volgt uit de `type` van het formulier dat de job startte. De lijst toont het zoals hieronder, de pagina van de job als een badge zoals **Playbook** of **AWX**:

| Getoond type | Wat er draait |
|---|---|
| `playbook` | Een Ansible-playbook, uitgevoerd op een AnsibleForms-runner; vóór 7.10.0 getoond als `ansible`, zoals de REST-API het nog steeds noemt |
| `awx` | Een jobtemplate of workflowtemplate op AWX |
| `aap` | Een jobtemplate of workflowtemplate op AAP |
| `ascender` | Een jobtemplate of workflowtemplate op Ascender |
| `semaphore` | Een sjabloon op Semaphore UI |
| `rundeck` | Een job op Rundeck |
| `jenkins` | Een job op Jenkins |
| `workflow` | Een [workflow](../workflows/), waarvan de playbookknooppunten als eigen jobs eronder draaien |
| `multistep` | Verouderd, gebruik `workflow`: een reeks stappen, elk vastgelegd als eigen job onder de hoofdjob |
| `build` | De build van een [uitvoeringsomgeving](../rte/designer.html), gestart vanuit de designer en niet vanuit een formulier |

Een sjabloonjob wordt opgeslagen als `awx`-job (ook in de REST API) en getoond met het soort runner waarop hij draaide, hoe het formulier hem ook noemde: een formulier van type `awx` dat op een AAP-runner draait, toont `aap`.

Zie [Ansible-formulieren](../forms/ansible.html), [AWX-formulieren](../forms/awx.html), [Workflowformulieren](../forms/workflow.html) en [Multistep-formulieren](../forms/multistep.html) voor de kant van het formulier.
