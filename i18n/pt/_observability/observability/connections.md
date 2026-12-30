---
layout: default
title: "Ligações"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Ligações
{: .no_toc }

Se os repositórios, os runners, os builders e as notificações funcionam
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A partir da 7.14.0 as páginas de Ligações mostram o que foi feito dos sistemas configurados em **Definições > Ligações**. O [período, o gráfico e a tabela](./#the-period) funcionam da mesma forma em todas elas.

---

## Repositórios

Todos os pulls e pushes dos [repositórios](../repositories/). Um clone e uma reposição contam como pulls:

| Cartão | O que mostra |
|---|---|
| **Pulls** | Os pulls, incluindo os que falharam |
| **Pushes** | Os pushes, incluindo os que falharam |
| **Falhados** | Os pulls e pushes que falharam |
| **Tempo médio** | Quanto demoraram os bem-sucedidos |

A tabela tem uma linha para cada um: o repositório, quem ou o que o iniciou, quanto demorou, se teve êxito e, quando falhou, o erro do git. O que inicia um é um utilizador, um agendamento, um workflow, o arranque do servidor ou uma alteração das definições. Um cujo nó parou a meio aparece como **Interrompido**.

Os cartões e o gráfico contam todos os pulls e pushes, e a tabela lista os últimos 1000. O histórico começa com a 7.14.0 e é guardado durante 90 dias.

---

## Runners

Se os runners dão conta do trabalho, ou precisam de mais vagas:

| Cartão | O que mostra |
|---|---|
| **Em curso** | As tarefas em execução em relação às vagas de todos os runners, as que esperam por uma vaga, e quantos runners estão ligados. É assinalado como **Desligado** quando um não o está, e como **Cheio** quando não resta nenhuma vaga |
| **Máximo em simultâneo** | O maior número de tarefas que correram ao mesmo tempo no período, e a média |
| **Tarefas terminadas** | As tarefas que terminaram, e quantas delas falharam |
| **Tempo com espera** | Durante quanto tempo pelo menos uma tarefa esperou por uma vaga |

O gráfico mostra as tarefas terminadas pela forma como terminaram. A tabela tem uma linha para cada hora e runner, com os mesmos números e o tempo em que o runner esteve desligado.

Quando as tarefas esperam com frequência, dê mais vagas aos runners ou adicione um runner. O AWX, o Jenkins e os outros produtos externos têm uma fila própria que o AnsibleForms não vê: as suas tarefas contam todas como em execução.

O histórico começa com a 7.14.0 e é guardado durante 90 dias. As tarefas terminadas são lidas das tarefas, por isso os dias anteriores também as mostram.

---

## Builders

A mesma página para os [builders](../rte/builder.html), sobre as imagens que constroem: os cartões, o gráfico, a tabela e o histórico são os de **Runners**.

---

## Notificações

As notificações que o AnsibleForms enviou pelos [canais](../notification-channels.html), e as que não enviou:

| Cartão | O que mostra |
|---|---|
| **Notificações** | Todas, uma por cada canal |
| **Taxa de sucesso** | A parte que foi enviada, de entre as enviadas ou falhadas |
| **Falhada** | As que não puderam ser enviadas |
| **Ignorada** | As que não se tentaram, como quando o canal está desativado ou não há servidor de email |

A tabela tem uma linha para cada uma: o canal e o seu tipo, de que tratava, o formulário, os destinatários de um email, o resultado e o motivo. O número da tarefa abre a tarefa. A mensagem em si não é guardada.

O histórico começa com a 7.14.0 e é guardado durante 90 dias.
