---
layout: default
title: "Terminá-los antes do tempo"
parent: "Sessões e tokens"
nav_order: 3
translated_from: 1b3a237aea98cb224921e6dbe9581edaa9acf61a
---

# Terminá-los antes do tempo
{: .no_toc }

Terminar a sessão de um utilizador, revogar um token, ou terminar todas as sessões de uma vez
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: um token termina normalmente quando expira. Estes acontecimentos terminam-no de imediato, em todos os nós da aplicação.

---

## O que os termina antes do tempo

Cada acontecimento termina um início de sessão, um token de API, ou tudo o que o utilizador tem:

| Evento | O que termina |
|-------|-----------|
| **Terminar sessão** | Só esse início de sessão: o seu access token e o seu refresh token. Os outros navegadores e tokens de API do utilizador continuam |
| Uma alteração de palavra-passe, pelo utilizador ou por um administrador | Todas as sessões e todos os tokens de API do utilizador, em todos os dispositivos |
| O interruptor **Permitir início de sessão** de um utilizador desligado, ou um utilizador local eliminado | Todas as sessões e todos os tokens de API do utilizador |
| **Terminar sessões** na página de um [utilizador externo](../users-and-groups/external.html) (LDAP ou SSO) | Todas as sessões e todos os tokens de API do utilizador; pode voltar a iniciar sessão a menos que esteja bloqueado |
| **Revogar** num token de API | Só esse token de API |

Um token de um fornecedor de [Autenticação JWT](../authentication/jwt.html) não é do AnsibleForms: nem **Terminar sessões** nem uma revogação o terminam. Desligar o **Permitir início de sessão** do utilizador faz com que seja recusado em 30 segundos; caso contrário, dura até à validade dada pelo próprio fornecedor.

---

## Qual usar

Escolha a ação mais limitada que resolva o caso:

| Situação | O que fazer |
|---|---|
| Um utilizador deixou um navegador aberto algures | Um utilizador LDAP ou SSO: **Terminar sessões**. Um utilizador local: defina uma nova palavra-passe, na sua página |
| Um utilizador deixa a empresa | Desligue **Permitir início de sessão**: consulte [Bloquear um início de sessão](../users-and-groups/blocking-a-sign-in.html) |
| Um token de API foi divulgado | Use **Revogar**, no separador **Tokens de API** do utilizador, e crie um novo |
| Não sabe o que foi divulgado | [Terminar todas as sessões de uma vez](#ending-every-session-at-once) |

Só um administrador o pode fazer a uma conta que a função admin nomeia: consulte [Contas que dão administração](../users-and-groups/admin-accounts.html).

---

## A partir de um script

Um script termina o seu próprio token de API ao terminar sessão com ele, por exemplo no fim de um pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

O script de um administrador lista e revoga os tokens de um utilizador, ou termina as suas sessões, com estas chamadas:

| Chamada | O que faz |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Lista os tokens de API de um utilizador local, cada um com o seu `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Revoga um deles |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | A mesma lista para um utilizador externo, com `ldap`, `azuread` ou `oidc` como origem |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Revoga um deles |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Termina todas as sessões e todos os tokens de API de um utilizador externo |

---

## Terminar todas as sessões de uma vez

Alterar [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) termina todas as sessões e todos os tokens de API da instância no arranque seguinte. Todos voltam a iniciar sessão, e cada script precisa de um novo token de API. Consulte [A chave de assinatura](signing-key.html).
