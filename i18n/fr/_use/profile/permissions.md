---
layout: default
title: "Autorisations"
parent: "Votre profil"
nav_order: 4
translated_from: 9ed2f29b8c402e95e84944d94f95ced2a96dd901
---

# Autorisations
{: .no_toc }

Ce que vos rôles vous permettent de faire
{: .fs-6 .fw-300 }

---

Les options de rôle sont regroupées en onglets, chacun avec le nombre de ses options dont vous disposez, comme `5/8` :

| Onglet | Options concernant |
|---|---|
| **Accès et intégrations** | Le fait d'être admin, la connexion, l'assistant de chat, le serveur MCP et les jetons d'API |
| **Designer** | L'ouverture du concepteur, la modification des formulaires, playbooks, workflows, inventaires, fichiers de variables et environnements d'exécution, et la gestion des builders |
| **Jobs** | La consultation des jobs et de leurs extravars ou artefacts, la relance, la suppression, la planification et l'enregistrement de jobs, l'envoi de fichiers, et la délégation de vos approbations |
| **Observabilité** | Les pages d'observabilité, le journal du serveur et le journal d'audit |
| **Paramètres** | Les pages de paramètres, toutes ou seulement Apparence, Accès ou Connexions, et les sauvegardes |
| **Autres** | Une option définie à la main dans un rôle et qui ne figure dans aucun autre onglet ; toujours le dernier onglet |

Les autres onglets sont classés par ordre alphabétique. Chaque onglet est un tableau avec les colonnes **Paramètre** (l'option), **Description** (ce qu'elle fait) et **Votre accès** : **Autorisé** ou **Non autorisé**. Une option qui s'applique à cause d'une autre l'indique sous sa description : **Inclus dans** une option dont vous disposez l'active, et **Nécessite** une option qui vous manque la laisse désactivée.

Les options proviennent des `options` de vos rôles ; la page [Rôles](../repositories/role-options.html) explique comment elles se combinent.
