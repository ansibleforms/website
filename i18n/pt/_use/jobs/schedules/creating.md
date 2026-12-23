---
layout: default
title: "Agendar um formulário"
parent: "Agendamentos"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Agendar um formulário
{: .no_toc }

Executar um formulário mais tarde, ou repetidamente, a partir do próprio formulário
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para todos aqueles cuja função o permite: as ações ao lado de **Submeter**, e o que cada uma pede.

---

## As ações do formulário

Um formulário pode fazer mais do que executar de imediato: a lista pendente ao lado do seu botão **Submeter** contém mais três ações.

| Ação | O que faz | Opção de função |
|---|---|---|
| **Agendar (recorrente)** | Cria um agendamento que executa o formulário segundo uma expressão cron | `allowScheduledJobs` |
| **Executar mais tarde (única)** | Cria um agendamento que executa o formulário uma vez, numa data e hora que escolher | `allowPlannedJobs` |
| **Guardar** | Guarda os valores dos campos, para os carregar de novo no formulário mais tarde | `allowStoredJobs` |

Uma ação cuja opção de função esteja desligada não é mostrada. O formulário é validado antes de qualquer uma delas, tal como para **Submeter**. Ambas as ações de agendamento criam uma entrada em **Tarefas > Agendados**; **Guardar** cria uma entrada na página **Tarefas guardadas**. A barra lateral da página [Tarefas](../) abre-as em **Futuro**, como **Agendados** e **Guardados**. As opções de função estão descritas em [Opções de função](../../repositories/role-options.html).

{: .warning }
> Trate `allowScheduledJobs` como uma opção de nível de administrador. Os seus agendamentos não pertencem ao utilizador que os criou: todos os utilizadores com a opção veem e podem alterar todos os agendamentos. Um agendamento destes também corre com direitos de administrador, para qualquer formulário, seja qual for o acesso próprio de quem o criou. Conceda-a apenas a funções em que confiaria como administradores.

{: .note }
> **Executar mais tarde (única)** só precisa de `allowPlannedJobs`. Planeia uma execução **como o utilizador que a escolhe**, incluindo um administrador: o servidor verifica que o utilizador pode executar o formulário, e a tarefa corre como ele, pertencendo-lhe, quando chegar a hora (consulte [Execuções planeadas](planned-runs.html)).

---

## Agendar um formulário

Preencha o formulário, abra a lista pendente ao lado de **Submeter** e escolha uma das ações de agendamento.

- **Agendar (recorrente)** abre **Criar agendamento**: introduza um **Nome** e uma **Expressão Cron** (a predefinição, `0 0 * * *`, executa diariamente à meia-noite), e selecione **Criar agendamento**.
- **Executar mais tarde (única)** abre **Executar mais tarde**: introduza um **Nome** e escolha a data e hora em **Executar em**, e selecione **Agendar tarefa**.

O nome tem de ser único entre todos os agendamentos. O agendamento guarda o nome do formulário e uma cópia das extravars que o formulário produziu nesse momento, escritas em YAML; cada execução usa essa cópia, por isso edite-a na página do agendamento para mudar o que a tarefa recebe. Para o temporizar com uma rrule, ou lhe dar um fim, abra a sua página e altere o separador **Agendamento**.

![Agendamentos](../../assets/screenshots/schedules.jpg)
