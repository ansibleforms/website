---
layout: default
title: "Versions"
parent: "Avertissement"
nav_order: 2
translated_from: e1005be5280055be5157552984ddfeb270d12560
---

# Versions
{: .no_toc }

Ajouter, activer, modifier et supprimer une version de l'avertissement
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : chaque version conserve un texte tel qu'il a été accepté, si bien que vous pouvez toujours dire ce qu'un utilisateur a accepté.

---

## La liste des versions

Depuis la 7.3.0, **Paramètres > Accès > Avertissement** liste les versions, la plus récente en premier :

| Colonne | Signification |
|---|---|
| **Activé** | Si c'est la version qu'acceptent les utilisateurs ; une au plus est activée |
| **Version** | Son numéro, compté à partir de 1 |
| **Titre** | Le titre de sa boîte de dialogue |
| **Publiée par** | Qui l'a ajoutée |
| **Publiée** | Quand |
| **Acceptations** | Combien d'utilisateurs l'ont acceptée |

Un clic sur une ligne, ou **Modifier** dans le menu de sa ligne, ouvre la [page de la version](#a-versions-page). Le menu propose aussi **Activer** ou **Désactiver**, et **Supprimer**.

---

## Ajouter une version

**Ajouter un avertissement** ouvre une boîte de dialogue pour une nouvelle version, avec le numéro suivant, qui n'est pas activée tant que vous ne l'activez pas :

| Champ | Signification |
|---|---|
| **Titre** | Le titre de la boîte de dialogue, comme Conditions d'utilisation, 200 caractères au maximum |
| **Texte** | Ce que les utilisateurs acceptent, 20000 caractères au plus. Texte brut : les retours à la ligne sont conservés |
| **Case** | Ce que les utilisateurs cochent avant de pouvoir accepter, au départ « J'ai lu et j'accepte ces conditions. », 200 caractères au maximum |

Les trois sont obligatoires. La version activée jusque-là reste celle qu'acceptent les utilisateurs, si bien qu'un nouveau texte peut être préparé à l'avance.

---

## La page d'une version

Depuis la 7.3.0, chaque version a sa propre page, avec deux onglets :

| Onglet | Ce qu'il contient |
|---|---|
| **Détails** | Le titre, le texte, le libellé de la case et l'interrupteur **Activée**, tous écrits par **Enregistrer** |
| **Acceptations** | Qui a accepté cette version, voir [Acceptations](acceptances.html) |

**Aperçu** montre la boîte de dialogue telle que la verront les utilisateurs, avec vos modifications avant leur enregistrement. La zone de recherche au-dessus des onglets cherche dans les deux à la fois : les champs sous **Détails** et les lignes sous **Acceptations**.

---

## Activer une version

**Activer** dans un menu de ligne, ou l'interrupteur **Activé** sur la page de la version, fait de cette version celle qu'acceptent les utilisateurs et désactive les autres.

On ne redemande pas aux utilisateurs qui ont déjà accepté cette version : une version antérieure peut donc être réactivée sans redemander à tout le monde.

**Désactiver** sur la version activée désactive l'avertissement jusqu'à ce qu'une version soit de nouveau activée ; les versions et les acceptations restent.

---

## Modifier le texte

**Enregistrer** sur un titre, un texte ou un libellé de case modifié que des utilisateurs ont déjà accepté demande **Redemander à tout le monde ?** :

| Réponse | Ce qui se passe |
|---|---|
| **Redemander à tout le monde** | Les acceptations de cette version sont effacées, et chaque utilisateur l'accepte à nouveau |
| **Garder comme correction** | Le texte est réécrit, par exemple pour une coquille, et les acceptations comptent toujours : personne n'est sollicité à nouveau |

Une version que personne n'a encore acceptée est enregistrée sans rien demander.

Les deux réponses remplacent le texte que les utilisateurs ont accepté. Quand vous devez le conserver, ainsi que la trace de qui l'a accepté, [ajoutez une nouvelle version](#adding-a-version) et activez celle-là.

---

## Supprimer une version

**Supprimer**, dans le menu de la ligne ou sur la page de la version, retire la version **et la trace de qui l'a acceptée**. Supprimer la version activée désactive l'avertissement.

Pour ne plus rien demander aux utilisateurs mais garder la trace, désactivez plutôt la version.
