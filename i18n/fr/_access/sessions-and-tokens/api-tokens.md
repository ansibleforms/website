---
layout: default
title: "Jetons d'API"
parent: "Sessions et jetons"
nav_order: 2
translated_from: 130e30fa23b75fc1d1ecb6446aa7b8e172ac40fd
---

# Jetons d'API
{: .no_toc }

Qui peut en créer un, combien de temps il vit, et de qui il a les rôles
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : décidez quels utilisateurs peuvent créer des jetons d'API, et gardez un œil dessus. La façon dont un utilisateur en crée un est décrite dans [Jeton d'API](../profile/api-token.html).

---

## Qui peut en créer un

Deux [options de rôle](../repositories/role-options.html) en décident. Depuis la 7.7.0, les admins ont `allowApiTokens` sauf si l'un de leurs rôles la désactive ; tous les autres ont besoin d'un rôle qui la donne :

| Option de rôle | Ce qu'elle permet |
|---|---|
| `allowApiTokens` | Des jetons d'API qui vivent un certain nombre de jours |
| `extendedTokenExpiration` | Avec elle, aussi des jetons qui n'expirent jamais |

Ne les donnez qu'aux rôles qui ont besoin de l'API depuis des scripts, comme un rôle pour l'automatisation :

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

Un admin ne peut pas créer de jeton pour quelqu'un d'autre : un jeton est toujours créé par son propre utilisateur. Pour un pipeline, créez un utilisateur local dédié, avec les seuls rôles dont il a besoin, et connectez-vous avec cet utilisateur pour créer le jeton.

---

## Combien de temps il vit

L'utilisateur choisit le nombre de jours, jusqu'à [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` par défaut) ; une demande plus longue est ramenée à cette valeur.

Un jeton qui n'expire jamais vit 50 ans, et on peut y mettre fin comme à n'importe quel autre. Baisser `API_TOKEN_MAX_DAYS` ne raccourcit pas les jetons déjà créés : révoquez ceux qui vivent trop longtemps.

---

## Ce qui protège sa création

Un jeton d'API survit à la session depuis laquelle il est créé, si bien qu'en créer un demande plus que d'être connecté :

| Règle | Pourquoi |
|---|---|
| Un utilisateur local ou LDAP saisit à nouveau son mot de passe ; un utilisateur SSO se connecte à nouveau chez le fournisseur, 10 minutes avant au plus | Un navigateur laissé ouvert ne peut pas être transformé en un jeton de plusieurs mois |
| Un jeton d'API ne peut pas en créer un autre | Un jeton ne peut pas se survivre à lui-même |
| Le jeton n'est affiché qu'une fois | AnsibleForms ne peut pas l'afficher à nouveau : un jeton perdu est révoqué, et un nouveau est créé |

---

## De qui il a les rôles

Un jeton d'API agit au nom de son utilisateur, avec les rôles que cet utilisateur a maintenant, pas ceux du jour de sa création. Une modification lui parvient en moins de 30 secondes :

- **Un rôle** modifié dans l'application ou dans git.
- **Les groupes d'un utilisateur local**, tels qu'un admin les définit.
- **Les groupes d'un utilisateur LDAP ou SSO**, tels que sa dernière connexion les a enregistrés. Un groupe modifié dans l'annuaire parvient au jeton quand l'utilisateur se reconnecte.

Ce qu'un script fait avec lui est inscrit au journal d'audit sous le nom de l'utilisateur. On ne lui demande pas d'accepter l'[avertissement](../disclaimer.html).

---

## Voir qui en a un

L'onglet **Jetons d'API** de la page d'un utilisateur, sous **Paramètres > Accès > Utilisateurs**, liste ses jetons avec la date de création, d'expiration et de dernière utilisation de chacun. Un jeton qui n'a pas servi depuis longtemps mérite d'être révoqué, avec **Révoquer** dans le menu de sa ligne.
