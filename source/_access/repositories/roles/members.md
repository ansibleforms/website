---
layout: default
title: Who gets a role
parent: Roles
nav_order: 1
---

# Who gets a role
{: .no_toc }

Name users and groups, local or external, in a role
{: .fs-6 .fw-300 }

---

For admins: how a role finds its members, by source and name.

A role names its members by their source and their name, and a user gets every role that names them or one of their groups.

| Prefix | Names | Mapping |
|---|---|---|
| `local/` | A local user or group | [Local accounts](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | An LDAP user by its username, a group by its CN, both case sensitive | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | A Microsoft Entra ID user by its UPN, a group by its object id (preferred) or display name | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | An OIDC user by its `preferred_username`, a group as the provider's groups claim gives it | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, the Entra ID prefix of before 7.3, still works the same as `entraid/`, deprecated and removed in 8.0; the app writes `entraid/`. A [JWT](../../authentication/jwt.html) bearer token is matched as an OIDC sign-in. How a sign-in finds a user's groups is described in [From user to roles](../../authentication/#from-user-to-roles), and the profile's [Account](../../profile/account.html) and [Permissions](../../profile/permissions.html) views show each user what they got.
