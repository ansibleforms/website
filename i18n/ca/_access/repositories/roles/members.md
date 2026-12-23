---
layout: default
title: "Qui rep un rol"
parent: "Rols"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Qui rep un rol
{: .no_toc }

Nomenar usuaris i grups, locals o externs, en un rol
{: .fs-6 .fw-300 }

---

Per a administradors: com troba un rol els seus membres, per origen i nom.

Un rol nomena els seus membres pel seu origen i el seu nom, i un usuari rep tots els rols que el nomenen a ell o a un dels seus grups.

| Prefix | Nomena | Assignació |
|---|---|---|
| `local/` | Un usuari o un grup local | [Comptes locals](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un usuari LDAP pel seu nom d'usuari, un grup pel seu CN, tots dos distingeixen majúscules i minúscules | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un usuari de Microsoft Entra ID pel seu UPN, un grup pel seu object id (preferit) o pel seu nom de visualització | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un usuari OIDC pel seu `preferred_username`, un grup tal com el dona el claim de grups del proveïdor | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, el prefix d'Entra ID d'abans de la 7.3, continua funcionant igual que `entraid/`, obsolet i eliminat a la 8.0; l'aplicació escriu `entraid/`. Un token bearer [JWT](../../authentication/jwt.html) es compara com un inici de sessió OIDC. Com troba un inici de sessió els grups d'un usuari es descriu a [De l'usuari als rols](../../authentication/#from-user-to-roles), i les vistes [Compte](../../profile/account.html) i [Permisos](../../profile/permissions.html) del perfil mostren a cada usuari què ha rebut.
