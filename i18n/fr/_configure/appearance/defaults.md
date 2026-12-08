---
layout: default
title: Valeurs par défaut
parent: Apparence
nav_order: 1
translated_from: 10ca7ddd084d519e1df311e9dad9d9a8943dda09
---

# Valeurs par défaut
{: .no_toc }

Le thème, la langue, les dates et la largeur du menu par défaut
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les valeurs par défaut

**Valeurs par défaut** définit l'apparence de l'application pour un utilisateur qui n'a pas fait son propre choix dans ses [préférences](../profile/preferences.html) ; le choix propre d'un utilisateur l'emporte toujours :

| Champ | Choix | Sans choix |
|---|---|---|
| **Thème par défaut** | Suivre le navigateur, Clair, Sombre ou Couleur, avec l'une des 12 couleurs pour Couleur | Suivre le navigateur (Clair jusqu'à la 7.2) |
| **Langue par défaut** | Les langues de l'application, conservée dans [`DEFAULT_LANGUAGE`](../customization/server.html#env_DEFAULT_LANGUAGE) | Anglais |
| **Vue des formulaires par défaut** | Tuiles ou Liste, pour la page des formulaires | Tuiles |
| **Largeur du menu par défaut** | De 16 à 32 rem, pour les menus de gauche | 21 rem |
| **Fuseau horaire par défaut** | UTC, le navigateur de chaque utilisateur, ou n'importe quel fuseau par son nom | UTC |
| **Format de date par défaut** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` ou `DD.MM.YYYY`, affiché avec la date du jour | `YYYY-MM-DD` |

La langue est une variable d'environnement et s'applique sans redémarrage. Avec [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT) à `0`, la page l'affiche en lecture seule.

La largeur du menu est celle des menus de gauche des utilisateurs qui n'ont pas réglé la leur, en glissant un bord ou dans leurs [préférences](../profile/preferences.html).

Depuis la 7.11.0, la page est répartie dans les onglets des préférences du profil : **Thème** d'abord, puis les autres dans l'ordre alphabétique de leur titre dans la langue de l'utilisateur, en français **Date et heure** (fuseau horaire et format de date, avec un aperçu de l'heure actuelle), **Disposition** (vue des formulaires et largeur du menu) et **Langue**. Sa zone de recherche liste les résultats sous le nom de chaque onglet.

---

## Suivre le navigateur

Depuis la 7.3.0, **Suivre le navigateur** montre à chaque utilisateur le thème clair ou sombre que demande son navigateur, et change avec lui.

C'est la valeur par défaut quand aucun thème par défaut n'est choisi, si bien qu'une nouvelle installation suit le navigateur. Survoler l'une des couleurs de **Couleur** donne un aperçu de l'application dans cette couleur ; le thème que vous aviez revient quand le pointeur s'éloigne, et rien n'est conservé avant **Enregistrer**.
