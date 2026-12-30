---
layout: default
title: "As páginas de observabilidade"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# As páginas de observabilidade
{: .no_toc }

Como está a instância agora, e o que aconteceu nela
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## As páginas

A partir da 7.13.0, **Observabilidade** no cabeçalho abre as páginas que mostram como está a instância e o que aconteceu nela. Nada se configura ali: isso continua em **Definições**. A partir da 7.14.0 estão em cinco grupos:

| Grupo | Página | O que mostra |
|---|---|---|
| **Visão geral** | [**Resumo**](summary.html) | O que precisa de atenção, as tarefas de um período e o sistema num relance |
| | [**Tarefas**](jobs.html) | As tarefas previstas, em execução e à espera agora, e as que terminaram num período |
| | [**Topologia**](topology.html) | Os nós controladores, os runners e os builders, e como cada um está ligado |
| | [**Estado**](status.html) | A saúde da instância e dos sistemas de que depende |
| **Análises** | [**Execuções de formulários**](insights.html#form-runs) | Quantas vezes cada formulário é executado, quantas execuções têm êxito e quanto demoram |
| | [**Alterações nos hosts**](insights.html#host-changes) | O que as tarefas alteraram em cada host |
| | [**Falhas nos hosts**](insights.html#host-failures) | O que falhou em cada host, e porquê |
| | [**Aprovações**](insights.html#approvals) | Como acabou cada aprovação, quem a decidiu e quanto esperou a sua tarefa |
| **Recursos** | [**Computação**](resources.html#compute) | A CPU que o servidor usa |
| | [**Memória**](resources.html#memory) | A memória que o servidor usa |
| | [**Rede**](resources.html#network) | Os pedidos HTTP que o servidor recebe e faz |
| | [**Armazenamento**](resources.html#storage) | O espaço em disco, e o tamanho de cada pasta persistente |
| **Ligações** | [**Repositórios**](connections.html#repositories) | Os pulls e os pushes, e porque alguns falharam |
| | [**Runners**](connections.html#runners) | Se os runners dão conta das tarefas |
| | [**Builders**](connections.html#builders) | O mesmo para os builders |
| | [**Notificações**](connections.html#notifications) | As notificações enviadas, as que não o foram, e porquê |
| **Registos** | [**Registo de auditoria**](audit-log.html) | Quem alterou o quê, e se foi permitido |
| | [**Registo do servidor**](../production/logs.html#the-server-log-page) | O próprio registo do servidor, para resolução de problemas |

Na 7.13 havia **Resumo**, **Topologia**, **Recursos** (uma só página), **Estado** e os dois registos. Antes da 7.13.0, **Estado**, **Registo de auditoria** e **Registo do servidor** estavam em **Definições**.

---

## Quem as vê

Cada página precisa de uma [opção de função](../repositories/role-options.html):

| Opção de função | O que abre |
|---|---|
| `showObservability` | Todas as páginas menos os dois registos |
| `showAuditLog` | **Registo de auditoria** |
| `showLogs` | **Registo do servidor** |

`showSettings` abre todas exceto **Registo do servidor**, que precisa sempre de `showLogs`. Um utilizador que não pode ver as tarefas de todos os utilizadores (`showAllJobLogs`) vê só as suas próprias tarefas, e as que esperam por uma aprovação que pode dar, em **Resumo**, **Tarefas**, nas páginas de Análises e em **Notificações**.

---

## O período

A partir da 7.14.0 uma lista pendente ao lado do título escolhe os dias que uma página mostra. **Topologia** e **Estado** não têm nenhuma, pois mostram como as coisas estão agora:

| Escolha | O que abrange |
|---|---|
| **Hoje** | Desde a meia-noite; uma página abre-se com esta escolha |
| **Esta semana**, **Semana passada** | Uma semana começa à segunda-feira |
| **Este mês**, **Mês passado** | Um mês do calendário |
| **Últimos 90 dias** | Todos os dias guardados, por isso o número segue o tempo durante o qual se guardam os dados dessa página, 365 dias no máximo |

Os dias são os do fuso horário das suas [preferências](../profile/preferences.html). Só **Registo do servidor** os conta no fuso horário do registo, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Cartões, gráfico e tabela

As páginas com um período leem-se todas da mesma forma, exceto **Resumo** e **Tarefas**, que têm uma disposição própria:

* **Os cartões** contêm os números do período, comparados com o período anterior. Um período que ainda não acabou é comparado com a mesma parte do anterior, por isso esta semana até agora com a semana passada até ao mesmo momento. Um traço significa que o período anterior não está totalmente guardado.
* **O gráfico** tem uma barra para cada dia, ou para cada hora quando o período é um só dia. Um clique numa barra restringe os cartões e a tabela a ela. Em **Computação**, **Memória**, **Rede**, **Runners** e **Builders**, um clique num dia mostra também as suas horas, e **Todos os dias** volta atrás.
* **Uma linha** das páginas de Análises, de **Repositórios** e de **Notificações** também pode ser clicada: os cartões e o gráfico mostram então só essa linha.
* Um segundo clique na mesma barra ou linha, um clique ao lado dela ou Escape volta a mostrar o período inteiro.
* **A pesquisa** procura em todas as colunas, e um clique no cabeçalho de uma coluna abre o seu [menu](../jobs/#the-jobs-page), para ordenar e filtrar.
* **Colunas** esconde e mostra colunas, e **Exportar CSV** guarda as linhas que a pesquisa e os filtros mantêm.

As páginas de Análises e **Notificações** leem as últimas 1000 linhas do período, no máximo, e dizem-no quando há mais: escolha um período mais curto para as outras. **Execuções de formulários** não tem esse limite.

---

## Durante quanto tempo se guardam os dados

O que as páginas mostram vem de lugares diferentes, cada um com o seu próprio limite de idade:

| Páginas | Guardado durante |
|---|---|
| **Resumo**, **Tarefas**, **Execuções de formulários**, **Alterações nos hosts**, **Falhas nos hosts** | Tanto tempo como as tarefas: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 dias por predefinição |
| **Aprovações**, as páginas de Recursos, as páginas de Ligações | 90 dias, registados a partir da 7.14.0 |
| **Registo de auditoria** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 dias por predefinição |
| **Registo do servidor** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 dias por predefinição |

---

## Desligá-las

A partir da 7.14.0 o interruptor **Observabilidade** em **Definições > Aparência > Ligações** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), ligado por predefinição) esconde as páginas a todos, administradores incluídos. Aplica-se sem reiniciar.

Os dois registos continuam para quem os pode ler, e a ligação no cabeçalho chama-se então **Registos**. Enquanto está desligado, nada é acrescentado ao histórico das aprovações, dos recursos e das ligações. O que foi registado antes continua a desaparecer ao fim de 90 dias.

---

## Para outras ferramentas

Um sistema de monitorização, uma ferramenta de rastreio ou um SIEM recebe os seus dados sem estas páginas:

| Página | O que mostra |
|---|---|
| [Monitorização](../production/monitoring.html) | Sondas de saúde e métricas do Prometheus |
| [Rastreio](../production/tracing.html) | Um rastreio OpenTelemetry de cada tarefa |
| [Syslog](../production/logs.html#syslog) | O registo do servidor e as entradas de auditoria, enviados à medida que são escritos |
