---
layout: default
title: Dans l'application
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# Dans l'application
{: .no_toc }

La cloche de l'en-tête et les notifications de votre bureau
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La cloche

Depuis la 7.12.0, la cloche de l'en-tête rassemble ce qui vous attend, avec un compteur rouge du total.

Un clic ouvre toujours son menu, qui ne liste que les lignes où quelque chose attend, chacune avec un compteur orange, dans cet ordre :

| Ligne | Compte | Affichée pour | Un clic ouvre |
|---|---|---|---|
| **Jobs en pause** | Les jobs en pause que vous voyez sous **En pause** : tous pour un administrateur ou un rôle avec `showAllJobLogs` ou `manageAllJobs`, sinon les vôtres. Un job multistep compte une fois, pas ses étapes | Les utilisateurs qui voient la page Jobs | **Jobs > En pause** |
| **Jobs en attente d'approbation** | Les jobs en attente d'une approbation qu'un de vos rôles peut donner, tous pour un administrateur | Les utilisateurs qui voient la page Jobs | **Jobs > En attente d'approbation** |
| **Runners en attente d'approbation** | Les [runners qui ont demandé à rejoindre l'instance](../runners/list.html#approving-a-runner) | Les rôles avec `showSettings` ou `showConnectionsSettings` | **Connexions > Runners** |
| **Builders en attente d'approbation** | Les [builders qui ont demandé à rejoindre l'instance](../rte/builder.html#joining-the-controller) | Les mêmes | **Connexions > Builders** |
| **Dépôts dont le pull a échoué** | Les [dépôts](../repositories/adding.html#the-repositories-page) dont le dernier pull a échoué | Les mêmes | **Connexions > Dépôts** |
| **Dépôts dont le push a échoué** | Les dépôts dont le dernier push a échoué | Les mêmes | **Connexions > Dépôts** |

Le libellé d'une ligne suit son compteur : **Job en pause** pour un, **Jobs en pause** pour plusieurs, et ainsi de suite pour chaque ligne.

Une ligne quitte le menu d'elle-même dès que sa cause est traitée : le job repris ou interrompu, le job, le runner ou le builder approuvé ou rejeté, le pull ou le push suivant réussi. Les compteurs suivent en direct, sans recharger la page.

Quand rien n'attend, la cloche n'affiche aucun compteur, et son menu montre une seule ligne grise avec une coche, **Rien en attente**.

Jusqu'à la 7.11, la cloche ne comptait que les jobs et les runners en attente d'approbation, et ouvrait leur liste quand un seul des deux attendait.

---

## Notifications de bureau

Les notifications de bureau s'activent dans **Profil > Préférences**.

Depuis la 7.3.0, l'onglet **Notifications** active les notifications de bureau dans ce navigateur, pour les utilisateurs dont le rôle définit `showJobs`.

Le navigateur demande son autorisation la première fois. Quand il bloque les notifications pour le site, l'interrupteur reste désactivé et indique comment les autoriser, et un site en simple `http` ne peut pas du tout en afficher. Une fois activées, une notification arrive :

| Quand | Elle indique | Un clic dessus |
|---|---|---|
| Un job que vous avez lancé se termine | Le formulaire et son résultat, comme *Patch Linux servers: Réussi*, avec le numéro et la durée du job | Ramène l'onglet au premier plan sur ce job |
| Un job attend votre approbation | Le formulaire, le numéro du job et qui l'a lancé, avec les boutons **Approuver** et **Rejeter** | Ouvre les jobs en attente d'approbation |

Les boutons **Approuver** et **Rejeter** s'affichent dans Chrome et Edge ; Firefox et Safari affichent la notification sans eux, tout comme un site avec un certificat auto-signé, car les boutons nécessitent un service worker. Les notifications n'arrivent que lorsqu'un onglet AnsibleForms est ouvert, même en arrière-plan : rien n'est envoyé une fois tous les onglets fermés. Chacune ne s'affiche qu'une fois, quel que soit le nombre d'onglets ouverts, et les étapes d'un job multistep et le job que vous êtes en train de regarder restent silencieux.
