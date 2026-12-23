---
layout: default
title: "Préférences"
parent: "Votre profil"
nav_order: 2
translated_from: 89502d773e4c3c8559cc71c6f8f4f4a1199408ec
---

# Préférences
{: .no_toc }

Langue, thème, dates et largeur du menu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les préférences

La vue Préférences change l'apparence d'AnsibleForms pour vous. Chaque choix est stocké dans le navigateur où vous le faites : un autre navigateur ou un autre ordinateur repart donc des valeurs par défaut.

| Paramètre | Choix | Aussi modifiable depuis |
|---|---|---|
| Langue | Català, Deutsch, English, Español, Français, Italiano, Nederlands, Polski, Português, 日本語 (japonais), 简体中文 (chinois simplifié) | le drapeau dans l'en-tête |
| Thème | Suivre le navigateur, Clair, Sombre, ou Couleur (un en-tête dans la couleur de votre choix) | l'icône du soleil dans l'en-tête |
| Affichage des formulaires | Tuiles ou Liste | le bouton de la page Formulaires |
| Largeur du menu | De 16 à 32 rem | en glissant le bord d'un menu |
| Fuseau horaire | UTC, le fuseau de ce navigateur, ou n'importe quel fuseau par son nom | uniquement ici |
| Format de date | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY` | uniquement ici |

Depuis la 7.11.0, la vue est organisée en onglets, chacun à sa propre adresse (`/profile/preferences/<tab>`) : **Thème** d'abord, puis les autres dans l'ordre alphabétique de leur titre dans votre langue, en français **Date et heure** (fuseau horaire et format de date), **Disposition** (affichage des formulaires et largeur du menu, à `/profile/preferences/appearance`) et **Langue**. La zone de recherche au-dessus liste les paramètres correspondants sous le nom de leur onglet. Un choix reste un brouillon jusqu'à **Enregistrer**, et quitter la vue avec une modification non enregistrée demande d'abord confirmation.

**Suivre le navigateur** passe en clair ou en sombre comme le navigateur, et change avec lui. C'est le thème par défaut depuis la 7.3.0, sauf si votre administrateur en choisit un autre. Survoler une couleur du thème **Couleur**, ici ou dans le menu des thèmes de l'en-tête, donne un aperçu de l'application dans cette couleur, et le thème précédent revient quand le pointeur quitte la palette ; rien ne change avant un clic.

---

## Les menus de gauche

Depuis la 7.11.0, les menus de gauche du Designer, des Paramètres, des Jobs et de votre profil, et la liste des catégories de la page des formulaires, se redimensionnent et se masquent.

Glissez le bord droit d'un menu de gauche pour lui donner une largeur de 16 à 32 rem, 21 rem sauf si votre administrateur a défini une autre valeur par défaut : tous les menus de gauche prennent la nouvelle largeur. Un double-clic sur le bord rétablit la largeur par défaut.

Le bouton du menu, trois traits avant le logo dans l'en-tête, masque le menu de gauche et l'affiche de nouveau. Au survol, ses traits deviennent une flèche qui pointe là où un clic emmène le menu : à gauche quand il est affiché, à droite quand il est masqué. Le bouton n'apparaît que sur les pages avec un menu de gauche, et à partir de la largeur d'une tablette, car sur un téléphone le menu se place au-dessus de la page.

La largeur, et le fait que le menu soit masqué, sont conservés dans ce navigateur comme les autres préférences.

---

## Notifications de bureau

Depuis la 7.12.0, les notifications de bureau ont leur propre vue, **Profil > Notifications**, décrite dans [Notifications](notifications.html) ; avant, c'était un onglet ici.

---

## Fuseau horaire

Les dates et heures dans tout AnsibleForms sont affichées dans le fuseau horaire que vous sélectionnez. Cela inclut les heures de début et de fin des jobs, le journal d'audit, la page de statut, les sauvegardes, les jobs enregistrés, et l'expiration d'un jeton d'API. Une fois enregistré, le nouveau fuseau horaire s'applique immédiatement sur toutes les pages, sans rechargement. Une heure est suivie du nom court de son fuseau, comme `2026-10-12 09:00:00 CEST`.

Tant que vous n'en choisissez pas, c'est le fuseau horaire défini par votre administrateur pour tout le monde qui s'applique (**Paramètres > Apparence > Valeurs par défaut**, voir [Apparence](../appearance.html)), **UTC** sauf modification. **Ce navigateur** suit le fuseau horaire de votre ordinateur, et la liste contient tous les fuseaux par leur nom, comme `Europe/Madrid`. La carte affiche l'heure actuelle dans le fuseau et le format sélectionnés.

---

## Format de date

Le format de date définit comment se lit la partie date de chaque date, chaque choix étant affiché avec la date du jour : `YYYY-MM-DD` (2026-10-12), `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`. Tant que vous n'en choisissez pas, le format de date par défaut de votre administrateur s'applique, `YYYY-MM-DD` sauf modification. Comme les autres choix, il est conservé dans ce navigateur.

---

## Ce qui garde les heures du serveur

Deux exceptions gardent les heures propres au serveur :

- **Le journal du serveur et la sortie des jobs** sont du texte qui contient les heures que le serveur y a écrites.
- **Les heures que vous saisissez**, comme le moment où un job planifié doit s'exécuter, et les planifications cron, fonctionnent comme avant.
