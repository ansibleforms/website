---
layout: default
title: "Comment s'exécute une planification"
parent: "Planifications"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Comment s'exécute une planification
{: .no_toc }

La file d'attente, l'utilisateur au nom duquel tourne une exécution, et le job qu'elle crée
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs et les auteurs de playbooks : ce qui se passe quand une planification arrive à échéance.

---

## Quand elle arrive à échéance
{: #how-a-schedule-runs }

Quand une planification arrive à échéance, elle est mise en file d'attente, et le serveur démarre les planifications en attente une par une, en vérifiant la file toutes les 10 secondes.

- Les planifications **récurrentes** sautent une exécution tant que la précédente est encore en file d'attente ou en cours de lancement. Le job lui-même n'est pas attendu : un job qui dure plus longtemps que l'intervalle entre deux exécutions chevauche la suivante.
- Les planifications **uniques** s'exécutent dans la minute qui suit leur moment, puis sont supprimées (ou conservées, désactivées, quand **Supprimer après exécution** est désactivé), y compris quand elles sont démarrées avec **Exécuter maintenant**.
- Le **Statut** est `success` quand le job a été démarré et `failed` quand il n'a pas pu l'être. Un `success` indique seulement que le job a été lancé : ouvrez le job pour voir comment il s'est terminé.

Une planification créée avec `allowScheduledJobs` s'exécute en tant qu'utilisateur intégré `Schedule Service` (type `schedule`) avec le rôle `admin`. Elle peut exécuter n'importe quel formulaire, quel que soit l'accès de la personne qui a créé la planification, et `ansibleforms_user` dans ses extravars décrit cet utilisateur. Une [exécution planifiée](planned-runs.html) s'exécute plutôt en tant qu'utilisateur qui l'a planifiée.

Le job reçoit aussi un objet `schedule`, pour qu'un playbook sache qu'une planification l'a démarré :

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

Son `one_time_run` est le moment de l'exécution d'une planification unique, `null` pour une planification récurrente. Il porte aussi les autres réglages de la planification, comme `enabled` et `repository`, et `run_at` : le même moment sous son nom d'avant la 7.8.0 (obsolète, supprimé dans la 8).

---

## Quand le formulaire change

Une planification fait référence à son formulaire par son nom et l'exécute tel qu'il est défini au moment de chaque exécution.

- **Le formulaire est modifié** : l'exécution suivante utilise la nouvelle définition (playbook, template, inventaire) avec les extravars stockées dans la planification. Le formulaire n'est pas rendu, donc aucun champ n'est recalculé ; modifiez les extravars de la planification pour qu'elles correspondent.
- **Le formulaire est renommé ou supprimé** : l'exécution échoue, le **Statut** devient `failed` et **Dernier lancement**, au survol, indique `Failed to launch: No such form '<name>'`. Modifiez la planification et choisissez le bon formulaire, ou supprimez-la.

---

## Les jobs planifiés dans l'historique des jobs

Chaque exécution d'une planification crée un job ordinaire, listé sur la page [Jobs](../) avec `Schedule Service` comme utilisateur ou, pour une exécution planifiée, avec l'utilisateur qui l'a planifiée. Un job `Schedule Service` n'appartient pas à la personne qui a créé la planification : il n'est donc visible que des admins et des utilisateurs disposant de `showAllJobLogs` ; le job d'une exécution planifiée est aussi visible de son utilisateur. L'onglet **Exécutions** de la planification liste les jobs qu'elle a démarrés, et son **Job lancé** pointe vers le dernier.
