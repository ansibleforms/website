---
layout: default
title: "Quem recebe uma função"
parent: "Funções"
nav_order: 1
translated_from: 016ef0f0bf7e4e7a406393b32271768fb1f377cb
---

# Quem recebe uma função
{: .no_toc }

Nomear utilizadores e grupos, locais ou externos, numa função
{: .fs-6 .fw-300 }

---

Para administradores: como uma função encontra os seus membros, por origem e nome.

Uma função nomeia os seus membros pela sua origem e pelo seu nome, e um utilizador recebe todas as funções que o nomeiam a ele ou a um dos seus grupos.

| Prefixo | Nomeia | Mapeamento |
|---|---|---|
| `local/` | Um utilizador ou grupo local | [Contas locais](../../authentication/local.html#mapping-to-roles) |
| `ldap/` | Um utilizador LDAP pelo seu nome de utilizador, um grupo pelo seu CN, ambos sensíveis a maiúsculas e minúsculas | [LDAP](../../authentication/ldap.html#mapping-to-roles) |
| `entraid/` | Um utilizador do Microsoft Entra ID pelo seu UPN, um grupo pelo seu object id (preferível) ou nome de apresentação | [Microsoft Entra ID](../../authentication/entra-id.html#mapping-to-roles) |
| `oidc/` | Um utilizador OIDC pelo seu `preferred_username`, um grupo tal como o dá a claim de grupos do fornecedor | [OpenID Connect](../../authentication/oidc.html#mapping-to-roles) |

`azuread/`, o prefixo do Entra ID de antes da 7.3, continua a funcionar como `entraid/`, obsoleto e removido na 8.0; a aplicação escreve `entraid/`. Um token bearer [JWT](../../authentication/jwt.html) corresponde como um início de sessão OIDC. Como um início de sessão encontra os grupos de um utilizador está descrito em [Do utilizador às funções](../../authentication/#from-user-to-roles), e as vistas [Conta](../../profile/account.html) e [Permissões](../../profile/permissions.html) do perfil mostram a cada utilizador o que recebeu.
