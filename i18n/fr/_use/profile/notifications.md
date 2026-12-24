---
layout: default
title: "Notifications"
parent: "Votre profil"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Notifications
{: .no_toc }

Les notifications de bureau sur vos jobs, et quels jobs en déclenchent une
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour tous ceux qui suivent des jobs : recevez de leurs nouvelles sur votre bureau pendant que vous travaillez dans une autre fenêtre.

Depuis la 7.12.0, c'est une vue à part, **Profil > Notifications**. Avant, c'était un onglet sous **Profil > Préférences** (depuis la 7.3.0). Elle ne s'affiche que si votre rôle vous permet de voir des jobs (`showJobs`).

---

## Les activer

Activez **Notifications de bureau**, choisissez ce qui en déclenche une, puis **Enregistrer**. Les choix s'affichent sous l'interrupteur une fois celui-ci activé.

- Le navigateur demande son autorisation la première fois ; accordez-la.
- Les choix sont gardés dans ce navigateur, refaites-les donc dans un autre. Un choix fait avant la 7.12.0 est repris.
- Si le navigateur bloque le site, l'interrupteur reste désactivé et l'indique : autorisez les notifications pour le site dans les paramètres du navigateur, puis réactivez-le.
- Le site doit être en `https` : un site en simple `http` ne peut pas afficher de notifications.

---

## Ce qui en déclenche une

Chaque événement a son propre choix : **Désactivé**, pour vos jobs, ou pour ceux de tout le monde :

| Événement | Quand | Choix | Au départ |
|---|---|---|---|
| **Fin des jobs** | Un job qu'aucune planification ni **Exécuter plus tard** n'a lancé se termine, de quelque façon que ce soit | **Mes jobs**, **Jobs de tous** | **Mes jobs** |
| **Échec des jobs** | Un job, même planifié, échoue, est interrompu, rejeté ou abandonné, ou finit avec un avertissement | **Mes jobs**, **Jobs de tous** | **Désactivé** |
| **Début des jobs planifiés** | Une planification ou **Exécuter plus tard** lance un job | **Mes planifications**, **Toutes les planifications** | **Désactivé** |
| **Fin des jobs planifiés** | Un job lancé par une planification ou par **Exécuter plus tard** se termine | **Mes planifications**, **Toutes les planifications** | **Désactivé** |
| **Jobs en attente d'approbation** | Un job s'arrête pour une approbation | **À approuver par moi**, **Ceux de tous** | **À approuver par moi** |

- **Mes planifications** sont les jobs que vous avez planifiés avec **Exécuter plus tard**. Les planifications récurrentes n'appartiennent à personne : seul **Toutes les planifications** les inclut donc.
- **À approuver par moi** sont les jobs que vous pouvez approuver.
- Les choix **Ceux de tous** et équivalents ne s'affichent que si votre rôle voit tous les jobs (`showAllJobLogs` ou `manageAllJobs`).

Un job qui correspond à plusieurs choix ne notifie qu'une fois.

---

## Quand elles arrivent

C'est l'application elle-même qui les déclenche, elle doit donc être ouverte :

- Seulement tant qu'un onglet AnsibleForms est ouvert, même en arrière-plan.
- Une fois, quel que soit le nombre d'onglets ouverts.
- Pas pour les étapes d'un job multistep, seulement pour le job lui-même.
- Pas pour le job que vous êtes en train de regarder, ni pour l'approbation d'un job que vous avez lancé vous-même.

Un clic sur une notification ouvre son job ; un clic sur une approbation ouvre les jobs en attente d'approbation.

---

## Approuver et Rejeter sur la notification

Dans Chrome et Edge, la notification d'une approbation a **Approuver** et **Rejeter**, qui votent immédiatement, sans commentaire.

- Firefox et Safari affichent la notification sans eux.
- Un site avec un certificat auto-signé n'affiche pas de boutons non plus.
- Depuis la 7.12.0, elle se ferme d'elle-même dès que le job n'attend plus votre vote.

Les autres façons de répondre sont décrites dans [Répondre à une approbation](approvals/answering.html#where-you-can-answer).
