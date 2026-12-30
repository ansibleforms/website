---
layout: default
title: "Mettre des jobs en pause"
parent: "Jobs"
nav_order: 5
translated_from: b01295f653c2e2814b1e8322233606b6a4ec52c3
---

# Mettre des jobs en pause
{: .no_toc }

Arrêter un job en cours entre deux étapes, et le laisser reprendre plus tard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Depuis la 7.10.0, un job peut être mis en pause et repris, et un playbook survit au redémarrage de son runner.

---

## Ce que fait une pause

Une pause n'arrête jamais un job à mi-chemin : ce qui s'exécute se termine, puis le job attend avant la suite.

| Job | Se met en pause | Pendant la pause |
|---|---|---|
| Un playbook sur un runner AnsibleForms | Avant sa tâche Ansible suivante | Son processus attend, vivant, et garde une place de son runner |
| Un workflow | Une fois ses nœuds en cours terminés, avant son nœud suivant | Rien ne s'exécute ; tout nœud contrôleur le reprend |

Un workflow se met en pause en entier : un nœud qui exécute un playbook le termine, et aucun nœud ne s'arrête seul.

Les autres jobs ne peuvent pas se mettre en pause et n'offrent qu'**Interrompre** :

* les jobs d'AWX, AAP et Ascender, et ceux de Semaphore, Rundeck et Jenkins ;
* un job multistep (obsolète).

La sortie indique `Paused by` et `Resumed by` avec l'utilisateur, et la durée du job exclut le temps passé en pause.

---

## Qui peut mettre un job en pause

Mettre en pause et reprendre n'ont pas d'option de rôle propre ; c'est réservé à ceux qui peuvent agir sur le job :

| Utilisateur | Peut mettre en pause et reprendre |
|---|---|
| Le propriétaire du job | Ses propres jobs |
| Admin (rôle `admin`), ou option de rôle `manageAllJobs` | Tout job |

`showAllJobLogs` montre les jobs des autres utilisateurs, mais ne permet pas de les mettre en pause. Le `abortable: false` d'un formulaire, qui depuis la 7.14.0 ne laisse qu'un admin [interrompre ses jobs](actions.html#abort-a-job), n'empêche ni leur mise en pause ni leur reprise.

---

## Mettre en pause et reprendre

Un job qui peut se mettre en pause a un bouton orange sur sa page, entre **En cours** et **Interrompre**, et sur le formulaire :

* **Pause après la tâche Ansible en cours**, pour un playbook ;
* **Pause après l'étape en cours**, pour un workflow.

Une fois la pause demandée, le bouton indique **Pause demandée** jusqu'à ce qu'elle soit atteinte. Le job passe en `paused`, son temps s'arrête, et sa page s'ouvre à la fin de sa sortie, avec **Reprendre** en orange et la case **Heure de pause**.

La ligne de titre de la page offre aussi **Mettre le job en pause** et **Reprendre le job**. Dans l'API, ce sont `POST /api/v2/job/{id}/pause` et `POST /api/v2/job/{id}/resume` ; une reprise avant la pause l'annule.

---

## La liste En pause

Le menu **Jobs** liste les jobs en pause sous **Présent**, comme **En pause** (`/jobs/paused`), le compteur en orange s'il y en a. Les jobs cochés sont repris ensemble avec **Reprendre**, ou arrêtés ensemble avec **Interrompre**, qui demande d'abord. Le menu de la ligne (⋮) d'un job en pause offre aussi **Reprendre** et **Interrompre**, et un clic sur sa ligne ouvre sa page, là où il s'est arrêté.

---

## La durée maximale de pause

Un job resté trop longtemps en pause est arrêté : un playbook en pause garde une place et de la mémoire.

| Réglage | Par défaut | Ce qu'il définit |
|---|---|---|
| [`JOB_PAUSE_MAX_HOURS`](../customization/features.html#env_JOB_PAUSE_MAX_HOURS) | `24` | Les heures qu'un job peut rester en pause ; `0` n'en arrête jamais |
| [`PAUSED_JOBS_CRON`](../customization/system-tasks.html#env_PAUSED_JOBS_CRON) | `*/5 * * * *` | Quand la vérification s'exécute |

La [tâche système](system-tasks.html) **Interrompre les pauses expirées** vérifie les jobs en pause toutes les 5 minutes et arrête ceux en pause depuis plus longtemps que la limite, ce qu'indique leur sortie. La limite se règle sous **Paramètres > Système > Jobs**, dans l'onglet **Limites** (**Général**, dans l'onglet **Jobs**, jusqu'à la 7.13).

---

## Reprendre après un redémarrage du runner

Un playbook garde des points de reprise, pour qu'un redémarrage de son runner ne le termine pas en abandonné. Après chaque tâche, le runner enregistre les facts de chaque hôte, les résultats enregistrés, les valeurs de `set_fact` et `include_vars` et la première tâche non terminée, chiffrés en base jusqu'à la fin du job.

Si son runner a redémarré sans lui, le playbook est mis en pause au lieu d'être abandonné, et sa sortie dit où il s'est arrêté. **Reprendre** le relance à sa première tâche non terminée, avec facts et variables, sans hôtes en échec.

Un playbook reprend bien quand :

* chaque tâche a un `name` sans Jinja, qu'aucune autre tâche du playbook ne porte ;
* il utilise `import_tasks` et `import_role`, sans `include_tasks`, `include_role`, `add_host`, `group_by` ni `run_once` ;
* ses tâches sont idempotentes : la tâche en cours à l'arrêt du runner se relance sur chaque hôte ;
* ses plays s'exécutent avec la stratégie `linear`, sans `serial` ni `vars_prompt`.

Une reprise est refusée là où rien ne peut être restauré, par exemple dans un bloc avec `rescue` ou `always`, ou tant qu'un handler notifié n'a pas tourné. La page du job masque alors **Reprendre**, sa sortie dit pourquoi, et il ne reste qu'**Interrompre**.

---

## Quels runners peuvent mettre en pause

Mettre un playbook en pause demande un runner 7.10.0 ou plus, et ses points de reprise le mode socket :

| Runner | Pause et reprise | Reprise après un redémarrage |
|---|---|---|
| [Runner Node](../rte/run.html), mode `outbound` ou `inbound` | Oui | Oui |
| Runner Node, mode `database` obsolète | Oui | Non : le job se termine en abandonné |
| [Runner AnsibleForms](../rte/runner/#pause-and-resume) | Oui, sur Docker, Podman et Kubernetes | Oui |
| AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins | Non | Non |

Sur Kubernetes, un job que le runner a démarré avant sa mise à niveau en 7.10.0 ne peut pas être mis en pause : il journalise la pause et le job continue. Un playbook démarré avant la 7.10.0 n'a gardé aucun point de reprise et ne peut pas reprendre après un redémarrage.
