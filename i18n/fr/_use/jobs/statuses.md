---
layout: default
title: "Statuts de job"
parent: "Jobs"
nav_order: 1
translated_from: 6dbf177840b6392d491a552080faaf9e9733f315
---

# Statuts de job
{: .no_toc }

Tous les statuts qu'un job peut avoir, et ce que vous pouvez faire d'un job dans chacun d'eux
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les statuts
{: #job-statuses }

AnsibleForms attribue les statuts suivants à un job. La liste affiche chaque statut sous forme de pastille colorée :

| Statut | Signification | Ce que vous pouvez faire |
|---|---|---|
| `running` | Le job est en cours, ou un job approuvé ou en pause a repris | Suivre sa sortie, l'arrêter, mettre en pause un playbook ou un workflow |
| `approve` | Le job attend à un [point d'approbation](../forms/approval.html) avant de s'exécuter, avant une étape d'un job multi-étapes, ou à un nœud d'approbation d'un workflow | L'approuver ou le rejeter, si vous faites partie de ses approbateurs ; depuis la 7.14.0, interrompre un workflow à un nœud d'approbation, si vous pouvez interrompre le job |
| `paused` | Le job est retenu entre deux étapes : quelqu'un l'a [mis en pause](pausing.html), ou son runner a redémarré sous un playbook | Le reprendre, l'arrêter. Resté en pause plus de [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) (24 heures par défaut), il est arrêté |
| `success` | Le playbook, le template ou chacune des étapes s'est terminé sans erreur | Voir la sortie, relancer, supprimer |
| `failed` | Le job s'est terminé par une erreur, ou le lancement lui-même a échoué | Voir la sortie pour en comprendre la raison, relancer, supprimer |
| `warning` | Le playbook s'est terminé mais [requiert une attention](#a-job-that-needs-attention) : quelqu'un doit en assurer le suivi. Ou un multistep s'est terminé, mais une étape définie avec `continue` a échoué | Lire pourquoi sur la page du job, en assurer le suivi, relancer, supprimer |
| `aborted` | Le job a été interrompu depuis AnsibleForms, il est resté trop longtemps en pause, ou il a été annulé sur le runner où il tournait, comme AWX | Voir la sortie, relancer, supprimer |
| `rejected` | Un approbateur a rejeté le job ou, depuis la 7.12.0, son approbation a dépassé son délai ; ce qui attendait l'approbation ne s'est jamais exécuté | Voir la sortie, relancer, supprimer |
| `abandoned` | AnsibleForms a cessé de suivre le job (voir [Jobs abandonnés](cleanup.html#abandoned-jobs)) | Vérifier les hôtes gérés, relancer, supprimer |

`running` est bleu, `success` vert et s'affiche **Réussi**, et `failed` rouge. `approve` s'affiche **En attente d'approbation**, et lui et `paused` sont orange : un job qui attend une personne se distingue ainsi des jobs arrêtés ; `warning` s'affiche **Requiert une attention**, et lui, `aborted` et `rejected` sont ambre. `abandoned` est gris : personne ne l'a arrêté, ce qui l'exécutait a disparu.

---

## Un job qui requiert une attention

Depuis la 7.8.0, un playbook qui s'est terminé comme prévu, mais qui laisse du travail à un opérateur (une approbation ailleurs, une étape manuelle, une application partielle), peut terminer son job en **Requiert une attention** (`warning`) avec un message, au lieu d'un `failed` qui ressemble à une automatisation cassée ou d'un `success` qui cache ce qui reste à faire. Le playbook le signale de l'une de deux façons :

* un **fichier de statut** à côté du playbook, `<playbook_dir>/.joblogs/job_status_<jobid>.yml` (ou `.yaml`), sur un runner AnsibleForms, qui le lit dès que le playbook se termine, puis le supprime
* **`set_stats`** avec la clé `af_job_status`, sur un runner AnsibleForms et sur AWX, AAP ou Ascender

{% raw %}
```yaml
# .joblogs/job_status_{{ __ansibleforms__.job.id }}.yml
status: attention        # or warning ; success leaves the job a success
message: >               # required : one line
  Follow-up required: 3 items are waiting for operator approval.
detail:                  # optional : anything
  - id: 1
    action: create
    object: group-a
```

```yaml
- name: Ask for attention
  ansible.builtin.set_stats:
    data:
      af_job_status:
        status: attention
        message: "3 items wait for operator approval"
```
{% endraw %}

AnsibleForms passe l'id du job dans les extravars (`__ansibleforms__.job.id`), pour que le playbook puisse construire le chemin du fichier. Le fichier l'emporte quand un playbook fait les deux.

* Seul un playbook qui a **réussi** peut se terminer en Requiert une attention : un job échoué reste `failed` et un job annulé `aborted`, quoi que dise le fichier
* Un fichier non valide (pas de message, un autre statut, du YAML cassé) est ignoré : le job reste un succès, et sa sortie en donne la raison dans une ligne `[WARNING]`
* Le message s'affiche sur la page du job dans un encadré ambre, avec le détail replié en dessous en YAML, comme info-bulle du statut dans la liste, et dans la dernière ligne de sortie du job. **Requiert une attention** sous **Passé** dans le menu des jobs liste ces jobs
* Les [notifications](../notifications/jobs.html) avec `onStatus: [warning]` sont envoyées pour ces jobs ; le mail et les canaux portent le message, un webhook sous la forme [{% raw %}`{{statusMessage}}`{% endraw %}](../notification-channels/webhook.html)
* Dans un multistep, une étape qui requiert une attention passe et l'étape suivante s'exécute ; le multistep requiert alors lui aussi une attention. Dans un [workflow](../workflows/), le job compte comme réussi pour le nœud suivant

Les jobs Semaphore, Rundeck et Jenkins ne peuvent pas se terminer en Requiert une attention.
