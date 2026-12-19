---
layout: default
title: Dans l'application
nav_order: 5
translated_from: 460abec2df77506e99752d3f166aab2216ec6bdd
---

# Dans l'application
{: .no_toc }

La cloche de l'en-tête et les notifications de votre bureau
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La cloche

La cloche de l'en-tête rassemble ce qui vous attend, pour que vous voyiez d'un coup d'œil si quelque chose a besoin de vous. Depuis la 7.11.0, elle affiche un compteur rouge de tout ce qui attend, et un clic ouvre un menu qui ne liste que les sortes de choses qui attendent, chacune avec son propre compteur orange. Un clic sur une ligne ouvre la page où vous vous en occupez.

Les lignes, dans l'ordre où le menu les montre :

- **Jobs en pause** : les jobs en pause qui attendent de reprendre. Elle ouvre **Jobs > En pause**.
- **Jobs en attente d'approbation** : les jobs en attente d'une approbation que vous pouvez donner. Elle ouvre **Jobs > En attente d'approbation**.
- **Runners en attente d'approbation** : les [runners](../runners/list.html#approving-a-runner) qui ont demandé à rejoindre l'instance. Elle ouvre **Connexions > Runners**.
- **Builders en attente d'approbation** : les [builders](../rte/builder.html#joining-the-controller) qui ont demandé à rejoindre l'instance. Elle ouvre **Connexions > Builders**.
- **Dépôts dont le pull a échoué** : les [dépôts](../repositories/adding.html#the-repositories-page) dont le dernier pull a échoué. Elle ouvre **Connexions > Dépôts**.
- **Dépôts dont le push a échoué** : les dépôts dont le dernier push a échoué. Elle ouvre **Connexions > Dépôts**.

Un admin compte les jobs de tous les utilisateurs, tout comme un rôle avec `showAllJobLogs` ou `manageAllJobs` ; les autres comptent les leurs. Un job multistep compte une fois, pas chacune de ses étapes. Les lignes de jobs s'affichent pour les utilisateurs qui voient la page Jobs ; les lignes de runners, de builders et de dépôts pour les rôles avec `showSettings` ou `showConnectionsSettings`. Un libellé suit son compteur, **Job en pause** pour un et **Jobs en pause** pour plusieurs.

Une ligne quitte le menu d'elle-même dès que sa cause est traitée : le job repris ou interrompu, le runner approuvé, le pull suivant réussi. Les compteurs suivent en direct, sans recharger la page. Quand rien n'attend, la cloche n'affiche aucun compteur et son menu indique **Rien en attente**.

Jusqu'à la 7.10, la cloche ne comptait que les jobs et les runners en attente d'approbation.

---

## Notifications de bureau

Les notifications de bureau s'affichent sur votre ordinateur, hors du navigateur, pour que vous soyez informé de vos jobs pendant que vous travaillez ailleurs. Depuis la 7.12.0, elles ont leur propre vue, **Profil > Notifications** ; avant, c'était l'onglet **Notifications** de **Profil > Préférences** (depuis la 7.3.0).

Activez **Notifications de bureau** pour ce navigateur, puis choisissez ce qui en déclenche une. Les choix s'affichent sous l'interrupteur une fois activé, et attendent **Enregistrer**.

### Ce qui en déclenche une

- **Fin des jobs** : quand un job se termine, quelle que soit l’issue. Les jobs planifiés ont leur propre choix.
- **Échec des jobs** : quand un job échoue, est interrompu ou rejeté, ou finit avec un avertissement.
- **Jobs en attente d’approbation** : quand un job s’arrête pour une approbation.
- **Début des jobs planifiés** : quand une planification ou Exécuter plus tard lance un job.
- **Fin des jobs planifiés** : quand un job lancé par une planification ou Exécuter plus tard se termine.

Chaque choix vaut **Désactivé**, les vôtres, ou ceux de tous :

- **Mes jobs** : les jobs que vous avez lancés. C'est le choix par défaut de **Fin des jobs**.
- **À approuver par moi** : les jobs que vous pouvez approuver, le choix par défaut des approbations.
- **Mes planifications** : les jobs que vous avez planifiés avec Exécuter plus tard.
- **Jobs de tous**, **Toutes les planifications** et **Ceux de tous** : ceux de chacun, planifications récurrentes comprises.

Un job qui correspond à plusieurs choix ne notifie qu'une fois. Un clic sur une notification ouvre ce job ; un clic sur une approbation ouvre les jobs en attente d'approbation.

### Avant de commencer

- Votre rôle doit vous permettre de voir les jobs (`showJobs`).
- Les choix **Jobs de tous** et suivants demandent un rôle qui voit tous les jobs (`showAllJobLogs` ou `manageAllJobs`).
- Le navigateur demande son autorisation la première fois ; accordez-la.
- Les choix sont gardés dans ce navigateur ; un choix fait avant la 7.12.0 est repris.
- Si le navigateur bloque le site, l'interrupteur reste désactivé et indique comment l'autoriser.
- Le site doit être en `https` : un site en simple `http` ne peut pas afficher de notifications.

### Approuver et Rejeter sur la notification

- Chrome et Edge affichent les boutons **Approuver** et **Rejeter** sur une notification d'approbation.
- Firefox et Safari affichent la notification sans eux.
- Un site avec un certificat auto-signé n'affiche pas de boutons non plus.

### Quand elles arrivent

- Seulement tant qu'un onglet AnsibleForms est ouvert, même en arrière-plan.
- Une fois, quel que soit le nombre d'onglets ouverts.
- Pas pour les étapes d'un job multistep, seulement pour le job lui-même.
- Pas pour le job que vous êtes en train de regarder.
- Une notification d'approbation se ferme d'elle-même dès que le job n'attend plus votre vote (depuis 7.12.0).
