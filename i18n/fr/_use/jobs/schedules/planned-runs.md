---
layout: default
title: "Exécutions planifiées"
parent: "Planifications"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Exécutions planifiées
{: .no_toc }

Ce que fait Exécuter plus tard : une exécution d'un formulaire, au nom de l'utilisateur qui l'a planifiée
{: .fs-6 .fw-300 }

---

Pour les administrateurs : les exécutions que les utilisateurs planifient pour eux-mêmes, et comment elles sont contrôlées.

**Exécuter plus tard (une seule fois)** crée une exécution planifiée : une planification unique liée à l'utilisateur qui l'a choisie. Depuis la 7.2.0, cela vaut pour tout utilisateur, y compris un admin ou quelqu'un qui a `allowScheduledJobs`.

- **Lors de la planification**, le serveur vérifie que l'utilisateur peut exécuter le formulaire (ses `roles`), et le mode verbeux nécessite `allowVerboseMode`. Une exécution planifiée est toujours unique ; une expression cron ou une rrule est refusée. À partir de la 7.13.0, le [mode check](../actions.html#check-mode) nécessite `allowCheckMode`.
- **Avec la validation au lancement `enforce`**, les valeurs des champs sont vérifiées lors de la planification : une exécution qui serait refusée est refusée pendant que l'utilisateur est encore là.
- **Lors de l'exécution**, le job s'exécute en tant que cet utilisateur, lui appartient, et passe par les mêmes vérifications qu'un lancement depuis le navigateur : les rôles du formulaire tels qu'ils sont alors, les extravars réservées retirées, et la validation au lancement. `ansibleforms_user` le décrit.

Une personne qui planifie sans avoir `allowScheduledJobs` ne voit pas **Jobs > Planifiés** ; le job apparaît dans son propre historique de jobs. Une exécution planifiée est toujours supprimée après son exécution.
