---
layout: default
title: "Votre profil"
nav_order: 7
has_children: true
has_toc: false
description: "Votre compte, vos préférences, vos notifications, votre mot de passe, vos autorisations, vos approbations et vos jetons d'API"
permalink: /profile/
translated_from: d9704a397d1d0b9e30bbd3e9813cdeb5a2ab9aff
---

# Votre profil
{: .no_toc }

Votre compte, vos préférences, vos notifications, votre mot de passe, vos autorisations, vos approbations et vos jetons d'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour chaque utilisateur : votre propre compte, vos préférences, vos notifications, votre mot de passe, vos autorisations, vos approbations et vos jetons d'API.

Ouvrez votre profil depuis l'avatar en haut à droite : **Profil**.

---

## Ouvrir une vue

Le menu de gauche liste les vues du profil par ordre alphabétique. Chaque vue a sa propre adresse, pour que vous puissiez y faire un lien direct :

| Vue | Adresse |
|---|---|
| Compte | `/profile/account` |
| Jetons d'API | `/profile/token` |
| Approbations | `/profile/approvals` |
| Notifications | `/profile/notifications` |
| Mot de passe | `/profile/password` |
| Autorisations | `/profile/permissions` |
| Préférences | `/profile/preferences` |

`/profile` seul ouvre la première vue du menu. Les vues que vos rôles n'autorisent pas sont masquées ; leur adresse ouvre plutôt la première vue. **Jetons d'API** n'est affiché que lorsque l'un de vos rôles a l'option de rôle `allowApiTokens`, et **Notifications** que lorsque l'un d'eux a `showJobs`.

**Approbations** et **Notifications** sont nouvelles dans la 7.12.0. **Approbations** confie vos approbations à quelqu'un d'autre en votre absence : voir [Déléguer vos approbations](approvals/delegating.html).

---

## Dans cette section

Chaque sujet est décrit sur sa propre page :

| Page | Contenu |
|---|---|
| [Compte et mot de passe](account.html) | Sous quel nom vous êtes connecté, et comment changer le mot de passe d'un compte local |
| [Préférences](preferences.html) | Langue, thème, dates et largeur du menu |
| [Notifications](notifications.html) | Les notifications de bureau sur vos jobs, et quels jobs en déclenchent une |
| [Autorisations](permissions.html) | Ce que vos rôles vous permettent de faire |
| [Approbations](approvals.html) | Approuver des jobs, et confier vos approbations en votre absence |
| [Jeton d'API](api-token.html) | Créer un jeton pour les scripts et les agents IA |
