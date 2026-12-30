---
layout: default
title: "Jobs"
parent: "API REST"
nav_order: 2
translated_from: 662f2edd525a10919195a2be467315f3d217d43d
---

# Jobs
{: .no_toc }

Lancer un formulaire, suivre le job, l'interrompre, le relancer ou l'approuver
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Un job est une exécution d'un formulaire. Lancez-le avec le nom et les valeurs du formulaire, puis suivez-le par son ID.

---

## Lancer un formulaire

Envoyez le nom du formulaire et ses valeurs à `POST /api/v2/job` :

```bash
curl -X POST https://af.example.com/api/v2/job \
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \
  -d '{
        "formName": "Create Virtual Machine",
        "extravars": { "vm_name": "test-vm", "datacenter": "dc1" },
        "rawFormData": { "vm_name": "test-vm", "datacenter": "dc1" }
      }'
```

La requête accepte ces propriétés :

| Propriété | Signification |
|---|---|
| `formName` | Le nom du formulaire à lancer. Obligatoire. |
| `extravars` | Les variables supplémentaires du job. `payload` est accepté comme autre nom. |
| `rawFormData` | Les valeurs des champs du formulaire, telles que le navigateur les détient. La [validation au lancement](../launch-validation/) les vérifie, et construit les extravars à partir d'elles. |
| `credentials` | Les identifiants à transmettre au job, par nom. |
| `storedJobId` | Depuis la 7.7.0, l'ID du [job enregistré](../jobs/stored-jobs.html) d'où viennent les valeurs, ce qui compte comme une utilisation de celui-ci. Les valeurs elles-mêmes vont toujours dans la requête. |
| `files` | Les fichiers téléversés des champs fichier du formulaire (voir [Téléversement de fichiers](../launch-validation/file-uploads.html)). |

La réponse contient l'ID du nouveau job :

```json
{ "id": 42 }
```

Pour exécuter le job en mode verbeux, ajoutez `"__verbose__": true` aux extravars. Il faut l'option de rôle `allowVerboseMode`, sinon le lancement répond `403`.

