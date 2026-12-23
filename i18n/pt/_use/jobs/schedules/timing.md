---
layout: default
title: "Horários e fim"
parent: "Agendamentos"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Horários e fim
{: .no_toc }

Com um cron, com uma regra de recorrência ou uma só vez, e quando para
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para utilizadores com `allowScheduledJobs`: quando corre um agendamento, e quando termina.

---

## Temporizar um agendamento

Um agendamento é temporizado de uma de três formas, escolhida em **Tipo de agendamento** no seu separador **Agendamento**; a rrule é nova na 7.8.0.

| Temporização | Executa | Ver |
|---|---|---|
| **Cron** | De forma recorrente, segundo uma expressão cron no fuso horário do servidor | [Expressões cron e fuso horário](#cron-expressions-and-time-zone) |
| **Regra de recorrência (rrule)** | De forma recorrente, segundo uma regra iCal no seu próprio fuso horário | [Regras de recorrência](#recurrence-rules) |
| **Execução única** | Uma vez, numa data e hora | [Como corre um agendamento](running.html#how-a-schedule-runs) |

Com um cron ou uma rrule, o editor mostra as três próximas execuções, e para-as no fim do agendamento. Mudar a temporização mantém apenas a escolhida: um agendamento que passa de um cron para uma rrule perde o seu cron.

---

## Expressões cron e fuso horário

Um agendamento recorrente pode aceitar uma expressão cron padrão de 5 campos: minuto, hora, dia do mês, mês e dia da semana.

| Expressão | Executa |
|---|---|
| `*/15 * * * *` | A cada 15 minutos |
| `0 2 * * *` | Todos os dias às 02:00 |
| `30 7 * * 1-5` | De segunda a sexta-feira às 07:30 |
| `0 0 1 * *` | À meia-noite do primeiro dia de cada mês |

O editor de cron descreve a expressão por palavras, oferece predefinições e pré-visualiza as próximas execuções. O servidor recusa uma expressão que não consiga executar, ou uma que nunca possa ocorrer. Mais exemplos, e as funcionalidades de cron que o editor não aceita, estão nas FAQ em [Que expressões cron posso usar?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Os agendamentos cron correm no fuso horário do servidor, definido com [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (predefinição `UTC`), não no fuso horário do seu perfil nem do seu navegador. O editor de cron pré-visualiza as próximas execuções nesse mesmo fuso.

---

## Regras de recorrência

A partir da 7.8.0 um agendamento recorrente pode aceitar, em vez disso, uma regra de recorrência iCal (rrule), que corre num fuso horário próprio.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

A primeira executa todos os dias às 02:00 em Bruxelas, a segunda todas as segundas-feiras às 06:00 UTC, a terceira no último dia útil de cada mês às 07:30 em Nova Iorque. Uma regra é uma linha, com as suas partes separadas por espaços:

| Parte | O que diz |
|---|---|
| `DTSTART` | A primeira execução, com um `TZID` (um fuso IANA como `Europe/Brussels`, ou um desvio como `UTC+5` ou `GMT-3`), ou em UTC terminando em `Z` |
| `RRULE` | Quando se repete: `FREQ` com um `INTERVAL` de pelo menos 1, e `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … conforme necessário; uma ou mais |
| `EXRULE` | Opcional: uma regra de execuções a saltar |

O servidor recusa uma regra que não consiga executar, e diz porquê:

- nenhum `DTSTART`, mais do que um, ou um sem fuso horário, e `EXDATE` ou `RDATE`;
- uma regra sem `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` com um número (`5MO`), ou `COUNT` juntamente com `UNTIL`;
- `COUNT` acima de 999, um número `BYxxx` fora do seu intervalo (`BYHOUR` de 0 a 23, `BYSETPOS` de 1 a 366 ou de -366 a -1 …), um `WKST` que não é um dia da semana, um `DTSTART` ou `UNTIL` que não é uma data real (`20300230`), ou uma parte dada duas vezes numa regra;
- uma regra que nunca dispara: nenhuma execução nos 50 anos após o seu `DTSTART`, como `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` a partir da meia-noite, que só encontra horas pares.

O editor é uma caixa de texto: uma rrule nova começa como todos os dias à meia-noite no fuso horário do seu navegador. Diz de imediato porque é que uma regra seria recusada, ou então mostra as suas três próximas execuções no fuso horário da própria regra, ou **Esta rrule não tem mais execuções pela frente.** quando o seu `UNTIL` ou `COUNT` já passou. Uma hora que uma mudança de hora de verão salta executa quando o relógio a atinge (02:30 executa às 03:30 na noite em que o relógio passa das 02:00 para as 03:00), tal como um cron; uma hora que o relógio mostra duas vezes executa uma vez, na primeira.

---

## O fim de um agendamento

A partir da 7.8.0 um agendamento temporizado por um cron ou uma rrule pode terminar; em **Termina** no seu separador **Agendamento**, escolha uma opção.

| Termina | O agendamento termina |
|---|---|
| **Nunca** | Nunca: a predefinição, e todos os agendamentos de antes da 7.8.0 |
| **Numa data** | Na data e hora escolhidas: nenhuma execução depois disso |
| **Após** … **execuções** | Quando tiver iniciado esse número de tarefas no total, as que o seu separador **Execuções** lista; o campo diz quantas até agora |

**Ao terminar**, é desligado (**Desativá-lo**, a predefinição) ou eliminado (**Removê-lo**). A tarefa de sistema **Terminar agendamentos concluídos** aplica os fins a cada minuto, e um agendamento que atinge o seu número de execuções termina logo após a última. O `UNTIL` ou `COUNT` próprio de uma rrule continua a aplicar-se; o fim acrescenta-se a ele.

Um agendamento único não tem fim: termina com a sua execução. O seu interruptor **Remover após executar**, ligado por predefinição, elimina-o após a sua execução; desligado, o agendamento é desativado após a sua execução e mantido com o seu resultado.
