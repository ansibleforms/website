---
layout: default
title: "Annonces"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Annonces
{: .no_toc }

Des messages sous l'en-tête pour tous, comme une fenêtre de maintenance, chacun de son début à sa fin
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : informez tous les utilisateurs d'une fenêtre de maintenance ou d'un incident, dans **Paramètres > Apparence > Annonces**.

La page nécessite l'option de rôle `showSettings` ou `showAppearanceSettings`. Depuis la 7.3.0, c'est une seule liste, et chaque annonce a sa propre page et son interrupteur Activée.

---

## Où elles s'affichent

Les annonces s'affichent sous forme de ligne sous l'en-tête de chaque page, pour chaque utilisateur connecté, chacune dans la couleur de son type.

Plusieurs annonces activées peuvent s'afficher en même temps, la plus récente en premier. La page de connexion et un formulaire intégré dans un autre site n'en affichent aucune.

Chacune a un bouton de fermeture. Une annonce fermée reste fermée dans cet onglet du navigateur jusqu'à la fermeture de l'onglet, ou jusqu'à ce que son message ou sa date de fin change. Une annonce enregistrée atteint tous les navigateurs ouverts en même temps ; celle qui atteint sa date de début ou de fin s'y affiche ou s'y masque en moins d'une minute.

---

## En ajouter une

**Ajouter une annonce** ouvre un assistant en deux étapes. **Message** demande ce qu'elle dit :

| Champ | Signification |
|---|---|
| **Message** | Le texte, 500 caractères au plus. Obligatoire. |
| **Type** | Sa couleur et son icône : bleu pour Info (par défaut), ambre pour Avertissement, rouge pour Danger |

**Quand** demande quand elle s'affiche :

| Champ | Signification |
|---|---|
| **Date de début** | Elle s'affiche à partir de ce moment. Laissez vide pour l'afficher tout de suite. |
| **Date de fin** | À ce moment, elle est masquée et supprimée. Laissez vide pour la garder jusqu'à ce que vous la supprimiez. |

La date de fin doit être postérieure à la date de début, et se situer dans le futur.

---

## La liste

**Paramètres > Apparence > Annonces** liste toutes les annonces qui ne sont pas terminées, avec ces colonnes :

| Colonne | Signification |
|---|---|
| **Activée** | Si elle s'affiche sous l'en-tête de son début à sa fin (depuis la 7.3.0) |
| **Message** | Le texte sous l'en-tête |
| **Type** | Info, Avertissement ou Danger |
| **Date de début** | Quand elle commence à s'afficher ; `–` quand elle s'affiche tout de suite |
| **Date de fin** | Quand elle se termine ; `–` quand elle s'affiche jusqu'à sa suppression |
| **Créée par** | Qui l'a ajoutée |

Un clic sur une ligne, ou **Modifier** dans le menu de sa ligne, ouvre la page de l'annonce. Le menu propose aussi **Activer** ou **Désactiver**, et **Supprimer**.

Une fois sa date de fin passée, une annonce est supprimée : la liste ne garde que celles à venir et celles qui s'affichent.

---

## La page d'une annonce

Depuis la 7.3.0, chaque annonce s'ouvre sur sa propre page, à `/settings/announcements/<id>`, avec un seul onglet, **Détails**.

Elle contient le message, le type, les dates de début et de fin et l'interrupteur **Activée**, tous écrits par **Enregistrer**. **Supprimer** retire l'annonce. Le titre de la page la nomme par les premiers caractères de son message.

---

## Activer ou désactiver une annonce

Depuis la 7.3.0, chaque annonce s'active ou se désactive séparément, avec son interrupteur **Activée**.

Une nouvelle annonce est activée. **Désactiver** dans le menu de sa ligne la masque immédiatement sous l'en-tête et la garde dans la liste, et **Activer** l'affiche à nouveau de sa date de début à sa date de fin. L'interrupteur **Activée** sur sa page fait la même chose une fois enregistré avec **Enregistrer**.

---

## Les annonces en tant que code

Depuis la 7.8.0, le [seed de configuration](seed/) peut déclarer des annonces dans sa section `announcements`, et un dépôt peut les contenir pour la [configuration en tant que code](repositories/config-as-code.html).

Une annonce y a aussi un nom, qui sert à la retrouver. Voir [Étiquettes et annonces](repositories/config-types.html#labels-and-announcements) pour le format. Une annonce déclarée dans le seed reste modifiable dans l'application, et la prochaine application du seed réécrit ses valeurs là où elles diffèrent.

---

## L'interrupteur Afficher les annonces de la 7.2

Jusqu'à la 7.2, un onglet **Général** avait un interrupteur **Afficher les annonces** qui les activait ou désactivait toutes à la fois.

Depuis la 7.3.0, cet interrupteur a disparu. S'il était désactivé, la mise à jour désactive toutes les annonces, si bien qu'aucune ne commence à s'afficher : réactivez celles que vous voulez.
