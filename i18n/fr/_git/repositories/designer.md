---
layout: default
title: "Concepteur et push"
parent: "Dépôts git"
nav_order: 4
translated_from: 28b6311b981eaca9e46e8e4fc93ada3bb2d7a08a
---

# Concepteur et push
{: .no_toc }

Modifier des formulaires dans le concepteur et les pousser vers le dépôt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Modifier et pousser depuis le concepteur

Avec un dépôt utilisé pour les formulaires, le concepteur modifie les fichiers de son arbre de travail et les pousse vers le dépôt distant.

| Bouton | Ce qu'il fait |
|---|---|
| **Enregistrer (local)** | Écrit les formulaires, les catégories et les constantes dans les arbres de travail, sans commit |
| **Enregistrer (dépôt)** | Committe et pousse les modifications enregistrées ; activé dès qu'il y a des modifications non poussées |
| **Charger (dépôt)** | Fait un pull des dépôts de formulaires et recharge le concepteur, après confirmation si des modifications ne sont pas enregistrées |

Les formulaires restent dans leur dépôt ; les nouveaux attendent, déjà utilisables, dans [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH) jusqu'à ce que vous les poussiez. Un formulaire enregistré dans un sous-dossier garde son chemin relatif : `team/deploy.yaml` est poussé vers `team/deploy.yaml` sous le dossier des formulaires du dépôt. Un nouveau formulaire dont le chemin existe déjà là-bas n'est pas écrasé ; il reste en préparation : renommez-le donc. Avec plusieurs dépôts de formulaires, **Enregistrer (dépôt)** et **Charger (dépôt)** demandent lequel, par défaut celui qui contient le fichier de configuration combiné d'avant, sinon le premier ; depuis la 7.9.0 le push le demande dans la boîte de dialogue de [Pousser un contenu local](#pushing-local-content), avec **Tout pousser** à côté de **Pousser**.

Un push passe par ces étapes, depuis le concepteur comme depuis **Push** sur la page Dépôts :

1. Il indexe toutes les modifications, ou seulement celles du [dossier](adding.html#one-folder-as-the-root) du dépôt quand il en lit un.
2. Il les committe en tant qu'`AnsibleForms`, avec un message qui dit ce qui a été poussé et par qui.
3. Il fait un fetch, un rebase sur le dépôt distant et un push, en réessayant jusqu'à cinq fois.
4. Les paramètres et les connexions que le rebase a apportés du dépôt distant sont lus dans l'application, comme après un pull.

| Poussé depuis | Message de commit |
|---|---|
| Les formulaires, ou le **Push** d'un dépôt **Formulaires** | `Forms sync by <user>` |
| Une autre section du concepteur | `Playbooks sync by <user>`, et de même avec `Vars files`, `Inventories`, `Workflows` ou `Execution environments` |
| Un dépôt qui ne contient que des paramètres et des connexions | Les types qu'il contient, comme `Credentials, runners sync by <user>` |

Un conflit de rebase est abandonné et les fichiers en conflit sont listés ; corrigez-les dans le dépôt distant, ou utilisez **Réinitialiser** sur la page Dépôts.

Quand un unique dépôt de formulaires est cloné vide, AnsibleForms copie la configuration de base et les formulaires dans son arbre de travail, pour qu'un push (**Enregistrer (dépôt)**, ou **Push** sur la page Dépôts) les publie. Pour en savoir plus sur le concepteur, voir [Concepteur et git](../gui/designer-and-git.html).

---

## Pousser un contenu local

Depuis la 7.9.0, un contenu qui n'est encore dans aucun dépôt a aussi un bouton **Pousser**, qui demande où il va, dans la même boîte de dialogue dans chaque section. Un contenu local est un formulaire en mode local (aucun dépôt de formulaires), les catégories ou les constantes qu'aucun dépôt ne contient, un fichier de playbook, de variables ou de workflow des dossiers locaux, et un [inventaire local](../designer/#local-inventories). Une fois enregistré, son bouton **Pousser**, intitulé **Pousser vers un dépôt**, devient orange. Il ouvre une seule boîte de dialogue : les dépôts de la section dans une liste déroulante, et **Nouveau dépôt** sur sa propre ligne dessous, qui ouvre la boîte de dialogue **Nouveau** des dépôts avec l'usage de la section coché et choisit le nouveau dépôt une fois qu'il est cloné. **Pousser** déplace alors le contenu dans le dépôt choisi et le pousse :

| Section | Ce que fait Pousser |
|---|---|
| **Formulaires** | Un nouveau dépôt de formulaires reprend les formulaires locaux à son premier clone ; le dépôt de formulaires est ensuite committé et poussé |
| **Catégories**, **Constantes** | Leurs fichiers locaux passent dans le dépôt, dans les mêmes fichiers, puis il est poussé |
| **Playbooks**, **Fichiers de variables** | Chaque fichier local passe au même chemin dans le dépôt, puis il est poussé |
| **Workflows** | Le fichier ouvert passe au même chemin dans le dépôt, puis il est poussé |
| **Inventaires** | Seulement un nouveau dépôt : chaque dépôt d'inventaires est un inventaire. Il est nommé d'après l'inventaire, qui y passe une fois le dépôt cloné, et est poussé aussitôt |

Un fichier garde son chemin dans le dépôt. Quand le dépôt a déjà un fichier à un chemin déplacé, le déplacement est refusé et rien ne bouge.

**Nouveau dépôt** demande l'accès à **Paramètres > Connexions > Dépôts** ; sans lui, la liste propose les dépôts qui existent, et s'il n'y en a aucun la boîte de dialogue dit `No repository yet: an admin adds one in Settings > Repositories.` Un contenu déjà dans un dépôt garde son **Pousser** en un clic, qui ne demande rien.