À partir de la 7.13.0, `"__check__": true` dans les extravars exécute le job en [mode check](../jobs/actions.html#check-mode), une exécution à blanc, et le job contient alors `check_mode: 1`. Il faut l'option de rôle `allowCheckMode`, sinon le lancement répond `403`. Un formulaire Rundeck ou Jenkins répond `400`, et avec un modèle AWX ou Semaphore sans mode check, le job échoue au lieu de s'exécuter réellement. Sur un formulaire avec un champ `__check__`, c'est ce champ qui décide.

`GET /api/v2/job/check-mode?form=<name>` indique à l'avance si un formulaire a un mode check : `{ "available": true }`, ou la raison pour laquelle il n'en a pas, comme `{ "available": false, "reason": "runner", "name": "Jenkins" }`.

À partir de la 7.14.0, `GET /api/v2/job/form-history?form=<name>` dit comment se sont passées les exécutions d'un formulaire : `{ "usual": 360, "days": 90, "runs": 57, "succeeded": 56, "last": [ ... ] }`. `usual` est la durée habituelle en secondes, ou `null` tant qu'aucune exécution ne la donne. `runs` et `succeeded` comptent les `days` derniers jours, ou toutes les exécutions quand `days` vaut `0`. `last` contient les cinq dernières exécutions que vous pouvez voir.

---

## Téléverser un fichier

Un formulaire avec un champ fichier a besoin que le fichier soit d'abord téléversé. Envoyez-le comme partie multipart `file` à `POST /api/v2/job/upload` :

```bash
curl -X POST https://af.example.com/api/v2/job/upload \
  -H "Authorization: Bearer <token>" -F "file=@firmware.bin"
```

La réponse décrit le fichier stocké :

```json
{ "fieldname": "file", "originalname": "firmware.bin", "encoding": "7bit", "mimetype": "application/octet-stream",
  "destination": "<UPLOAD_PATH>", "filename": "3f9c...", "path": "<UPLOAD_PATH>/3f9c...", "size": 1048576 }
```

Transmettez-la telle quelle dans les `files` du lancement, sous le nom du champ fichier : `"files": { "firmware": { ... } }`. Le serveur la vérifie par rapport à son propre disque (voir [Téléversement de fichiers](../launch-validation/file-uploads.html)).

---

## Suivre le job

Lisez le job par son ID :

```bash
curl https://af.example.com/api/v2/job/42 -H "Authorization: Bearer <token>"
```

Le job contient son `status`, ses `extravars` (aussi sous `payload`, le même objet), ses `subjobs` et son `output`. La sortie est du HTML avec les couleurs de la page du job ; ajoutez `?text=true` pour du texte brut, qui convient à un script ou à un journal :

```bash
curl "https://af.example.com/api/v2/job/42?text=true" -H "Authorization: Bearer <token>"
```

Depuis la 7.10.0, `?output=false` omet la sortie, pour un script qui n'attend que le statut.

Son `status` vaut `running` pendant son exécution, `approve` pendant qu'il attend une approbation, et `paused` quand il est [en pause](#pause-and-resume).

Un job se termine avec l'un de ces statuts :

| Statut | Signification |
|---|---|
| `success` | Le job s'est terminé sans erreur |
| `failed` | Le job a échoué |
| `warning` | Le playbook s'est terminé mais [demande votre attention](../jobs/statuses.html#a-job-that-needs-attention) (depuis la 7.8.0, avec la raison dans `status_message`), ou un job multi-étapes s'est terminé, mais une étape qui a `continue` défini a échoué en cours de route |
| `aborted` | Le job a été interrompu |
| `rejected` | L'approbation a été refusée, ce qui l'attendait ne s'est donc pas exécuté |
| `abandoned` | Le processus qui suivait le job s'est arrêté (un redémarrage, un conteneur remplacé) et le job a été abandonné |

Un job qui tournait sur un runner au moment où il a été abandonné peut encore se terminer avec son vrai résultat, si ce runner finit par le mener à bien.

Depuis 7.10.0 le job contient aussi sa pause, que la page du job lit :

| Champ | Signification |
|---|---|
| `pause_requested` | `1` tant qu'une pause est demandée et pas encore atteinte, sinon `0` |
| `paused_by` | L'utilisateur qui a demandé la pause, jusqu'à la reprise du job |
| `paused_at` | Quand le job a atteint sa pause, `null` une fois qu'il a repris |
| `paused_seconds` | Les secondes de ses pauses précédentes, que sa durée ne compte pas |
| `ran_before_pause` | Les secondes pendant lesquelles il a tourné jusqu'à sa pause, `null` tant que `paused_at` l'est |
| `resume_refused` | Seulement sur un job `paused` : pourquoi il ne peut pas continuer (seul l'arrêt reste), ou `null` s'il le peut |

Un enregistrement de la liste des jobs contient aussi `paused_at`, `paused_seconds` et `ran_before_pause`.

---

## Trouver des jobs

`GET /api/v2/job` liste les jobs les plus récents en premier, sous la forme `{ "count": ..., "records": [ ... ] }`. Ces paramètres de requête affinent la liste :

| Paramètre | Signification |
|---|---|
| `records` | Le nombre de jobs, `1000` par défaut et `5000` au maximum. Jusqu'à la 7.13, `JOBS_LIST_SIZE` fixait la valeur par défaut, et le maximum si elle était plus élevée. |
| `user`, `user_type` | Seulement les jobs de cet utilisateur. `user_type` vaut `local` quand il est omis (`ldap`, `azuread`, `oidc` pour les autres). |
| `runner` | Seulement les jobs exécutés sur ce runner |
| `stored_job` | Seulement les jobs lancés depuis le job enregistré qui a cet ID (depuis la 7.7.0) |
| `schedule` | Seulement les jobs démarrés par la planification qui a cet ID (depuis la 7.8.0) |

```bash
curl "https://af.example.com/api/v2/job?records=20&user=automation" -H "Authorization: Bearer <token>"
```

Un utilisateur voit ses propres jobs et les jobs qui attendent une approbation qu'il peut donner. Un admin, ou un rôle avec l'option `showAllJobLogs` ou `manageAllJobs`, voit tous les jobs. Un enregistrement contient le résumé du job (`id`, `form`, `status`, `start`, `end`, `user`, `runner`, ...) ; lisez le job lui-même pour ses extravars et sa sortie.

Depuis la 7.14.0, `GET /api/v2/job/list` lit tous les jobs conservés, une page à la fois, comme le fait la page Jobs : `limit` (20 par défaut, 500 au maximum) et `offset` choisissent la page, `status` ne garde qu'un statut, et `sort` et `dir` donnent l'ordre. Sa réponse contient le `total`, les `records` de la page et les `steps` de ses jobs multi-étapes. `GET /api/v2/job/counts` compte les jobs de chaque statut.

`GET /api/v2/job/approvals` répond par un nombre : combien de jobs attendent une approbation que l'utilisateur peut donner et sur laquelle il n'a pas encore voté. Depuis la 7.12.0, `GET /api/v2/job/paused` répond aussi par un nombre : combien de jobs en pause l'utilisateur voit sous **Jobs > En pause**.

---

## Plus d'informations sur un job

Ces endpoints lisent davantage d'informations sur un job :

| Appel | Ce qu'il renvoie |
|---|---|
| `GET /api/v2/job/{id}/rawformdata` | Les valeurs des champs avec lesquelles le job a été lancé, telles que le formulaire les détenait. Les mêmes permissions que pour une relance s'appliquent : votre propre job (ou tous les jobs pour un admin ou un rôle avec `manageAllJobs`), un formulaire qui autorise la relance, et l'option de rôle `allowJobRelaunch`. |
| `GET /api/v2/job/{id}/events` | Les événements structurés d'un job de playbook (depuis la 7.3.0, pour un playbook sur un runner AnsibleForms 7.3.0 ou ultérieur) : chaque play, tâche, résultat d'hôte et le récapitulatif, avec leurs `order`, `type`, `play`, `task`, `host`, `duration` et `time` |
| `GET /api/v2/job/{id}/events/{order}` | L'un de ces événements avec son `result` complet, tel que l'affiche la boîte de dialogue **Résultat de la tâche** ; `400` quand `order` n'est pas un nombre entier, `404` quand le job n'a pas cet événement |
| `GET /api/v2/job/{id}/node/{nodeId}` | Un nœud d'un job de workflow : `{ "node", "job", "extravars", "artifacts" }`, où `job` est l'ID du job propre au nœud, ou `null` quand le nœud ne s'est pas exécuté. |
| `GET /api/v2/job/{id}/votes` | Depuis la 7.12.0, les votes sur les approbations du job, les plus anciens en premier : `user`, `user_type`, `vote` (`approve` ou `reject`), `comment`, `created_at`, le `title` de l'approbation et `round` (un id que partagent les votes d'une même approbation). Un vote d'un [délégué](../profile/approvals/delegating.html) a aussi `on_behalf_of`, l'utilisateur pour qui il compte, et `on_behalf_via`, le groupe ou le rôle par lequel il est passé |
| `GET /api/v2/job/{id}/relaunch-options` | Depuis la 7.7.0, ce qu'une relance peut être en plus de la complète : `{ "failedHosts", "fromFailedNode" }` (voir ci-dessous) ; `403` pour un utilisateur qui ne peut pas relancer le job |

---

## Autres actions

Ces endpoints agissent sur un job existant :

| Appel | Action |
|---|---|
| `POST /api/v2/job/{id}/abort` | Interrompre un job en cours ou en pause, ou un job de workflow qui attend à un nœud d'approbation. Depuis la 7.14.0, un job d'un formulaire avec `abortable: false` répond `403`, sauf si vous êtes admin |
| `POST /api/v2/job/{id}/pause` | Mettre en pause un job de playbook ou de workflow en cours après son étape actuelle (voir [Mettre en pause et reprendre](#pause-and-resume)) |
| `POST /api/v2/job/{id}/resume` | Reprendre un job en pause, ou annuler une pause pas encore atteinte |
| `POST /api/v2/job/{id}/relaunch` | Relancer un job, tel qu'il s'est exécuté ou avec des changements (voir [Relancer](../launch-validation/relaunching.html)) |
| `POST /api/v2/job/{id}/approve` | Approuver un job qui attend une approbation (voir [Approuver et rejeter](#approve-and-reject)) ; votre propre job répond `403`, sauf si son approbation définit `allowSelf: true` ou si vous êtes admin |
| `POST /api/v2/job/{id}/reject` | Rejeter un job qui attend une approbation |
| `GET /api/v2/job/{id}/download` | Télécharger la sortie du job |
| `DELETE /api/v2/job/{id}` | Supprimer un job |

L'interruption, l'approbation, le rejet et la suppression répondent par un message, et une relance aussi par l'ID du nouveau job :

```json
{ "message": "Job has been relaunched with job id 43", "id": 43 }
```

Ajoutez `?verbose=true` à une relance pour exécuter le nouveau job en mode verbeux, avec l'option de rôle `allowVerboseMode`. Un job qui n'est pas dans le bon état pour l'action, par exemple l'interruption d'un job déjà terminé, répond `409`. La relance d'un job exécuté en mode check est une exécution à blanc sans le demander.

### Approuver et rejeter

Depuis la 7.12.0, les deux appels acceptent un corps facultatif, avec un commentaire et, pour un [délégué](../profile/approvals/delegating.html) de plusieurs utilisateurs, la personne pour qui est le vote :

```json
{ "comment": "Checked with the network team", "onBehalfOf": "local/jane" }
```

Une seule approbation peut ne pas suffire. Tant que le job attend encore, la réponse contient `"waiting": true` :

| L'approbation | La réponse contient aussi |
|---|---|
| A besoin d'autres approbateurs | `approvals`, combien ont approuvé, et `required`, combien doivent le faire |
| A une étape suivante | `stage`, le numéro de l'étape qui commence, et `stages`, combien il y en a |

Un second vote sur la même approbation répond `409`, et un utilisateur qui n'est pas approbateur de l'étape en cours reçoit `403`.

### Relancer une partie d'un job

Depuis la 7.7.0, le corps d'une relance peut ne demander qu'une partie du job, avec l'un de deux indicateurs, jamais les deux :

| Corps | Le nouveau job |
|---|---|
| `{ "failedHostsOnly": true }` | S'exécute sur les hôtes où le job a échoué seulement, comme **Sur les hôtes en échec** (voir [Relancer sur les hôtes en échec](../jobs/actions.html#relaunch-on-the-failed-hosts)) |
| `{ "fromFailedNode": true }` | Relance un job de workflow en échec depuis son nœud en échec (voir [Relancer depuis le nœud en échec](../workflows/running.html#relaunch-from-the-failed-node)) |

Chaque indicateur s'utilise avec ou sans `values`. Une réexécution sur les hôtes en échec répond aussi avec les hôtes :

```json
{ "message": "Job 44 re-runs the 2 failed host(s)", "id": 44, "failedHosts": ["web07", "web19"] }
```

Un job sans hôtes en échec à réexécuter, ou qui ne peut pas être relancé depuis son nœud en échec, répond `400` avec la raison. Les deux indicateurs ensemble répondent `400` aussi.

Pour savoir à l'avance quel indicateur un job accepte, `GET /api/v2/job/{id}/relaunch-options` répond comme la page du job le lit :

```json
{ "failedHosts": ["web07", "web19"], "fromFailedNode": false }
```

`failedHosts` vaut `null` quand le job ne propose pas de réexécution sur ses hôtes en échec, aussi quand il a échoué sur tous ses hôtes, et `fromFailedNode` vaut `true` pour un job de workflow en échec qui peut s'exécuter de nouveau depuis son nœud en échec. `GET /api/v2/job/{id}` contient la même réponse sous `relaunchOptions` pour un job terminé, `null` pour un utilisateur qui ne peut pas le relancer.

### Mettre en pause et reprendre

Depuis 7.10.0 deux appels sans body retiennent un job entre deux étapes et le laissent continuer (voir [Mettre des jobs en pause](../jobs/pausing.html)) :

```bash
curl -X POST https://af.example.com/api/v2/job/42/pause -H "Authorization: Bearer <token>"
curl -X POST https://af.example.com/api/v2/job/42/resume -H "Authorization: Bearer <token>"
```

Une pause répond dès qu'elle est demandée : le job termine sa tâche Ansible (un playbook) ou ses nœuds en cours (un workflow), puis son `status` vaut `paused`. Une reprise envoyée avant annule la pause, et sa réponse le dit avec `withdrawn` :

```json
{ "message": "Pause taken back: the job runs on", "id": 42, "withdrawn": true }
```

Les deux sont réservés au propriétaire du job, à un admin, ou à un rôle avec `manageAllJobs`, pas `showAllJobLogs` seul. Le `abortable: false` d'un formulaire ne refuse que l'interruption de ses jobs, pas leur mise en pause ni leur reprise.

Ils refusent avec ces réponses :

| Réponse | Quand |
|---|---|
| `403` | Le job appartient à un autre utilisateur, et vous n'êtes pas admin et n'avez pas `manageAllJobs` |
| `404` | Aucun job n'a cet ID |
| `409` sur une pause | Le job ne peut pas se mettre en pause, n'est pas en cours, ou une pause ou un arrêt est déjà demandé |
| `409` sur une reprise | Le job n'est pas en pause, ou ne peut pas continuer : le message dit pourquoi, et seul l'arrêt reste |

Seuls un playbook sur un runner AnsibleForms et un job de workflow autonome peuvent se mettre en pause. Un job d'AWX, AAP, Ascender, Semaphore, Rundeck ou Jenkins, un multistep et un workflow imbriqué dans un autre répondent `409` : arrêtez-les plutôt.
