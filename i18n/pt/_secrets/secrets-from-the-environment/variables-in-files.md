---
layout: default
title: "Variáveis num ficheiro"
parent: "Segredos do ambiente"
nav_order: 1
translated_from: 1e6724a21fa742f8e40a087fad8121d483bc0e70
---

# Variáveis num ficheiro
{: .no_toc }

Escrever uma variável no lugar de um segredo, no config seed ou em git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: o que `${VARIABLE}` faz num ficheiro, e onde diferem as regras do seed e as de um repositório.

---

## Escrever uma variável

Uma variável escreve-se como `${NAME}`, com letras, algarismos e `_` no seu nome:

| Escreve | O que acontece |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | O valor da variável é a palavra-passe |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Não é uma variável: não há valores predefinidos |
| `password: $LDAP_BIND_PASSWORD` | Não é uma variável: as chavetas são necessárias |

Escolha nomes que digam para que serve o segredo, e que não sejam uma [definição do servidor](../customization/).

---

## O seed e um repositório

O [config seed](../seed/) e os ficheiros de um [repositório git](../repositories/config-as-code.html) leem as variáveis com regras ligeiramente diferentes:

|  | Config seed | Repositório git |
|---|---|---|
| Onde `${VARIABLE}` é substituída | Em todos os valores de texto | Só nos campos secretos, como `password`, `client_key` ou `api_key`; nos outros fica como está escrita |
| Um segredo escrito em claro | Aceite, por isso tenha o cuidado de usar uma variável | Recusado, e nomeado na saída do pull |
| Uma variável que não está definida | O servidor recusa-se a arrancar, e nomeia-a | A entrada é recusada, e nomeada na saída do pull |
| As variáveis do próprio servidor (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Podem ser lidas | Recusadas, para que um ficheiro em git nunca as possa ler |

Um repositório é mais rigoroso porque pode haver mais pessoas a fazer push para ele do que a poder alterar o servidor.

---

## Alterar o segredo na aplicação

Quando uma entrada em git dá um segredo como variável, a aplicação recusa um valor novo escrito na página desse objeto, pois o pull seguinte iria desfazê-lo. [Altere a variável](changing-a-secret.html), ou a entrada em git.

Um segredo omitido de uma entrada em git mantém o valor escrito na aplicação.
