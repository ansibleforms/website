---
layout: default
title: "Como corre um agendamento"
parent: "Agendamentos"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Como corre um agendamento
{: .no_toc }

A fila, o utilizador com que corre uma execução, e a tarefa que cria
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores e autores de playbooks: o que acontece quando chega a hora de um agendamento.

---

## Quando chega a hora
{: #how-a-schedule-runs }

Quando um agendamento chega à hora, é colocado em fila, e o servidor inicia os agendamentos em fila um de cada vez, verificando a fila a cada 10 segundos.

- Os agendamentos **recorrentes** saltam uma execução enquanto a anterior ainda estiver em fila ou a ser lançada. Não se espera pela própria tarefa: uma tarefa que demore mais do que o tempo entre duas execuções sobrepõe-se à seguinte.
- **Os agendamentos únicos** correm no minuto seguinte ao seu momento, e depois são eliminados (ou mantidos, desligados, quando **Remover após executar** está desligado), também quando iniciados com **Executar agora**.
- **Estado** é `success` quando a tarefa foi iniciada e `failed` quando não pôde ser. Um `success` só diz que a tarefa foi lançada: abra a tarefa para ver como terminou.

Um agendamento criado com `allowScheduledJobs` corre como o utilizador incorporado `Schedule Service` (tipo `schedule`) com a função `admin`. Pode executar qualquer formulário, seja qual for o acesso da pessoa que criou o agendamento, e `ansibleforms_user` nas suas extravars descreve esse utilizador. Uma [execução planeada](planned-runs.html), pelo contrário, corre como o utilizador que a planeou.

A tarefa recebe também um objeto `schedule`, para que um playbook saiba que foi um agendamento que o iniciou:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

O seu `one_time_run` é o momento da execução de um agendamento único, `null` para um recorrente. Contém também as outras definições do agendamento, como `enabled` e `repository`, e `run_at`: o mesmo momento com o seu nome de antes da 7.8.0 (obsoleto, removido na 8).

---

## Quando o formulário muda

Um agendamento refere-se ao seu formulário pelo nome e executa-o tal como está definido no momento de cada execução.

- **O formulário é editado**: a execução seguinte usa a nova definição (playbook, template, inventário) com as extravars guardadas no agendamento. O formulário não é construído, pelo que nenhum campo é recalculado; edite as extra vars do agendamento para corresponderem.
- **O formulário é renomeado ou removido**: a execução falha, **Estado** passa a `failed` e **Último lançamento**, ao passar o rato por cima, diz `Failed to launch: No such form '<name>'`. Edite o agendamento e escolha o formulário certo, ou elimine-o.

---

## Tarefas agendadas no histórico de tarefas

Cada execução de um agendamento cria uma tarefa normal, listada na página [Tarefas](../) com `Schedule Service` como utilizador ou, numa execução planeada, com o utilizador que a planeou. Uma tarefa de `Schedule Service` não pertence à pessoa que criou o agendamento, pelo que só é visível para os administradores e para os utilizadores com `showAllJobLogs`; a tarefa de uma execução planeada também é visível para o seu utilizador. O separador **Execuções** do agendamento lista as tarefas que iniciou, e a sua **Tarefa iniciada** liga à última.
