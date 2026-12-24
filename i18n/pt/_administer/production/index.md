---
layout: default
title: "Em produção"
nav_order: 1
permalink: /production/
translated_from: 9d4d9def9f79603cb8b589a5b934105af42b6560
---

# Em produção
{: .no_toc }

Publique, faça cópias de segurança e monitorize uma instância de que as pessoas dependem
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Antes de entrar em produção

As predefinições põem uma instância a funcionar rapidamente, mas várias delas servem apenas para uma primeira experiência. O AnsibleForms regista um aviso `[SECURITY]` no arranque quando `ENCRYPTION_SECRET` ou `ACCESS_TOKEN_SECRET` não estão definidas, e a página **Estado** informa sobre as cópias de segurança, as definições de retenção e o sanitizador de expressões.

---

## Lista de verificação para produção

Percorra estes itens uma vez antes de os utilizadores dependerem da instância, e de novo depois de uma atualização importante:

| Item | O que fazer | Detalhes |
|------|------------|---------|
| Palavra-passe do administrador | Altere a palavra-passe da conta de admin local | [Endurecimento](../security/hardening.html#the-admin-account) |
| Segredo de cifragem | Defina [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) antes de guardar qualquer credencial | [Chaves de cifragem](../security/secrets.html#the-two-master-secrets) |
| Segredo dos tokens | Defina [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET), para que as sessões sobrevivam a um reinício | [Chaves de cifragem](../security/secrets.html#the-two-master-secrets) |
| HTTPS | Termine o TLS com o seu próprio certificado, não com o de exemplo | [HTTPS](../security/https.html) |
| Reverse proxy | Publique a instância atrás de um proxy, opcionalmente em [`BASE_URL`](../customization/server.html#env_BASE_URL) | [Reverse proxy](reverse-proxy.html) |
| Endpoint do esquema | Defina [`ALLOW_SCHEMA_CREATION`](../customization/server.html#env_ALLOW_SCHEMA_CREATION) como `0` quando o esquema já existir | [Endurecimento](../security/hardening.html#the-database) |
| Chamadas de saída | Restrinja as expressões REST com [`REST_DENIED_HOSTS`](../customization/security.html#env_REST_DENIED_HOSTS) | [Endurecimento](../security/hardening.html#expressions-and-outbound-calls) |
| Funcionalidades opcionais | Deixe o MCP e o assistente de chat desligados a menos que os use | [Endurecimento](../security/hardening.html#optional-features) |
| Cópias de segurança | Verifique que a cópia de segurança noturna funciona, e copie-a para fora do host | [Cópias de segurança](backups.html) |
| Retenção | Decida durante quanto tempo se mantêm as tarefas e as entradas de auditoria | [Registos](logs.html#retention) |

---

## Nesta secção

Cada tema tem uma página própria; a proteção da instância é tratada em [Endurecimento](../security/hardening.html):

| Página | O que abrange |
|---|---|
| [Rede](../network.html) | Um reverse proxy à frente do AnsibleForms, e HTTPS |
| [Cópias de segurança](backups.html) | Cópias de segurança noturnas, o que contêm, restauros, e o que mais guardar |
| [As páginas de observabilidade](../observability/) | Como está a instância agora, e o que aconteceu nela |
| [Registo do servidor](logs.html) | Ficheiros de registo, syslog, e durante quanto tempo se mantêm as tarefas e as entradas de auditoria |
| [Escalabilidade](scaling.html) | Vários nós do controlador com um worker; o runner tem a sua própria secção, [Runner AnsibleForms](../rte/runner/) |
| [Monitorização](monitoring.html) | Sondas de saúde para um balanceador de carga ou para o Kubernetes, e métricas do Prometheus |
| [Rastreio](tracing.html) | Um rastreio OpenTelemetry de cada job, para o Jaeger ou o Grafana Tempo |
| [Manutenção](../maintenance.html) | Os processos que o AnsibleForms executa sozinho, e a limpeza de tarefas antigas |
