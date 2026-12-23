---
layout: default
title: "Resolução de problemas"
parent: "Sessões e tokens"
nav_order: 5
translated_from: b3ff6e7c36acadb3a2a20dbcb1d5de4a71d68f89
---

# Resolução de problemas
{: .no_toc }

Utilizadores cuja sessão termina cedo demais, e scripts que recebem 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: comece pelo que o utilizador ou o script vê.

---

## A sessão dos utilizadores termina cedo demais

| Quando acontece | Porquê | O que fazer |
|---|---|---|
| Depois de cada reinício | `ACCESS_TOKEN_SECRET` não está definida, por isso cada arranque cria uma chave nova | [Defina-a](signing-key.html#setting-it) |
| Depois de uma noite ou de um fim de semana | O navegador esteve inativo mais tempo do que dura o refresh token | Aumente [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| De vez em quando, com vários nós do controlador | Os nós não têm o mesmo `ACCESS_TOKEN_SECRET` | Dê o mesmo a todos |
| Logo depois de alterar a palavra-passe | Uma nova palavra-passe termina todas as sessões, incluindo esta | Nada: inicie sessão com a nova |
| Segundos ou minutos depois de cada início de sessão | Uma validade sem unidade, lida como milissegundos | Escreva `30m` ou `24h`, não um número sozinho |

---

## Um script recebe 401

O token não é aceite. Verifique estes pontos, por ordem:

1. **Expirou, ou foi terminado.** Já não está então no separador **Tokens de API** do utilizador: crie um novo.
2. **O utilizador alterou a sua palavra-passe, ou foi bloqueado.** Qualquer dos dois termina todos os seus tokens de API.
3. **`ACCESS_TOKEN_SECRET` mudou**, ou não está definida e a aplicação foi reiniciada. O separador pode ainda listar o token.
4. **O cabeçalho está errado.** É `Authorization: Bearer <token>`, numa só linha.

---

## A criação de um token é recusada

| Mensagem | Porquê |
|---|---|
| `Your role does not allow API tokens` | Nenhuma das funções do utilizador dá `allowApiTokens`, ou uma delas define-a como `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | Um utilizador SSO não confirmou no fornecedor nos últimos 10 minutos. Terminar e voltar a iniciar sessão não basta: use **Novo token** no perfil, que volta a pedir o início de sessão ao fornecedor |
| `An API token cannot make another API token` | O pedido foi enviado com um token de API, ou com o token de um [fornecedor JWT](../authentication/jwt.html), em vez de uma sessão |

---

## A resposta é 429

Falharam demasiados inícios de sessão, ou vieram demasiados pedidos de início de sessão de um só endereço: a conta ou o endereço fica retido durante algum tempo. Os limites estão descritos em [Endurecimento](../security/hardening.html).
