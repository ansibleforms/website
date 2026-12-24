---
layout: default
title: "Modifier les rôles dans l'application"
parent: "Rôles"
nav_order: 5
translated_from: ea5195e8d27a358197018b067109d82e927fea72
---

# Modifier les rôles dans l'application
{: .no_toc }

La page Rôles, son assistant, et qui peut les modifier
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins : ajoutez et modifiez des rôles sans toucher à un fichier.

Les rôles se modifient sous **Paramètres > Accès > Rôles**, et un enregistrement les réécrit là d'où ils sont lus.

---

## Ajouter un rôle

**Ajouter un rôle** ouvre l'assistant **Nouveau rôle**, en quatre étapes depuis la 7.8.0 :

| Étape | Ce qu'elle demande |
|---|---|
| **Détails** | Le nom, unique parmi les rôles, et la description. **Suivant** attend un nom qu'aucun autre rôle ne porte |
| **Autorisations** | Les [options de rôle](../role-options.html), dans leurs cinq groupes, en partant des valeurs par défaut de tous |
| **Utilisateurs** | Les utilisateurs que nomme le rôle, chacun choisi avec **Ajouter un utilisateur** |
| **Groupes** | Les groupes que nomme le rôle, chacun choisi avec **Ajouter un groupe** |

**Enregistrer**, à la dernière étape, ajoute le rôle et enregistre les rôles ; si l'enregistrement est refusé, l'assistant reste ouvert et rien n'est ajouté. Une ligne de la liste ouvre la page du rôle, avec ses onglets **Détails** (nom, description et autorisations), **Utilisateurs**, **Groupes** et **Formulaires**. **Détails** est écrit par **Enregistrer** ; l'ajout ou le retrait d'un utilisateur ou d'un groupe est enregistré immédiatement. **Ajouter un rôle** est désactivé tant que les rôles ne peuvent pas être enregistrés depuis la page, par exemple quand ils viennent d'un modèle ytt.

---

## Qui peut les modifier

Un utilisateur avec l'option de rôle `showSettings` modifie les rôles ; avec `showAccessSettings` seule, depuis la 7.13.0, ils sont en lecture seule. Seul un admin change qui est admin, par le rôle `admin` ou par un rôle avec l'option `admin`, ou retire une option aux admins. Aucun enregistrement ne peut retirer l'administration, la connexion (`allowLogin`) ou les paramètres (`showSettings`) à l'admin qui enregistre. Un enregistrement est refusé tant que quelqu'un détient le [verrou du concepteur](../../designer/lock.html).

---

## Avec un dépôt

Avec un dépôt pour les rôles, un enregistrement n'écrit que les rôles qu'il a modifiés, chacun dans son propre fichier, les commentaires et les autres entrées gardés, et la modification attend le **Push** du dépôt. Il est refusé tant que le dépôt n'est pas cloné, tant que ses rôles sont un modèle ytt, ou tant que git contient un rôle que l'application refuse : corrigez-le d'abord dans git.
