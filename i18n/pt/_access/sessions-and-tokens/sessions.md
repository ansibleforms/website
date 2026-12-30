---
layout: default
title: "Sessões do navegador"
parent: "Sessões e tokens"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sessões do navegador
{: .no_toc }

Como uma sessão se mantém viva, quanto dura, e quando uma função nova lhe chega
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que acontece entre o início e o fim de uma sessão.

---

## Como funciona uma sessão

Um início de sessão, com palavra-passe ou por início de sessão único, dá ao navegador dois tokens:

| Token | Para que serve | Dura |
|---|---|---|
| Access token | Enviado com cada pedido | `30m` por predefinição |
| Refresh token | Obtém um novo par de tokens quando o access token expirou | `24h` por predefinição, e funciona uma só vez |

1. O navegador envia o seu access token com cada pedido.
2. Quando esse token expira, o navegador pede um novo par com o seu refresh token, e volta a enviar o pedido. O utilizador não nota nada.
3. O novo refresh token volta a durar o seu tempo completo, por isso uma sessão em uso não termina.
4. Um navegador que fica ausente mais tempo do que dura o refresh token volta à página de início de sessão.

Os tokens ficam no armazenamento local do navegador: todos os separadores partilham a sessão, e fechar o navegador não a termina. **Terminar sessão** sim.

---

## Quanto dura

Duas definições decidem-no. Uma alteração guardada em **Definições > Sistema > Segurança**, no separador **Tokens** (**Geral**, no separador **Autenticação**, até à 7.13), aplica-se sem reiniciar, aos tokens dados a partir desse momento:

| Definição | Predefinição | O que decide |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Durante quanto tempo se poderia usar um access token intercetado, e quando é que uma função nova chega ao utilizador |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Durante quanto tempo um navegador inativo mantém a sessão iniciada |

Escreva a unidade com o número: `15m`, `8h` ou `7d`. Um número sozinho é lido como milissegundos.

Por exemplo, isto termina a sessão de um navegador ao fim de oito horas sem uso, para que os utilizadores iniciem sessão uma vez por dia de trabalho:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Em qualquer caso, um refresh token é esquecido ao fim de 30 dias, pelo [processo do sistema](../jobs/system-tasks.html) **Remover tokens expirados**. Um `ACCESS_TOKEN_REFRESH_EXPIRATION` mais longo mantém por isso a sessão de um navegador inativo durante 30 dias no máximo.

---

## Quando uma alteração de funções lhe chega

As funções de uma sessão e as suas opções são calculadas de novo cada vez que o navegador obtém um novo par de tokens:

| O que mudou | Quando chega a um utilizador com sessão iniciada |
|---|---|
| Uma função, na aplicação ou no git | No novo par seguinte, portanto dentro de `ACCESS_TOKEN_EXPIRATION` |
| Os grupos de um utilizador local | O mesmo |
| Os grupos de um utilizador LDAP ou SSO, no seu diretório ou fornecedor | No seu início de sessão seguinte, pois é então que os grupos são lidos |

Um utilizador que não possa esperar termina a sessão e volta a iniciá-la. Para retirar o acesso de imediato, [termine as suas sessões](ending.html).
