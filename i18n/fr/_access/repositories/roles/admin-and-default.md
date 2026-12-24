---
layout: default
title: "Les rôles admin et default"
parent: "Rôles"
nav_order: 2
translated_from: c9733aa5cdd64305272f60730d82841c6891ce53
---

# Les rôles admin et default
{: .no_toc }

Les deux rôles qui sont toujours là
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins : qui a accès à tout, et ce que tout le monde reçoit.

Chaque ensemble de rôles a un rôle `admin` et un rôle `default`, et la page des rôles les affiche tous deux comme **Requis** : un enregistrement sans l'un d'eux est refusé.

---

## Le rôle admin

Les membres de `admin` sont des admins : tous les formulaires, le concepteur, les paramètres et les utilisateurs. Un rôle d'un autre nom rend aussi ses membres admins avec l'[option `admin`](../role-options.html), si bien qu'une équipe garde sa propre nomenclature (`platformAdmins`, `infra_admins`). Quand les rôles ne peuvent pas du tout être lus, les membres de `local/admins` reçoivent quand même le rôle `admin`, pour pouvoir se connecter et les corriger.

---

## Le rôle default

Chaque utilisateur connecté a le rôle `default`, si bien qu'un formulaire avec `roles: [default]` est ouvert à tous ceux qui peuvent se connecter. Il n'y a pas d'accès anonyme : personne ne reçoit ce rôle sans se connecter. Il ne nomme ni groupes ni utilisateurs, puisqu'il s'applique déjà à tout le monde, et ne peut pas non plus définir l'option `admin` ni limiter les identifiants, les coffres de secrets ou les runners. Ses `options` sont les valeurs par défaut de tous, comme décrit dans [Options de rôle](../role-options.html).

---

## Son ancien nom, public

`default` s'appelait `public` avant la 7.0.0, et l'ancien nom fonctionne toujours :

- **Dans un formulaire**, `roles: [public]` correspond toujours à tous les utilisateurs, les formulaires de vos dépôts n'ont donc pas besoin d'être modifiés.
- **Dans la configuration de base**, un rôle appelé `public` est renommé `default` au chargement, après une sauvegarde.
- **Dans un fichier de rôles**, celui du dossier local est renommé dans le fichier. Celui d'un dépôt est servi comme `default`, avec un avertissement dans le journal, jusqu'à ce que vous le renommiez dans git.
- **Dans un modèle ytt**, le rôle n'est renommé que dans ce qu'il produit, avec un avertissement ; la 8.0 y refuse `public`.

Un ensemble de rôles qui a à la fois un rôle `default` et un rôle `public` est refusé, car il s'agit du même rôle.
