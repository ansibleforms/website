---
layout: default
title: "Comptes qui donnent l'administration"
parent: "Utilisateurs et groupes"
nav_order: 5
translated_from: 112c99301725f30e1c9ae69c22dbe81fb4a3b0e9
---

# Comptes qui donnent l'administration
{: .no_toc }

Les utilisateurs et les groupes que seul un admin peut modifier
{: .fs-6 .fw-300 }

---

Pour les administrateurs qui donnent `showSettings` ou, depuis la 7.13.0, `showAccessSettings` à des utilisateurs sans le rôle admin.

Le [rôle admin](../repositories/roles/admin-and-default.html#the-admin-role) nomme des groupes et des utilisateurs locaux, si bien que seul un admin peut modifier les comptes et les groupes qu'il nomme. Depuis la 7.6.0, il en va de même pour tout autre rôle avec l'[option `admin`](../repositories/role-options.html) : ci-dessous, le rôle admin les représente tous. Un utilisateur avec `showSettings` mais sans le rôle admin ne peut ni modifier, ni bloquer, ni changer de groupe, ni supprimer un compte local que nomme le rôle admin (directement ou via l'un de ses groupes), ni en définir le mot de passe ou en révoquer les jetons d'API. Il ne peut pas non plus créer, renommer ou supprimer un groupe que nomme le rôle admin, ni y placer un utilisateur. Il en va de même pour un utilisateur LDAP ou SSO qui correspond au rôle admin : le bloquer, terminer ses sessions, l'oublier et révoquer ses jetons d'API reviennent à un admin. Le serveur répond à une telle requête par `403`.

Un utilisateur avec `showAccessSettings` mais sans `showSettings` est encore plus limité : il ne peut modifier que les comptes et les groupes qui n'ont pas plus de droits que lui, qu'ils soient ou non ceux d'un admin.
