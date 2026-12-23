---
layout: default
title: "Qui reçoit un rôle"
parent: "Rôles"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Qui reçoit un rôle
{: .no_toc }

Nommer dans un rôle des utilisateurs et des groupes, locaux ou externes
{: .fs-6 .fw-300 }

---

Pour les admins : comment un rôle trouve ses membres, par origine et par nom.

Un rôle nomme ses membres par leur source et leur nom, et un utilisateur reçoit chaque rôle qui le nomme, lui ou l'un de ses groupes.

| Préfixe | Nomme | Correspondance |
|---|---|---|
| `local/` | Un utilisateur ou un groupe local | [Comptes locaux](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un utilisateur LDAP par son nom d'utilisateur, un groupe par son CN, tous deux sensibles à la casse | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un utilisateur Microsoft Entra ID par son UPN, un groupe par son object id (de préférence) ou son nom d'affichage | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un utilisateur OIDC par son `preferred_username`, un groupe tel que le donne le claim de groupes du fournisseur | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, le préfixe Entra ID d'avant la 7.3, fonctionne toujours comme `entraid/`, obsolète et supprimé dans la 8.0 ; l'application écrit `entraid/`. Un bearer token [JWT](../../authentication/jwt.html) est traité comme une connexion OIDC. La façon dont une connexion trouve les groupes d'un utilisateur est décrite dans [De l'utilisateur aux rôles](../../authentication/#from-user-to-roles), et les vues [Compte](../../profile/account.html) et [Autorisations](../../profile/permissions.html) du profil montrent à chaque utilisateur ce qu'il a reçu.
