---
layout: default
title: "Utilisateurs et groupes externes"
parent: "Utilisateurs et groupes"
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
translated_from: 60a8fa25ce9bcd6dd565b11663a122b876bd518b
---

# Utilisateurs et groupes externes
{: .no_toc }

Les utilisateurs et les groupes de LDAP, Entra ID et OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : les utilisateurs et groupes externes viennent de LDAP, d'Entra ID ou d'OIDC. Cette page dit ce que l'application en conserve.

---

## La page d'un utilisateur externe

Un utilisateur LDAP, Entra ID ou OIDC a sa page à `/settings/users/<source>/<name>`, avec `ldap`, `azuread` ou `oidc` comme source, par exemple `/settings/users/ldap/jdoe`. Elle montre ce qui a été enregistré lors de la dernière connexion de l'utilisateur, en lecture seule, puisque c'est l'annuaire ou le fournisseur d'identité qui détermine qui est l'utilisateur et quels sont ses groupes. Seuls l'interrupteur **Autoriser la connexion** et les rôles peuvent être modifiés ici.

Ses onglets sont ceux d'un utilisateur local. **Détails** contient l'interrupteur **Autoriser la connexion**, le nom d'utilisateur, l'origine, le nom, l'e-mail, quand l'utilisateur a été vu la première fois et sa dernière connexion. L'interrupteur est écrit par **Enregistrer**. **Groupes** liste les groupes de la dernière connexion. **Rôles** liste les rôles de l'utilisateur, avec **Ajouter un rôle** et **Retirer du rôle** pour ceux qui nomment l'utilisateur lui-même. **Jetons d'API** liste les jetons d'API de l'utilisateur, et **Révoquer** met fin à l'un d'eux immédiatement.

---

## Terminer les sessions et oublier un utilisateur

En haut à droite, **Terminer les sessions** déconnecte l'utilisateur partout, tout de suite. **Oublier** supprime la fiche, qui revient à sa prochaine connexion ; ses jobs, jobs enregistrés et planifications restent. Un utilisateur bloqué ne peut pas être oublié, car cela le laisserait entrer à nouveau : le serveur répond `409`, autorisez donc d'abord sa connexion. Un utilisateur listé seulement parce qu'un rôle le nomme n'a pas encore de fiche, il n'y a donc rien à oublier.

Les groupes de cette fiche sont aussi les groupes avec lesquels fonctionne la session de l'utilisateur, lus en direct. Oublier un utilisateur connecté le laisse sans groupes, et sans les rôles que ces groupes donnent, jusqu'à ce qu'il se reconnecte.

---

## La page d'un groupe externe

Un groupe externe a sa page à `/settings/groups/<source>/<name>`, avec les onglets **Détails**, **Utilisateurs** (ceux qui en faisaient partie à leur dernière connexion), **Rôles** et **Formulaires**. Elle est en lecture seule, sauf pour ses rôles : **Ajouter un rôle** et **Retirer du rôle** dans l'onglet **Rôles** changent les rôles qui nomment le groupe.
