---
layout: default
title: "Chi riceve un ruolo"
parent: "Ruoli"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Chi riceve un ruolo
{: .no_toc }

Indicare in un ruolo utenti e gruppi, locali o esterni
{: .fs-6 .fw-300 }

---

Per gli admin: come un ruolo trova i suoi membri, per origine e nome.

Un ruolo indica i suoi membri con la loro origine e il loro nome, e un utente riceve ogni ruolo che indica lui o uno dei suoi gruppi.

| Prefisso | Indica | Corrispondenza |
|---|---|---|
| `local/` | Un utente o un gruppo locale | [Account locali](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Un utente LDAP con il suo username, un gruppo con il suo CN, entrambi sensibili alle maiuscole | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Un utente Microsoft Entra ID con il suo UPN, un gruppo con il suo object id (preferibile) o il nome visualizzato | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Un utente OIDC con il suo `preferred_username`, un gruppo come lo dà la claim dei gruppi del provider | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, il prefisso Entra ID di prima della 7.3, funziona ancora come `entraid/`, deprecato e rimosso nella 8.0; l'app scrive `entraid/`. Un bearer token [JWT](../../authentication/jwt.html) viene confrontato come un accesso OIDC. Come un accesso trova i gruppi di un utente è descritto in [Dall'utente ai ruoli](../../authentication/#from-user-to-roles), e le viste [Account](../../profile/account.html) e [Permessi](../../profile/permissions.html) del profilo mostrano a ogni utente cosa ha ricevuto.
