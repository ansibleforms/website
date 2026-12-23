---
layout: default
title: "Rôles"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Rôles
{: .no_toc }

Quels formulaires voient les utilisateurs, et ce qu'ils peuvent faire dans l'application
{: .fs-6 .fw-300 }

---

Pour les admins : les rôles disent qui peut se connecter, quels formulaires chaque utilisateur voit et exécute, et ce qu'il peut faire d'autre dans l'application.

---

## Comment fonctionnent les rôles

Un rôle nomme des utilisateurs et des groupes, et tous ceux qu'il nomme reçoivent ce qu'il donne. Un formulaire liste dans son `roles` les rôles qui peuvent l'exécuter.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # qui reçoit le rôle
    options:
      allowJobRelaunch: true     # ce qu'il leur permet de faire
```

| Question | Où se trouve la réponse |
|---|---|
| Quels formulaires voit un utilisateur ? | Ceux qui listent l'un de ses rôles, voir [Formulaires](../forms/) |
| Que peut-il faire d'autre dans l'application ? | Les `options` du rôle : [Options de rôle](role-options.html) |
| Et si un utilisateur a plusieurs rôles ? | Il voit les formulaires de tous ; une option que l'un d'eux désactive reste désactivée : [Comment se combinent plusieurs rôles](role-options.html#how-several-roles-combine) |
| Et si aucun rôle ne nomme un utilisateur ? | Il a quand même le [rôle `default`](roles/admin-and-default.html#the-default-role), comme tout utilisateur connecté |

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Qui reçoit un rôle](roles/members.html) | Nommer dans un rôle des utilisateurs et des groupes, locaux ou externes |
| [Les rôles admin et default](roles/admin-and-default.html) | Les deux rôles qui sont toujours là |
| [Champs d'un rôle](roles/fields.html) | Tout ce qu'un rôle peut contenir |
| [Options de rôle](role-options.html) | Ce qu'un rôle permet à ses membres, et comment se combinent plusieurs rôles |
| [Modifier les rôles dans l'application](roles/editing.html) | La page Rôles, son assistant, et qui peut les modifier |
| [Où sont conservés les rôles](roles/files.html) | Dans un dépôt git, ou dans un dossier local |
