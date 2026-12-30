---
layout: default
title: "Registo de auditoria"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Registo de auditoria
{: .no_toc }

Quem alterou o quê, e se foi permitido
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Registo de auditoria

A página **Registo de auditoria** (em **Observabilidade > Registos**) regista quem alterou o quê, algo a que os ficheiros de registo não respondem bem. Regista:

* todas as alterações feitas através da API (`POST`, `PUT`, `PATCH`, `DELETE`), incluindo tentativas recusadas com 401 ou 403
* inícios de sessão, com o nome de utilizador tentado
* eventos da própria aplicação, como cópias de segurança noturnas, cópias de segurança removidas, tarefas purgadas e aplicações do config seed

Cada entrada tem a sua hora, o ator (um utilizador, ou a própria aplicação nas suas próprias tarefas), o endereço IP do cliente, a ação, o seu alvo e o seu resultado: `success`, `failure` ou `denied`. A seta de uma linha mostra o seu alvo e os seus detalhes tal como estão guardados. As entradas não podem ser alteradas nem eliminadas a partir da página. Os utilizadores com a opção de função `showSettings` ou `showAuditLog` podem abri-la.

O endereço IP é o que o AnsibleForms vê, que é o do proxy quando corre atrás de um. Defina [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) com o número ou os endereços dos seus proxies, e o AnsibleForms regista em vez disso o endereço do cliente que o proxy indica em `X-Forwarded-For`; consulte [Reverse proxy](../production/reverse-proxy.html).

---

## Como lê-lo

A partir da 7.14.0 a página mostra as entradas do [período](./#the-period) escolhido ao lado do título, hoje quando se abre. Os seus cartões comparam o período com o anterior:

| Cartão | O que mostra |
|---|---|
| **Entradas** | As entradas do período |
| **Utilizadores** | De quantos utilizadores diferentes são |
| **Falha** | As ações que falharam |
| **Negado** | As ações que foram recusadas |

O gráfico mostra as entradas por resultado, e um clique num dia mostra só esse dia. Os dias e as horas estão no fuso horário das suas [preferências](../profile/preferences.html).

A pesquisa encontra as entradas que têm cada uma das suas palavras numa das colunas. Um clique no cabeçalho de uma coluna ordena por ela, ou filtra: **Hora** por um primeiro e um último dia, que substituem então o período, e **Utilizador**, **Ação** e **Resultado** por um valor.

**Colunas** esconde colunas, e **Exportar CSV** guarda todas as entradas que a pesquisa e os filtros mantêm, não só a página mostrada. Até à 7.13 os filtros estavam por cima da tabela, com um ano, um mês e um dia em vez do período, e o botão chamava-se **Transferir**.

Um script obtém o mesmo ficheiro de `/api/v2/audit/download`, e as contagens dos cartões e do gráfico, a partir da 7.14.0, de `/api/v2/audit/summary`.

---

## Mantê-lo fora da instância

Para manter o registo de auditoria fora da instância, para um SIEM, adicione um servidor syslog que receba as entradas de auditoria (consulte [Syslog](../production/logs.html#syslog)). Cada entrada é enviada no momento em que acontece, como uma linha `audit {...}` com a entrada em JSON, seja qual for o nível do servidor. A cópia no syslog não é removida pela [retenção](../production/logs.html#retention), nem substituída por um restauro da base de dados.
