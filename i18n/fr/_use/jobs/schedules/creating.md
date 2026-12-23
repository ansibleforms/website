---
layout: default
title: "Planifier un formulaire"
parent: "Planifications"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Planifier un formulaire
{: .no_toc }

Exécuter un formulaire plus tard, ou de façon répétée, depuis le formulaire lui-même
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour tous ceux dont le rôle le permet : les actions à côté de **Soumettre**, et ce que chacune demande.

---

## Les actions du formulaire

Un formulaire peut faire plus que s'exécuter immédiatement : la liste déroulante à côté de son bouton **Soumettre** contient trois autres actions.

| Action | Ce qu'elle fait | Option de rôle |
|---|---|---|
| **Planifier (récurrent)** | Crée une planification qui exécute le formulaire selon une expression cron | `allowScheduledJobs` |
| **Exécuter plus tard (une seule fois)** | Crée une planification qui exécute le formulaire une fois, à la date et à l'heure que vous choisissez | `allowPlannedJobs` |
| **Enregistrer** | Enregistre les valeurs des champs, pour les recharger plus tard dans le formulaire | `allowStoredJobs` |

Une action dont l'option de rôle est désactivée n'est pas affichée. Le formulaire est validé avant chacune d'elles, comme pour **Soumettre**. Les deux actions de planification créent une entrée sous **Jobs > Planifiés** ; **Enregistrer** crée une entrée sur la page **Jobs enregistrés**. La barre latérale de la page [Jobs](../) les ouvre sous **Futur**, en tant que **Planifiés** et **Enregistrés**. Les options de rôle sont décrites dans [Options de rôle](../../repositories/role-options.html).

{: .warning }
> Considérez `allowScheduledJobs` comme une option de niveau admin. Ses planifications n'appartiennent pas à l'utilisateur qui les a créées : chaque utilisateur disposant de l'option voit et peut modifier toutes les planifications. Une telle planification s'exécute aussi avec les droits admin, pour n'importe quel formulaire, quel que soit l'accès propre de son créateur. Ne l'accordez qu'aux rôles auxquels vous feriez confiance comme admins.

{: .note }
> **Exécuter plus tard (une seule fois)** ne nécessite que `allowPlannedJobs`. Elle planifie une exécution **au nom de l'utilisateur qui la choisit**, admin compris : le serveur vérifie que l'utilisateur peut exécuter le formulaire, et le job s'exécute en son nom, lui appartient, le moment venu (voir [Exécutions planifiées](planned-runs.html)).

---

## Planifier un formulaire

Remplissez le formulaire, puis ouvrez la liste déroulante à côté de **Soumettre** et choisissez l'une des actions de planification.

- **Planifier (récurrent)** ouvre **Créer une planification** : saisissez un **Nom** et une **Expression Cron** (la valeur par défaut, `0 0 * * *`, s'exécute chaque jour à minuit), puis sélectionnez **Créer une planification**.
- **Exécuter plus tard (une seule fois)** ouvre **Exécuter plus tard** : saisissez un **Nom** et choisissez la date et l'heure **Exécuter à**, puis sélectionnez **Planifier le job**.

Le nom doit être unique parmi toutes les planifications. La planification conserve le nom du formulaire et une copie des extravars que le formulaire a produites à ce moment-là, écrites en YAML ; chaque exécution utilise cette copie : modifiez-la donc sur la page de la planification pour changer ce que reçoit le job. Pour la planifier plutôt avec une rrule, ou lui donner une fin, ouvrez sa page et modifiez son onglet **Planification**.

![Planifications](../../assets/screenshots/schedules.jpg)
