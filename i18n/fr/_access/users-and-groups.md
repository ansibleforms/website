---
layout: default
title: "Utilisateurs et groupes"
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
translated_from: c15f20cd26a116941913f8a9f532b25fb25d9503
---

# Utilisateurs et groupes
{: .no_toc }

Les utilisateurs et groupes locaux, ceux de LDAP et de l'authentification unique à côté, et le blocage d'une connexion
{: .fs-6 .fw-300 }

---

Pour les administrateurs : gérez qui peut se connecter dans **Paramètres > Accès > Utilisateurs** et **Groupes**, avec l'option de rôle `showSettings`. Depuis la 7.13.0, l'[option](repositories/role-options.html) `showAccessSettings` seule suffit, pour les comptes et les groupes qui n'ont pas plus de droits que vous.

L'admin intégré, l'ordre de connexion et la correspondance des rôles des comptes locaux se trouvent sur [Comptes locaux](authentication/local.html).

---

## Les listes

Les listes **Utilisateurs** et **Groupes** montrent les utilisateurs et groupes locaux et, à côté, ceux de LDAP et de l'authentification unique. Un utilisateur ou un groupe LDAP, Entra ID ou OIDC est listé dès qu'il s'est connecté (ou a été vu lors d'une connexion), ou dès qu'un rôle le nomme. La colonne **Origine** indique d'où vient chacun : Local, LDAP, Microsoft Entra ID ou OIDC. Depuis la 7.3.0, la liste **Utilisateurs** a aussi une colonne **Dernière connexion**, qui indique quand chaque utilisateur s'est connecté pour la dernière fois.

Une ligne ouvre la page de son utilisateur ou de son groupe. **Ajouter un utilisateur** et **Ajouter un groupe** en créent un local. Depuis la 7.8.0, les utilisateurs et groupes locaux peuvent aussi être conservés dans un dépôt git, voir [Configuration en tant que code](repositories/config-types.html#users-and-groups).

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Utilisateurs locaux](users-and-groups/local-user.html) | Ajouter un utilisateur, sa page et ses groupes |
| [Groupes locaux](users-and-groups/local-group.html) | Ajouter un groupe, ses utilisateurs et ses rôles |
| [Utilisateurs et groupes externes](users-and-groups/external.html) | Les utilisateurs et les groupes de LDAP, Entra ID et OIDC |
| [Bloquer une connexion](users-and-groups/blocking-a-sign-in.html) | Empêcher un utilisateur d'entrer sans rien supprimer |
| [Comptes qui donnent l'administration](users-and-groups/admin-accounts.html) | Les utilisateurs et les groupes que seul un admin peut modifier |
