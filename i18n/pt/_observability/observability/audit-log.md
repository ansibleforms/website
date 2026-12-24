---
layout: default
title: "Registo de auditoria"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Cada entrada tem a sua hora, o ator (um utilizador, ou a própria aplicação nas suas próprias tarefas), o endereço IP do cliente, a ação, o seu alvo e o seu resultado: `success`, `failure` ou `denied`. A página filtra pelo ator, pela ação, pelo resultado e, a partir da 7.7.0, por um ano, mês ou dia, e **Transferir** guarda as entradas num ficheiro CSV. Os utilizadores com a opção de função `showSettings` ou `showAuditLog` podem abri-la.

O endereço IP é o que o AnsibleForms vê, que é o do proxy quando corre atrás de um. Defina [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) com o número ou os endereços dos seus proxies, e o AnsibleForms regista em vez disso o endereço do cliente que o proxy indica em `X-Forwarded-For`; consulte [Reverse proxy](../production/reverse-proxy.html).

---

## Mantê-lo fora da instância

Para manter o registo de auditoria fora da instância, para um SIEM, adicione um servidor syslog que receba as entradas de auditoria (consulte [Syslog](../production/logs.html#syslog)). Cada entrada é enviada no momento em que acontece, como uma linha `audit {...}` com a entrada em JSON, seja qual for o nível do servidor. A cópia no syslog não é removida pela [retenção](../production/logs.html#retention), nem substituída por um restauro da base de dados.
