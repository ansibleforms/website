---
layout: default
title: "Em git e na API"
parent: "Agendamentos"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# Em git e na API
{: .no_toc }

Agendamentos guardados num repositório git, e os seus campos na API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores e scripts: os agendamentos a partir de fora da aplicação.

---

## Agendamentos num repositório git

A partir da 7.8.0 os agendamentos também podem ser mantidos num repositório git, como entradas de uma lista `controller_schedules:` nos seus ficheiros YAML. No máximo um repositório tem a utilização **Agendamentos**: as suas entradas são lidas para **Tarefas > Agendados** em cada pull, temporizadas por um `cron`, uma `rrule` ou um `one_time_run`, e um agendamento criado ou alterado na aplicação é escrito de volta no seu ficheiro, à espera do push do repositório. O fim de um agendamento destes apenas o desliga, nunca o elimina, e eliminá-lo na aplicação remove também a sua entrada do ficheiro. Consulte [Repositórios git](../../repositories/).

---

## Na API

A partir da 7.8.0 um agendamento da API tem três campos de temporização, com exatamente um deles definido: `cron`, `rrule` ou `one_time_run`.

| Campo | Contém |
|---|---|
| `cron` | Uma expressão cron |
| `rrule` | Uma regra de recorrência, numa linha |
| `one_time_run` | O momento da sua única execução, uma hora ISO 8601 com o seu desvio ou `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | O seu fim: `never`, `date` ou `count`, a sua data, o seu número de execuções, e `disable` ou `remove` |
| `remove_after_run` | Um agendamento único: `false` mantém-no, desligado, após a sua execução |

{: .warning }
> O par que a API aceitava antes da 7.8.0, `one_time_run: true` com `run_at`, está obsoleto desde a 7.8.0 e é removido na 8. Ainda é lido como `one_time_run` nesse momento, com um aviso no registo do servidor; `one_time_run: false` com um cron é lido como esse cron.
