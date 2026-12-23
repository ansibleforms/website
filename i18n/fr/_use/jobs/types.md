---
layout: default
title: "Types de job"
parent: "Jobs"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# Types de job
{: .no_toc }

Les genres de job, et ce que chacun exécute
{: .fs-6 .fw-300 }

---

Le type de job suit le `type` du formulaire qui a démarré le job. La liste l'affiche comme ci-dessous, la page du job sous forme de badge comme **Playbook** ou **AWX** :

| Type affiché | Ce qui s'exécute |
|---|---|
| `playbook` | Un playbook Ansible, exécuté sur un runner AnsibleForms ; affiché `ansible` avant la 7.10.0, comme l'API REST le nomme encore |
| `awx` | Un modèle de job ou de workflow sur AWX |
| `aap` | Un modèle de job ou de workflow sur AAP |
| `ascender` | Un modèle de job ou de workflow sur Ascender |
| `semaphore` | Un template sur Semaphore UI |
| `rundeck` | Un job sur Rundeck |
| `jenkins` | Un job sur Jenkins |
| `workflow` | Un [workflow](../workflows/), dont les nœuds playbook s'exécutent comme des jobs à part entière sous lui |
| `multistep` | Obsolète, utilisez `workflow` : une suite d'étapes, chacune enregistrée comme un job à part entière sous le job principal |
| `build` | La construction d'un [environnement d'exécution](../rte/designer.html), démarrée depuis le concepteur et non depuis un formulaire |

Un job de template est stocké comme un job `awx` (dans l'API REST aussi) et affiché avec le type de runner sur lequel il s'est exécuté, quel que soit le nom que le formulaire lui donne : un formulaire de type `awx` qui s'exécute sur un runner AAP affiche `aap`.

Voir [Formulaires Ansible](../forms/ansible.html), [Formulaires AWX](../forms/awx.html), [Formulaires workflow](../forms/workflow.html) et [Formulaires multistep](../forms/multistep.html) pour le côté formulaire.
