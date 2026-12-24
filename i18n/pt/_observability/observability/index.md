---
layout: default
title: "As páginas de observabilidade"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# As páginas de observabilidade
{: .no_toc }

Como está a instância agora, e o que aconteceu nela
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## As páginas

A partir da 7.13.0, **Observabilidade** no cabeçalho abre as páginas que mostram como está a instância e o que aconteceu nela. Nada se configura ali: isso continua em **Definições**. Cada página precisa de uma [opção de função](../repositories/role-options.html):

| Página | O que mostra | Opção de função |
|---|---|---|
| [**Resumo**](summary.html) | O que está em execução agora, como correu o dia e o que precisa de atenção | `showObservability` |
| [**Topologia**](topology.html) | Os nós controladores, os runners e os builders, e como cada um está ligado | `showObservability` |
| [**Recursos**](resources.html) | A CPU, a memória e o disco que o servidor usa | `showObservability` |
| [**Estado**](status.html) | A saúde da instância e dos sistemas de que depende | `showObservability` |
| [**Registo de auditoria**](audit-log.html) | Quem alterou o quê, e se foi permitido | `showAuditLog` |
| [**Registo do servidor**](../production/logs.html) | O próprio registo do servidor, para resolução de problemas | `showLogs` |

`showSettings` abre todas exceto **Registo do servidor**, que precisa sempre de `showLogs`. Antes da 7.13.0, **Estado**, **Registo de auditoria** e **Registo do servidor** estavam em **Definições**.

---

## Para outras ferramentas

Um sistema de monitorização, uma ferramenta de rastreio ou um SIEM recebe os seus dados sem estas páginas:

| Página | O que mostra |
|---|---|
| [Monitorização](../production/monitoring.html) | Sondas de saúde e métricas do Prometheus |
| [Rastreio](../production/tracing.html) | Um rastreio OpenTelemetry de cada tarefa |
| [Syslog](../production/logs.html#syslog) | O registo do servidor e as entradas de auditoria, enviados à medida que são escritos |
