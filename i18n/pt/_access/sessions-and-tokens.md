---
layout: default
title: "Sessões e tokens"
nav_order: 5
has_children: true
has_toc: false
translated_from: e815e95741f4052e70cdafa49cff7993263e0863
---

# Sessões e tokens
{: .no_toc }

Quanto duram um início de sessão e um token de API, e o que os termina antes do tempo
{: .fs-6 .fw-300 }

---

Para administradores: defina durante quanto tempo os utilizadores ficam com a sessão iniciada, e saiba como terminar de imediato uma sessão ou um token.

---

## O que dá acesso

Tudo o que chama o AnsibleForms apresenta um token, e há três tipos:

| Token | Quem o usa | Quanto dura |
|---|---|---|
| Uma **sessão** | Um navegador, depois de um início de sessão | Enquanto for usada; `24h` sem uso por predefinição, consulte [Sessões do navegador](sessions-and-tokens/sessions.html) |
| Um **token de API** | Um script, um pipeline ou um agente de IA, em nome do utilizador que o criou | Os dias escolhidos quando é criado, `90` no máximo por predefinição, ou para sempre, consulte [Tokens de API](sessions-and-tokens/api-tokens.html) |
| Um **token do seu fornecedor de identidade** | Uma integração que já tem o token do seu utilizador, a partir da 7.10.0 | O que o fornecedor lhe der, consulte [Autenticação JWT](authentication/jwt.html) |

O AnsibleForms assina os dois primeiros com uma mesma chave, e guarda uma lista dos que terminou, partilhada por todos os nós da aplicação. Assim, uma sessão ou um token de API podem sempre ser terminados antes de expirarem.

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Sessões do navegador](sessions-and-tokens/sessions.html) | Como uma sessão se mantém viva, quanto dura, e quando uma função nova lhe chega |
| [Tokens de API](sessions-and-tokens/api-tokens.html) | Quem pode criar um, quanto tempo vive, e de quem são as funções que tem |
| [Terminá-los antes do tempo](sessions-and-tokens/ending.html) | Terminar a sessão de um utilizador, revogar um token, ou terminar todas as sessões de uma vez |
| [A chave de assinatura](sessions-and-tokens/signing-key.html) | A chave por trás de cada token, num nó ou em vários |
| [Resolução de problemas](sessions-and-tokens/troubleshooting.html) | Utilizadores cuja sessão termina cedo demais, e scripts que recebem 401 |
