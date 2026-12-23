---
layout: default
title: "Agendamentos"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Agendamentos
{: .no_toc }

Executar um formulário mais tarde, segundo um cron ou uma rrule, e gerir todos os agendamentos
{: .fs-6 .fw-300 }

---

Para todos os que querem que um formulário corra sem estarem presentes: o que é um agendamento, e quem pode criar um.

---

## O que é um agendamento

Um agendamento executa um formulário sozinho, com os valores com que foi criado: uma vez a uma hora marcada, ou repetidamente. Cada execução é uma [tarefa](./) normal, com o seu próprio estado e saída.

Cria-se a partir de um formulário, com a seta ao lado de **Submeter**, ou em **Tarefas > Agendados**. O que pode fazer depende das suas [opções de função](../repositories/role-options.html):

| Opção de função | O que permite |
|---|---|
| `allowPlannedJobs` | **Executar mais tarde**: planear uma execução de um formulário para si, uma vez |
| `allowScheduledJobs` | Criar, ver e alterar todos os agendamentos, únicos e recorrentes: uma opção de nível de administrador (consulte [o aviso](schedules/creating.html#the-form-actions)) |

---

## Nesta secção

Cada tema tem a sua própria página:

| Página | O que abrange |
|---|---|
| [Agendar um formulário](schedules/creating.html) | Executar um formulário mais tarde, ou repetidamente, a partir do próprio formulário |
| [A página de agendamentos](schedules/list.html) | Todos os agendamentos numa só lista, e a página de cada um |
| [Horários e fim](schedules/timing.html) | Com um cron, com uma regra de recorrência ou uma só vez, e quando para |
| [Como corre um agendamento](schedules/running.html) | A fila, o utilizador com que corre uma execução, e a tarefa que cria |
| [Execuções planeadas](schedules/planned-runs.html) | O que faz Executar mais tarde: uma execução de um formulário, como o utilizador que a planeou |
| [Em git e na API](schedules/as-code.html) | Agendamentos guardados num repositório git, e os seus campos na API |
